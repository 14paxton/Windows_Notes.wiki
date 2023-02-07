# Powershell
- Get version
```powershell
$PSVersionTable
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