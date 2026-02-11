
> [!NOTE] Pro Tips!
> Use PowerShell 2 or older as event logging was introduced in PowerShell 3! Look at PowerShell history to see commands that are used and may not get flagged! 


Get available modules:
```
Get-Module
```
Get execution policy settings for each scope on a host:
```
Get-ExecutionPolicy -List
```
Set execution policy:
```
Set-ExecutionPolicy Bypass -Scope Process
```
Return environment values such as key paths, users, computer information:
```
Get-ChildItem Env: | ft Key,Value
```
Get PowerShell history:
```
Get-Content $env:APPDATA\Microsoft\Windows\Powershell\PSReadline\ConsoleHost_history.txt
```
