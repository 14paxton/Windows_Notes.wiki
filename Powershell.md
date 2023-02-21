- [Install](https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell-on-windows?view=powershell-7.3)
     
     > By default the package is installed to ```$env:ProgramFiles\PowerShell\<version>```
     > You can launch PowerShell via the Start Menu or ```$env:ProgramFiles\PowerShell\<version>\pwsh.exe```

- Note

   > PowerShell 7.3 installs to a new directory and runs side-by-side with Windows PowerShell 5.1.
   > PowerShell 7.3 is an in-place upgrade that replaces PowerShell 7.0 and lower.

> PowerShell 7.3 is installed to ```$env:ProgramFiles\PowerShell\7```
> The ```$env:ProgramFiles\PowerShell\7``` folder is added to ```$env:PATH```
> Folders for previously released versions are deleted

---

```powershell
dotnet tool install --global PowerShell
```

```powershell
msiexec.exe /package PowerShell-7.3.2-win-x64.msi /quiet ADD_EXPLORER_CONTEXT_MENU_OPENPOWERSHELL=1 ADD_FILE_CONTEXT_MENU_RUNPOWERSHELL=1 ENABLE_PSREMOTING=1 REGISTER_MANIFEST=1 USE_MU=1 ENABLE_MU=1 ADD_PATH=1
```

# [Releases](https://github.com/PowerShell/PowerShell/releases)
## Update PowerShell using Windows Package Manager (winget)
```powershell
winget upgrade Microsoft.PowerShell
```
## You also can install PowerShell by using below command via winget
```powershell
winget install Microsoft.PowerShell
```
> update

```powershell
msiexec.exe /fmu .\PowerShell-7.3.0-win-x64.msi USE_MU=1 ENABLE_MU=1
```

- [winget in Microsoft Docs](https://learn.microsoft.com/en-us/windows/package-manager/winget/)
- [winget in GitHub repository](https://github.com/microsoft/winget-cli)

***

# Environment
> There are 3 scopes of what is called Environment Variables:
```[System.EnvironmentVariableTarget]::Machine```

```[System.EnvironmentVariableTarget]::User```

```[System.EnvironmentVariableTarget]::Process```

---

> To get list of variables, you can use

```[System.Environment]::GetEnvironmentVariables($scope)```

```
[System.Environment]::GetEnvironmentVariables() 
# This will mix all scopes in one output
```
---

> To set variable, you can use

```[System.Environment]::SetEnvironmentVariable($varName, $varValue, $scope)```

---

> If $scope is Machine or User, it will try to store data, otherwise it will throw an exception.

---
---

- ```$Env:```

> is actually a virtual PowerShell drive and environment variables are items on it. There is a special provider Get-PSProvider -PSProvider Environment
> that implements this method of accessing to environment in powershell.

***

> You can run '''Get-ChildItem -Path 'Env:\''''
> and this is exactly the same as ```[System.Environment]::GetEnvironmentVariables()```
> without specifying scope.

***

## Quick Scripts
### - Get version
```powershell
$PSVersionTable
```

### Run As Admin
```powershell
if (!([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltInRole] "Administrator")) { Start-Process powershell.exe "-NoProfile -ExecutionPolicy Bypass -File `"$PSCommandPath`" `"$args`"" -Verb RunAs; exit } Start-Process -FilePath 'C:\Users\Brandon003842\Downloads\ConnectUtility_2.30.9_Logitech.exe' -WorkingDirectory 'C:\Users\Brandon003842\LogiTech' -Verb RunAs
```

### rename and expand zip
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
### set env variable
```powershell
$env:AZURE_RESOURCE_GROUP = 'MyTestResourceGroup'
```
#### set env variable persistently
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

## Package Managers
### [WingetCLI](https://github.com/microsoft/winget-cli)
- [WingetRun](https://github.com/winget-run)
- [Customize Settings](https://github.com/microsoft/winget-cli/blob/master/doc/Settings.md)

> [Logitech Package Repo](https://github.com/microsoft/winget-pkgs/tree/master/manifests/l/Logitech/UnifyingSoftware)
>> install ex.

```powershell
winget install --id Logitech.UnifyingSoftware --force --accept-package-agreements --accept-source-agreements -h -l "C:\Users\Brandon003842\LogiTech"
```

--- 

#### Quick Scripts
- Upgrade
```bash
winget upgrade --all --include-unknown
```

***

### Chocolatey
> install using nuget