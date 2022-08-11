**[C:\\Users\\bpaxton\\AppData\\Local\\Packages\\CanonicalGroupLimited.UbuntuonWindows_79rhkp1fndgsc\\LocalState\\rootfs]{.underline}**

**[Ubuntu for windows path]{.underline}**

**[https://docs.microsoft.com/en-us/windows/wsl/reference]{.underline}**

[\\\\wsl\$\\Ubuntu\\home\\bpaxton](file:///\\wsl$\Ubuntu\home\bpaxton)

C:\\Users\\bpaxton\\AppData\\Local\\Microsoft\\WindowsApps\\ubuntu.exe

wsl.exe \--distribution Ubuntu

###   Check time 
      - echo %date% %time% & tzutil /g

    -  output = "Central Standard Time"

###   Force delete

    -   **RMDIR /S /Q**

###    Change TimeZone

    -   check timezone tzutil /g

    -   list timezones tzutil /l

    -   set timezone tzutil /s

###  Create symbolic link

    -   mklink /D \"E:\\Path\\newFolder\" \"F:\\folderIwantToLinkFrom\"

###    Get WIFI password

    -   netsh wlan show profile ALLO1D67CF_5G key=clear

-   Power saver:\
    powercfg -duplicatescheme a1841308-3541-4fab-bc81-f71556f20b4a

-   Balanced:\
    powercfg -duplicatescheme 381b4222-f694-41f0-9685-ff5bb260df2e

-   High Performance:\
    powercfg -duplicatescheme 8c5e7fda-e8bf-4a96-9a85-a6e23a8c635c

-   Ultimate Performance (available since Windows 10 April 2018
    Update):\
    powercfg -duplicatescheme e9a42b02-d5df-448d-aa00-03f14749eb61

-change timeout

### You can enter the below commands to do so, the equivalent of setting
them to never:

powercfg /change standby-timeout-ac 0

powercfg /change standby-timeout-dc 0

powercfg /change monitor-timeout-ac 0

powercfg /change monitor-timeout-dc 0

powercfg /change hibernate-timeout-ac 0

powercfg /change hibernate-timeout-dc 0

AC and DC determine \'on battery\' and \'plugged in\', while 0 disables
these options.


### getting to control panel display setting,

Open win + r, enter shell:::{ED834ED6-4B5A-4bfe-8F11-A626DCB6A921}
-Microsoft.Personalization\\pageWallpaper
