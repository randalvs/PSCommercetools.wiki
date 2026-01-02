# Setup
**Prerequisites**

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





# Starting the provider

**Prerequisites**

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
**Prerequisites**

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
**Prerequisites**

> Installed provider [(see Setup / Install)](#install).

> Commercetools project with [API client](https://docs.commercetools.com/api/getting-started/create-api-client) pointing to it. For this tutorial a 60 trial project (named `my-b2c-shop`) with prefilled [B2C demo data](https://docs.commercetools.com/merchant-center/getting-started/explore-b2c-sample-data) is used. The created API client has scopes `manage_project`, `manage_api_clients` and `view_api_clients`
## Create a new Commercetools drive
> A PSDrive can be created to point to a specific Commercetools project. The drive is the entry point to send commands to the Commercetools project from PowerShell.
1. Start a new PowerShell session.
2. Type:
```powershell
New-PSDrive -PSProvider PSCommercetools `
     -Name shop `
     -Root shop:\ `
     -ProjectKey my-b2c-shop `
     -ClientId xxxxxxxxxxxxxxxxxxxxxxxx `
     -ClientSecret yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyy `
     -Scopes "manage_project:my-b2c-shop manage_api_clients:my-b2c-shop view_api_clients:my-b2c-shop"
```
> The `Root` value must be the same as the value used for `Name` with `:\` added to it.

> Use `ClientId` and `ClientSecret` values provided when creating the API client in Commercetools Merchant Center instead of dummy values above.
3. Type the following command to make sure the newly create drive is listed in the set of PowerShell drives.
```powershell
Get-PSDrive
```
## Automatically create a default Commercetools drive
> The provider can be configured to automatically create a new Commercetools drive when a new PowerShell session is started.
1. Start a new PowerShell session.
2. Type:
```powershell
New-Item -Path (Split-Path -Parent $PROFILE) -Name '.env' -ItemType File
notepad (Join-Path (Split-Path -Parent $PROFILE) '.env')
```
3. In the opened file set the content to:
```
CTP_PROJECT_KEY=my-b2c-shop
CTP_CLIENT_ID=xxxxxxxxxxxxxxxxxxxxxxxx
CTP_CLIENT_SECRET=yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyy
CTP_AUTH_URL=https://auth.europe-west1.gcp.commercetools.com
CTP_API_URL=https://api.europe-west1.gcp.commercetools.com
CTP_SCOPES=manage_project:my-b2c-shop manage_api_clients:my-b2c-shop view_api_clients:my-b2c-shop
```
4. Save and close the file
5. Close the PowerShell session.
6. Start a new PowerShell session.
7. Type the following command to make sure the newly create (with name `ct-default`) drive is listed in the set of PowerShell drives.
```powershell
Get-PSDrive
```

## Remove Commercetools drive

# Get Commercetools entities

## Get project entity

## Get project child entities

## Get project child entity

## Get Json of project child entity

## Copy Json of project child entity check entity to clipboard

## Open Json of project child entity in Visual Studio Code

# Create Commercetools entity

# Update Commercetools entity

# Delete Commercetools entity



