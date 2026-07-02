# PowerShell Feature Reference

## Windows PowerShell 5.1

### Language

- Variables: `$x = 1`
- Arrays
- Hashtables
- Ordered hashtables
- Strings
- Here-strings
- String interpolation
- Escape sequences
- Regular expressions
- Functions
- Advanced functions
  - `[CmdletBinding()]`
  - `param()`
  - `begin`
  - `process`
  - `end`
  - `dynamicparam`
- Classes
- Enums
- Pipelines
- Script blocks
- Splatting
- Subexpressions: `$()`
- Array subexpressions: `@()`
- Type accelerators
- Casting
- Enumerators
- Automatic variables
  - `$_`
  - `$PSItem`
  - `$Args`
  - `$Error`
  - `$Matches`
  - `$LASTEXITCODE`
  - `$PSVersionTable`
  - `$MyInvocation`
  - `$PSScriptRoot`
  - `$PSCommandPath`
- Preference variables
  - `$ErrorActionPreference`
  - `$VerbosePreference`
  - `$DebugPreference`
  - `$WarningPreference`
  - `$InformationPreference`
- Parameter validation
  - `[ValidateSet()]`
  - `[ValidateRange()]`
  - `[ValidatePattern()]`
  - `[ValidateScript()]`
  - `[AllowNull()]`
  - `[AllowEmptyString()]`
- Parameter binding
  - `Mandatory`
  - `Position`
  - `ValueFromPipeline`
  - `ValueFromPipelineByPropertyName`
  - `HelpMessage`
- Control flow
  - `if`
  - `switch`
  - `for`
  - `foreach`
  - `while`
  - `do`
  - `break`
  - `continue`
  - `return`
- Error handling
  - `try`
  - `catch`
  - `finally`
  - `throw`
- Scopes
  - `$global:`
  - `$script:`
  - `$local:`
  - `$private:`
- Using statements
  - `using module`
  - `using namespace`

---

### Pipeline

- Object pipeline
- Pipeline input by value
- Pipeline input by property name
- Common parameters
  - `-Verbose`
  - `-Debug`
  - `-ErrorAction`
  - `-ErrorVariable`
  - `-WarningAction`
  - `-InformationAction`
- `Tee-Object`

---

### Objects

- `PSCustomObject`
- `New-Object`
- `Add-Member`
- Properties
- Methods
- Note properties
- Script properties
- Extended Type System (ETS)

---

### Cmdlets

#### Discovery

- `Get-Command`
- `Get-Help`
- `Update-Help`
- `Save-Help`
- `Get-Member`

#### Object Manipulation

- `Select-Object`
- `Where-Object`
- `ForEach-Object`
- `Sort-Object`
- `Group-Object`
- `Measure-Object`
- `Compare-Object`

#### Formatting

- `Format-Table`
- `Format-List`
- `Format-Wide`
- `Format-Custom`

#### Output

- `Write-Output`
- `Write-Host`
- `Write-Verbose`
- `Write-Debug`
- `Write-Warning`
- `Write-Information`
- `Write-Error`
- `Out-File`
- `Out-GridView`
- `Export-Csv`
- `Import-Csv`
- `ConvertTo-Json`
- `ConvertFrom-Json`
- `Export-Clixml`
- `Import-Clixml`

---

### Streams

- Success
- Error
- Warning
- Verbose
- Debug
- Information
- Progress
- Redirection
  - `>`
  - `>>`
  - `2>`
  - `2>&1`
  - `*>`

---

### Providers

- FileSystem
- Registry
- Certificate
- Environment
- Variable
- Alias
- Function
- WSMan

---

### File & Text

- `Get-Content`
- `Set-Content`
- `Add-Content`
- `Clear-Content`
- `Copy-Item`
- `Move-Item`
- `Rename-Item`
- `Remove-Item`
- `New-Item`
- `Test-Path`
- `Get-ChildItem`
- `Select-String`
- `Get-FileHash`

---

### Networking

- `Invoke-WebRequest`
- `Invoke-RestMethod`
- `Test-Connection`
- `Resolve-DnsName`
- `Test-NetConnection`

---

### Modules

- `Import-Module`
- `Remove-Module`
- `Get-Module`
- `Export-ModuleMember`
- `New-ModuleManifest`
- Module auto-loading
- Script modules (`.psm1`)
- Binary modules
- Module manifests

---

### Remoting

- `Enable-PSRemoting`
- `Enter-PSSession`
- `Exit-PSSession`
- `New-PSSession`
- `Get-PSSession`
- `Remove-PSSession`
- `Invoke-Command`
- Implicit remoting
- Session configurations

---

### Jobs

- `Start-Job`
- `Get-Job`
- `Receive-Job`
- `Wait-Job`
- `Stop-Job`
- `Remove-Job`

---

### CIM / WMI

- `Get-CimInstance`
- `New-CimSession`
- `Remove-CimSession`
- `Invoke-CimMethod`

---

### Desired State Configuration (DSC)

- Configurations
- Resources
- MOF generation
- `Start-DscConfiguration`
- `Test-DscConfiguration`
- `Get-DscConfiguration`

---

### Security

- Execution policy
- Code signing
- Secure strings
- Credentials
- Constrained Language Mode
- Just Enough Administration (JEA)

---

### Events

- `Register-ObjectEvent`
- `Register-WmiEvent`
- `Get-Event`
- `Wait-Event`
- `Remove-Event`
- `Unregister-Event`

---

### Debugging & Diagnostics

- `Set-PSBreakpoint`
- `Get-PSBreakpoint`
- `Remove-PSBreakpoint`
- `Trace-Command`
- `Start-Transcript`
- `Stop-Transcript`

---

### Package Management

- `Find-Package`
- `Install-Package`
- `Uninstall-Package`
- `Find-Module`
- `Install-Module`
- `Update-Module`
- `Uninstall-Module`

---

### Development

- Comment-based help
- Script Analyzer
- PowerShell ISE
- VS Code PowerShell Extension
- `Register-ArgumentCompleter`

---

### Testing

- Pester
- Test discovery
- Assertions
- Mocking

---

### Common Utility

- `Measure-Command`
- `Start-Process`
- `Stop-Process`
- `Wait-Process`
- `Get-Date`
- `Get-Random`
- `Start-Sleep`
- `Get-Clipboard`
- `Set-Clipboard`

---

# PowerShell 7.6 Features (Not in Windows PowerShell 5.1)

## Language

- Pipeline chain operators
  - `&&`
  - `||`
- Ternary operator
- Null-coalescing operator (`??`)
- Null-coalescing assignment (`??=`)
- Null-conditional member access (`?.`)
- Null-conditional index operator (`?[]`)
- `clean` block in advanced functions
- Improved parser
- Improved error messages

---

## Parallelism

- `ForEach-Object -Parallel`
- `Start-ThreadJob`
- Runspace-based parallel execution
- `-ThrottleLimit`

---

## Performance

- Faster startup
- Faster pipeline execution
- Faster .NET runtime
- Reduced memory usage
- ConciseView error formatting
- Predictive IntelliSense (PSReadLine)

---

## New Operators

- `??`
- `??=`
- `?.`
- `?[]`
- `&&`
- `||`

---

## New Cmdlets

- `Get-Error`
- `Join-String`
- `Test-Json`
- `ConvertFrom-CliXml`
- `ConvertFrom-Markdown`
- `Get-Uptime`

---

## Improved JSON

- Better `ConvertTo-Json`
- Better `ConvertFrom-Json`
- `Test-Json`
- Improved depth handling
- Better performance

---

## Native Command Improvements

- Better argument passing
- Better quoting behavior
- Native stderr handling
- `$PSNativeCommandUseErrorActionPreference`

---

## Cross-platform

- Native Linux support
- Native macOS support
- SSH remoting
- OpenSSH integration
- Improved ANSI terminal support
- VT100 color support
- Cross-platform clipboard support

---

## Experimental Features

- `Enable-ExperimentalFeature`
- `Disable-ExperimentalFeature`
- `Get-ExperimentalFeature`

---

## Compatibility

- Windows Compatibility module
- `Import-Module -UseWindowsPowerShell`

---

## Package & Gallery

- PSResourceGet
- `Find-PSResource`
- `Install-PSResource`
- `Update-PSResource`
- `Uninstall-PSResource`

---

## Security

- SecretManagement
- SecretStore
- Improved certificate support

---

## Miscellaneous

- `$IsWindows`
- `$IsLinux`
- `$IsMacOS`
- `$EnabledExperimentalFeatures`
- UTF-8 by default
- Improved progress rendering
- Better native command argument passing
- Better error views
- Improved ANSI rendering
- Cross-platform filesystem behavior
- Improved tab completion
- Better remoting reliability
- .NET 8/9 runtime support
```
