# Powershell
## Quick Scripts
- Get version
```powershell
$PSVersionTable
```

- rename and expand zip
```powershell
Rename-Item .\Ubuntu.appx .\Ubuntu.zip
Expand-Archive .\Ubuntu.zip .\Ubuntu
```

## Get execution policy
```
 Get-ExecutionPolicy. If it returns Restricted, then run Set-ExecutionPolicy AllSigned or Set-ExecutionPolicy Bypass -Scope Process
```

## WSL
- get list of distros
```powershell
wslconfig /l
```

- run wsl
```powershell
wsl
```