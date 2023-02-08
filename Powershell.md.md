# Powershell
## Quick Scripts
### - Get version
```powershell
$PSVersionTable
```

### - rename and expand zip
```powershell
Rename-Item .\Ubuntu.appx .\Ubuntu.zip
Expand-Archive .\Ubuntu.zip .\Ubuntu
```

### - execute
```powershell
Start-Process test.exe
#or
Invoke-Expression -Command "path...test.exe"
```
### - set env variable
```powershell
$env:AZURE_RESOURCE_GROUP = 'MyTestResourceGroup'
```
#### -- set env variable persistently
```powershell
[System.Environment]::SetEnvironmentVariable('ResourceGroup','AZ_Resource_Group')
```

## Get execution policy
```
 Get-ExecutionPolicy. If it returns Restricted, then run Set-ExecutionPolicy AllSigned or Set-ExecutionPolicy Bypass -Scope Process
```

*** 

## WSL
- get list of distros
```powershell
wslconfig /l
```

- run wsl
```powershell
wsl
```