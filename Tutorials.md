***
# Setup
## Prerequisites
> **Microsoft PowerShell 7.5** (or higher) is required to run the provider.
## Install
1. Start a new PowerShell session.
2. Type: 
```powershell
Install-Module PSCommercetools.Provider
```
> The provider will be downloaded from PowerShell gallery after which a warning will appear indicating it is an untrusted repository.
3. Press `Y` or `A` to continue.
## Update
1. Start a new PowerShell session.
2. Type: 
```powershell
Update-Module PSCommercetools.Provider
```
> The provider will be downloaded from PowerShell gallery after which a warning will appear indicating it is an untrusted repository.
3. Press `Y` or `A` to continue.
## Uninstall
1. Start a new PowerShell session.
2. Type: 
```powershell
Uninstall-Module PSCommercetools.Provider
```
## Installed versions overview
> As different versions of the provider can be installed side-by-side it might be necessary to get an overview of what versions are installed.
1. Start a new PowerShell session.
2. Type: 
```powershell
Get-Module PSCommercetools.Provider -ListAvailable
```
***
# Starting the provider
## Prerequisites
> Installed provider [(see Setup / Install)](#install).
## Manually start the provider
1. Start a new PowerShell session.
2. Type: 
```powershell
Import-Module PSCommercetools.Provider
```
## Start the provider automatically
> The provider can be loaded and started automatically when PowerShell starts by adding it to the PowerShell profile.
> Below descriptions are based on Windows OS. For other operation systems (MacOS or Linux) some steps might be different.
1. Start a new PowerShell session.
2. Type: 
```powershell
notepad $PROFILE
```
3. Add the following to the file:
```powershell
Import-Module PSCommercetools.Provider`
```
4. Save the file.
5. Close the PowerShell session.
6. Start a new PowerShell session.
> The provider will be loaded now and is ready to receive commands.
## Using the provider in Visual Studio Code
> The real strength of the provider shows when it is used in the PowerShell extensions for Visual Studio code. Powerful scripts can be build, executed and debugged. Also you can easily build an library with scripts that you can use over and over again.
### Prerequisites
> Installed provider [(see Setup / Install)](#install).

> Installed [Visual Studio Code](https://code.visualstudio.com/) with the [PowerShell extension](https://code.visualstudio.com/docs/languages/powershell).
1. Start a new Visual Studio Code session.
2. Make sure a terminal with PowerShell extensions active.
3. In the PowerShell terminal window type: 
```powershell
if (!(Test-Path -Path $PROFILE)) { New-Item -ItemType File -Path $PROFILE -Force } 
code $Profile
```
4. Add the following to the file:
```powershell
Import-Module PSCommercetools.Provider
```
5. Save the file.
6. Close the PowerShell session.
7. Start a new terminal with PowerShell extension active.
> The provider will be loaded now and is ready to receive commands and execute scripts.

> Implicit importing of modules is not (currently) supported by this provider.
## Unload the provider
1. In the active PowerShell session type:
```powershell
Remove-Module PSCommercetools.Provider -Force
```
# Manage Commercetools drives
## Prerequisites
> Installed provider [(see Setup / Install)](#install).

> Commercetools environment with [API client](https://docs.commercetools.com/api/getting-started/create-api-client) pointing to it.
## Create a new Commercetools drive
## Automatically