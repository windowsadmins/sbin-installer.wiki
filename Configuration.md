# Configuration

`sbin-installer` has no configuration file, no configuration registry key, and no
settings of its own. Everything is either a command-line option, a path convention,
or something read from the package. This page is the complete list of what the tool
reads from and writes to the machine.

## Log files

### Tool log

Every run appends to a single text log.

| | |
|---|---|
| Primary path | `%ProgramData%\ManagedUtilities\logs\sbin-installer.log` |
| Fallback path | `%LOCALAPPDATA%\sbin-installer\logs\sbin-installer.log` |
| Line format | `[yyyy-MM-dd HH:mm:ss] LEVEL message` in local time, level padded to five characters |
| Levels | `DEBUG`, `INFO`, `WARN`, `ERROR` |
| Encoding | UTF-8, no BOM |
| Rolls at | 5 MB |
| Generations kept | 5 — `sbin-installer.log.1` (newest) through `.5` |

The primary path is used when the directory can be created and the log file
appended to; a non-elevated user typically lands on the fallback. If
`%LOCALAPPDATA%` is also unavailable the log goes under `%TEMP%`. Log writing is
entirely exception-safe: a log that cannot be written never changes the tool's
behaviour or exit code.

Multi-line messages are folded onto one line, with `\r\n` replaced by ` | `, so the
file stays one entry per line and is greppable.

What gets recorded:

- an `INFO` line at the start of each install with the package path, target, and
  the state of the `verbose`, `verboseR`, `dumplog`, `allowUntrusted` and
  `tempDir` options
- an `INFO` or `ERROR` line at the end with success, exit code, restart action and
  message — every exit path is covered
- for MSI installs, the path of the verbose Windows Installer log with the product
  name and version
- MSI uninstall requests and outcomes
- how many stale verbose logs were pruned at startup

Reading the tail of the log:

```powershell
Get-Content C:\ProgramData\ManagedUtilities\logs\sbin-installer.log -Tail 50
```

### Verbose Windows Installer logs

MSI installs write a full Windows Installer verbose log per install.

| | |
|---|---|
| Directory | `%ProgramData%\ManagedUtilities\logs\sbin-installer\` |
| Filename | `cimian_msi_<msi file name>_<yyyyMMdd_HHmmss>.log` |
| Fallback directory | `%TEMP%` when the directory cannot be created |
| Retention | Deleted at startup once older than 30 days, at most 500 per run |

The log is enabled *before* conflicting products are removed, so the uninstall
activity from conflict cleanup lands in the same file as the install that followed
it. The path is printed in the install output as a `Log:` line and recorded in the
tool log.

### Custom-action script logs

Not written by this tool, but read by it. When an MSI install fails,
`sbin-installer` looks for these and appends their tails to its own error output:

```text
%ProgramData%\ManagedInstalls\Logs\cimipkg-<ProductName>-CimianPreinstall.log
%ProgramData%\ManagedInstalls\Logs\cimipkg-<ProductName>-CimianPostinstall.log
%ProgramData%\ManagedInstalls\Logs\cimipkg-<ProductName>-CimianUninstall.log
```

`<ProductName>` is the MSI's `ProductName` property verbatim. These are produced by
cimipkg's custom actions; if your MSI came from elsewhere they will not exist and
nothing is appended.

## Registry keys read

| Key | Value | Purpose |
|---|---|---|
| `HKLM\SYSTEM\CurrentControlSet\Control\FileSystem` | `LongPathsEnabled` (DWORD) | When `1`, the pre-extraction `MAX_PATH` checks are skipped entirely |

No registry key is written. The executable is built `longPathAware`, so with
`LongPathsEnabled` set it can extract paths beyond 260 characters.

## Environment variables read

`sbin-installer` reads no environment variables of its own beyond the standard
Windows ones used to resolve paths (`%TEMP%`, `%ProgramData%`, `%LOCALAPPDATA%`,
`%ProgramFiles%`, the user profile directory).

## Environment variables visible to scripts

The parent process's entire environment is copied to every script it runs, plus the
following.

### `.pkg` scripts

| Variable | Value |
|---|---|
| `payloadRoot` | `<extraction dir>\payload` |
| `payloadDir` | `<extraction dir>\payload` |
| `PAYLOAD_ROOT` | `<extraction dir>\payload` |
| `PAYLOAD_DIR` | `<extraction dir>\payload` |

All four are the same path; the duplication exists so scripts written against any
of the conventions work. The directory is always set, whether or not it exists.

In addition, `$payloadRoot = $env:payloadRoot` is injected into the script text
itself, so a script can use the bare `$payloadRoot` variable without setting it up.
The injection goes after any leading `#Requires`, `[CmdletBinding(`, `param(` and
blank lines.

```powershell
$binary = Join-Path $payloadRoot 'tools\myapp.exe'
```

No `installLocation` variable is set. A copy-type script that needs the destination
must hard-code it or derive it, because by the time the post-install script runs
the files are already there.

### Chocolatey scripts

| Variable | Value |
|---|---|
| `ChocolateyPackageName` | The script's own filename without extension — i.e. `chocolateyInstall` or `chocolateyBeforeInstall`, **not** the package id |
| `ChocolateyPackageFolder` | The extraction directory |
| `ChocolateyPackageVersion` | The literal string `unknown` |

`ChocolateyPackageName` and `ChocolateyPackageVersion` are placeholders, not real
package metadata. A Chocolatey script that branches on either will not behave the
way it does under Chocolatey. Read the values you need from your own script instead.

## PowerShell interpreter selection

Checked in this order, first hit wins:

1. `%ProgramFiles%\PowerShell\7\pwsh.exe`
2. `%ProgramFiles%\PowerShell\7-preview\pwsh.exe`
3. `pwsh.exe`, if `where.exe` finds it on `PATH` within one second
4. `powershell.exe` (Windows PowerShell 5.1)

Scripts always run with `-ExecutionPolicy Bypass`, so machine execution policy does
not block a package. There is no option to force a particular interpreter; if a
script must have 5.1 semantics, declare that inside the script.

## Temporary directories

| Path | Set by |
|---|---|
| `%TEMP%\p_<32-hex-guid>` | Default extraction directory |
| `<--temp-dir>\p_<32-hex-guid>` | `--temp-dir` |
| `%TEMP%\sbin-wrapper-<guid>.ps1` | The `.pkg` script wrapper — always `%TEMP%`, not affected by `--temp-dir` |
| `%TEMP%\chocolatey-helpers-<guid>.ps1` | The extracted helper shim — always `%TEMP%` |

`--temp-dir` is created if missing; if it cannot be created the tool warns and uses
`%TEMP%` instead. Its purpose is keeping extracted paths short:

```powershell
installer --pkg C:\packages\deeply-nested.nupkg --temp-dir C:\Temp
```

## What is not configurable

- Log paths, log size and generation count are compile-time constants.
- MSI install properties are fixed at
  `REBOOT=ReallySuppress ALLUSERS=1 MSIRESTARTMANAGERCONTROL=Disable`; there is no
  way to pass extra `PROPERTY=value` pairs on the command line.
- The Windows Installer busy-wait is fixed at 10 minutes with one retry.
- The verbose-log retention window is fixed at 30 days.
- Script timeouts do not exist. A script that hangs hangs the install.
