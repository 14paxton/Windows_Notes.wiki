# [WingetCLI](https://github.com/microsoft/winget-cli)
- [WingetRun](https://github.com/winget-run)
- [Customize Settings](https://github.com/microsoft/winget-cli/blob/master/doc/Settings.md)

> [Logitech Package Repo](https://github.com/microsoft/winget-pkgs/tree/master/manifests/l/Logitech/UnifyingSoftware)
>> install ex.

```powershell
winget install --id Logitech.UnifyingSoftware --force --accept-package-agreements --accept-source-agreements -h -l "C:\Users\Brandon003842\LogiTech"
```

--- 

## Quick Scripts
- Upgrade
```bash
winget upgrade --all --include-unknown
```

***

# Chocolatey
> install using nuget