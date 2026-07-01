# PowerShell Feature Reference

## Windows PowerShell 5.1

### Language

-   Variables: `$x=1`
-   Arrays / Hashtables / Ordered hashtables
-   Functions
-   Advanced functions: `[CmdletBinding()]`, `param()`
-   Classes / Enums
-   Pipelines: `Get-Process | Where-Object {$_.CPU -gt 100}`
-   Script blocks: `{ Get-Date }`
-   Control flow: `if`, `switch`, `for`, `foreach`, `while`, `do`
-   Error handling: `try {} catch {} finally {}`
-   Scopes: `$global:`, `$script:`, `$local:`, `$private:`

### Cmdlets

-   Discovery: `Get-Command`, `Get-Help`, `Get-Member`
-   Objects: `Select-Object`, `Where-Object`, `Sort-Object`,
    `Group-Object`
-   Formatting: `Format-Table`, `Format-List`
-   Output: `Out-File`, `Export-Csv`, `ConvertTo-Json`,
    `ConvertFrom-Json`

### Providers

-   FileSystem: `Get-ChildItem`
-   Registry: `Get-Item HKLM:\`
-   Certificate: `Get-ChildItem Cert:\`
-   Environment: `Get-ChildItem Env:\`
-   Variable / Alias / Function providers

### Modules

-   `Import-Module`
-   `Get-Module`
-   `New-ModuleManifest`

### Remoting

-   `Enable-PSRemoting`
-   `Enter-PSSession`
-   `Invoke-Command`
-   `New-PSSession`

### Jobs

-   `Start-Job`
-   `Receive-Job`
-   `Stop-Job`

### CIM / WMI

-   `Get-CimInstance`
-   `Invoke-CimMethod`

### Security

-   Execution policy: `Get-ExecutionPolicy`
-   Code signing: `Set-AuthenticodeSignature`
-   Secure strings / credentials

### Events

-   `Register-ObjectEvent`
-   `Get-Event`
-   `Wait-Event`

### Debugging & Transcription

-   `Set-PSBreakpoint`
-   `Trace-Command`
-   `Start-Transcript`

### Package Management

-   `Find-Package`
-   `Install-Package`
-   `Install-Module`

### Common Utility

-   `Measure-Command`
-   `Start-Process`
-   `Test-Path`
-   `New-Item`
-   `Copy-Item`
-   `Remove-Item`

------------------------------------------------------------------------

# PowerShell 7.6 Features (Not in Windows PowerShell 5.1)

## Pipeline

-   Pipeline chain operators:
    -   `cmd1 && cmd2`
    -   `cmd1 || cmd2`
-   Ternary operator:
    -   `$x ? 'yes' : 'no'`
-   Null-coalescing:
    -   `$a ?? 'default'`
-   Null-coalescing assignment:
    -   `$a ??= 42`
-   Null-conditional:
    -   `$obj?.Name`
    -   `$obj?[0]`

## Parallelism

-   `ForEach-Object -Parallel`
-   `Start-ThreadJob`

## Performance

-   ConciseView error formatting
-   Predictive IntelliSense (PSReadLine)
-   Faster engine/runtime (.NET)

## New Operators

-   `??`
-   `??=`
-   `?.`
-   `?[]`
-   `&&`
-   `||`

## New Cmdlets

-   `Get-Error`
-   `Join-String`
-   `Test-Json`
-   `ConvertFrom-CliXml`

## Improved JSON

-   Better `ConvertTo-Json`
-   Better `ConvertFrom-Json`
-   `Test-Json`

## Cross-platform

-   Native Linux/macOS support
-   SSH remoting:
    -   `New-PSSession -HostName`
-   Improved ANSI terminal support

## Experimental / Modern Features

-   `Enable-ExperimentalFeature`
-   `Get-ExperimentalFeature`

## Compatibility

-   Windows Compatibility module (`Import-Module -UseWindowsPowerShell`)

## Package & Gallery

-   Modern `PSResourceGet` (`Install-PSResource`, etc.)

## Miscellaneous

-   `$IsWindows`
-   `$IsLinux`
-   `$IsMacOS`
-   `Get-Error`
-   Improved progress rendering
-   UTF-8 by default
-   Better native command argument passing
-   More predictable error views
