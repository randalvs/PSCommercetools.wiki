# Manage Commercetools drives
## Prerequisites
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