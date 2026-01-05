Follow this tutorial (or parts of it) to get familiar with working with the PowerShell Commercetools provider.

To follow along, you should have a general understanding of PowerShell (including how modules and drives work) and a working knowledge of the [commercetools API](https://docs.commercetools.com/api).
# Setup

**Prerequisites**

> **Microsoft PowerShell 7.5** (or higher) is required to run the provider.
#### Install
1. Start a new PowerShell session or use an existing session.
2. Type:
```powershell
Install-Module PSCommercetools.Provider
```
> The provider will be downloaded from PowerShell gallery after which a warning will appear indicating it is an untrusted repository.
3. Press `Y` or `A` to continue.
#### Update
1. Start a new PowerShell session or use an existing session.
2. Type:
```powershell
Update-Module PSCommercetools.Provider
```
> The provider will be downloaded from PowerShell gallery after which a warning will appear indicating it is an untrusted repository.
3. Press `Y` or `A` to continue.
#### Uninstall
1. Start a new PowerShell session or use an existing session.
2. Type:
```powershell
Uninstall-Module PSCommercetools.Provider
```
#### Installed versions overview
> As different versions of the provider can be installed side-by-side it might be necessary to get an overview of what versions are installed.
1. Start a new PowerShell session or use an existing session.
2. Type:
```powershell
Get-Module PSCommercetools.Provider -ListAvailable
```

# Starting the provider

**Prerequisites**

> Installed provider [(see Setup / Install)](#install).
#### Manually start the provider
1. Start a new PowerShell session or use an existing session.
2. Type:
```powershell
Import-Module PSCommercetools.Provider
```
#### Start the provider automatically
> The provider can be loaded and started automatically when PowerShell starts by adding it to the PowerShell profile.
> Below descriptions are based on Windows OS. For other operation systems (MacOS or Linux) some steps might be different.
1. Start a new PowerShell session or use an existing session.
2. Type:
```powershell
notepad $PROFILE
```
3. Add the following to the file:
```powershell
Import-Module PSCommercetools.Provider
```
4. Save the file.
5. Close the PowerShell session.
6. Start a new PowerShell session.
> The provider will be loaded now and is ready to receive commands.
#### Using the provider in Visual Studio Code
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
#### Unload the provider
1. In the active PowerShell session type:
```powershell
Remove-Module PSCommercetools.Provider -Force
```

# Manage Commercetools drives
**Prerequisites**

> Installed provider [(see Setup / Install)](#install).

> Commercetools project with [API client](https://docs.commercetools.com/api/getting-started/create-api-client) pointing to it. For this tutorial a 60 trial project (named `my-b2c-shop`) with prefilled [B2C demo data](https://docs.commercetools.com/merchant-center/getting-started/explore-b2c-sample-data) is used. The created API client has scopes `manage_project`, `manage_api_clients` and `view_api_clients`
#### Create a new Commercetools drive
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
#### Automatically create a default Commercetools drive
> The provider can be configured to automatically create a new Commercetools drive when a new PowerShell session is started.
1. Start a new PowerShell session or use an existing session.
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

#### Remove a Commercetools drive

> Removing a PSDrive disconnects the mapping to the Commercetools project for the current session. This does not delete any data within the Commercetools Merchant Center; it simply closes the local access point.

1. Start a new PowerShell session or use an existing session.
2. Type:

```powershell
Remove-PSDrive -Name shop
```

# Get Commercetools entities

**Prerequisites**

> Commercetools drive with name 'shop' (see [Create a new Commercetools drive](##Create a new Commercetools drive))

#### Get project entity

> The project entity is the top level container of a Commercetools project. It hosts child entities like products, carts, orders, etc.

1. Start a new PowerShell session or use an existing session.
2. Type:

```powershell
Get-ChildItem shop:\ -WithCount
```

> This will show a list of all child entities under the project entity along with the total number of entities currently in Commercetools. You can omit `WithCount` parameter to only list the child entities.

#### Get project child entities

> The get a paged list of project child entities like products, carts, orders, etc. also use the `Get-ChildItem` cmdlet.

1. Start a new PowerShell session or use an existing session.
2. Type:

```powershell
Get-ChildItem shop:\products -WithCount -WithTotal -Limit 500 -Sort "createdAt desc"
```

> This will show a list of 500 (`-Limit` parameter) products along with paging info (`-WithCount` and `-WithTotal` parameters) order by descending (`-Sort` parameter) created date. The parameters, `-Limit`, `-WithCount`, `-WithTotal` and `-Sort` are optional and can be omitted.

#### Get project child entity

> A single child entity can be fetched by specifying the correct path to the entity. The path should be in the format root:\entity name\entity guid.

1. Start a new PowerShell session or use an existing session.
2. Type:

```powershell
Get-ChildItem shop:\carts\d4e84f3b-6531-4a35-b3e4-fd0b8486d844 | Select-Object -Property *
```

> This will fetch the cart with guid `d4e84f3b-6531-4a35-b3e4-fd0b8486d844`. The output will be piped to the standard `Select-Object` cmdlet in order to show all properties of the cart.

#### Get Json of project child entity

1. Start a new PowerShell session or use an existing session.
2. Type:

```powershell
Get-Item shop:\products\5bd9c117-38bb-469f-b4b1-90677767fd2b -Expands "productType" | ConvertTo-CtJson
```

> This will fetch the cart with guid `d4e84f3b-6531-4a35-b3e4-fd0b8486d844`. The output will be piped to the `ConvertTo-CtJson` cmdlet in order to serialize the cart into json using a json serializer configured for Commercetools SDK entities. It will also expand (see: [reference expansion](https://docs.commercetools.com/api/general-concepts#reference-expansion)) the product type node inside the product.

#### Copy Json of project child entity check entity to clipboard

> When you need the json in another program you can use `Set-Clipboard` cmdlet to copy the output json to the clipboard.

1. Start a new PowerShell session or use an existing session.
2. Type:

```powershell
Get-Item shop:\products\5bd9c117-38bb-469f-b4b1-90677767fd2b | ConvertTo-CtJson | Set-Clipboard
```

> The json is now available on the clipboard, ready to be pasted into another application.

#### Open Json of project child entity in Visual Studio Code

As mentioned above in [Using the provider in Visual Studio Code](Using the provider in Visual Studio Code) the real strength of the provider shows when used in Visual Studio Code. The following is an example that shows this:

1. Start a new PowerShell session or use an existing session.
2. Type:

```powershell
function Open-JsonInVsCode {
    [CmdletBinding()]
    param (
        [Parameter(ValueFromPipeline = $true)]
        $json
    )

    $tempFile = [System.IO.Path]::GetTempFileName() -replace '\.tmp$', '.json'
    $json | Out-File -FilePath $tempFile -Encoding utf8
    code --reuse-window "$tempFile"
}

Get-Item shop:\products\5bd9c117-38bb-469f-b4b1-90677767fd2b | ConvertTo-CtJson | Open-JsonInVSCode
```

> This will create a reusable function `Open-JsonInVsCode` which can be reused. The `Get-Item` statement will show the json of the product in a new tab in Visual Studio Code.

# Create Commercetools entity

**Prerequisites**

> Commercetools drive with name 'shop' (see [Create a new Commercetools drive](##Create a new Commercetools drive))

#### Create a new channel

> New entities can be created by using the `New-Item` cmdlet.

1. Start a new PowerShell session or use an existing session.
2. Type:

```powershell
New-Item -Path shop:\channels -Value '{"key" : "test-channel", "name" : {"en-US" : "Test Channel"}}'
```

> This will create a new channel with key `test-channel` and name `Test Channel`.

# Update Commercetools entity

**Prerequisites**

> Commercetools drive with name 'shop' (see [Create a new Commercetools drive](##Create a new Commercetools drive))

#### Update a channel

> Existing entities can be updated by using the `Update-Item` cmdlet.

1. Start a new PowerShell session or use an existing session.
2. Type:

```powershell
$actions = @"
[
  {
    "action": "changeName",
    "name": { "en-US": "Updated Test Channel" }
  }
]
"@

Update-Item shop:\channels\5bd9c117-38bb-469f-b4b1-90677767fd2b -Actions $actions
```

> This will update the name of the channel with guid `5bd9c117-38bb-469f-b4b1-90677767fd2b` to `Updated Test Channel`.

# Delete Commercetools entity

**Prerequisites**

> Commercetools drive with name 'shop' (see [Create a new Commercetools drive](##Create a new Commercetools drive))

#### Delete a channel

> Existing entities can be deleted by using the `Remove-Item` cmdlet.

1. Start a new PowerShell session or use an existing session.
2. Type:

```powershell
Remove-Item shop:\channels\5bd9c117-38bb-469f-b4b1-90677767fd2b
```

> This will delete the channel with guid `5bd9c117-38bb-469f-b4b1-90677767fd2b`.



