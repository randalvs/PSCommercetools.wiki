# Tutorial

Follow this tutorial (or parts of it) to get familiar with working with the PowerShell Commercetools provider.

To follow along, you should have a general understanding of PowerShell (including how modules and drives work) and a working knowledge of the [commercetools API](https://docs.commercetools.com/api).
## Setup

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

## Starting the provider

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

## Manage Commercetools drives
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

## Get Commercetools entities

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

## Create Commercetools entity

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

## Update Commercetools entity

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

Update-Item shop:\channels\5bd9c117-38bb-469f-b4b1-90677767fd2b -Version 1 -Actions $actions
```

> This will update the name of the channel with guid `5bd9c117-38bb-469f-b4b1-90677767fd2b` to `Updated Test Channel`.

## Delete Commercetools entity

**Prerequisites**

> Commercetools drive with name 'shop' (see [Create a new Commercetools drive](##Create a new Commercetools drive))

#### Delete a channel

> Existing entities can be deleted by using the `Remove-Item` cmdlet.

1. Start a new PowerShell session or use an existing session.
2. Type:

```powershell
Remove-Item -Path shop:\channels\5bd9c117-38bb-469f-b4b1-90677767fd2b -Version 1
```

> This will delete the channel with guid `5bd9c117-38bb-469f-b4b1-90677767fd2b`.

# Cmdlets reference
## ConvertTo-CtJson cmdlet

Converts a Commercetools entity to JSON representation.

> **_!_** This cmdlet works similar to the cmdlet [ConvertTo-Json](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/convertto-json) from Microsoft.PowerShell.Utility module but uses a configured json serializer from the Commercetools SDK to correctly convert Commercetools objects to Json.

### Syntax

```powershell
ConvertTo-CtJson [-Path <string[]>]
                 [-Prettify]
```

#### Parameters

- **Path** (optional)

  Array of paths to the entity to convert to Json.
  If the path is ommitted the current location will be used or the path value must come from a piped drive entity container object (see samples).

- **Prettify** (optional)

Pretty prints the Json in a human readable format. Default is true.

#### Samples

```powershell
ConvertTo-CtJson -Path ct-abc:\channel\bccdc935-f3d3-498c-8873-3b72e74a32d4
```

```powershell
ConvertTo-CtJson -Path ct-abc:\channels\bccdc935-f3d3-498c-8873-3b72e74a32d4, ct-abc:\channels\c5d5072a-2604-4c09-a9e4-ea904875a55e
```

```powershell
ConvertTo-CtJson -Path ct-abc:\channels\bccdc935-f3d3-498c-8873-3b72e74a32d4 -Prettify:$false
```

```powershell
Get-ChildItem -Path ct-abc:\channels | ConvertTo-CtJson -Prettify:$false | Set-Clipboard
```

## Get-ChildItem cmdlet

Returns (a subset of) the child items of a Commercetools entity container.

### Syntax

```powershell
Get-ChildItem [-Path <string[]>]
              [-Filter <string>]
              [-Sort <string>]
              [-Expands <string[]>]
              [-Limit <uint>]
              [-OffSet <uint>]
              [-WithNoTotal ]
              [-WithCount]
```

#### Parameters

- **Path** (optional)

  Array of paths to the entity containers for which the childs entities need to be fetched.
  If the path is ommitted the current location will be used or the path value must come from a piped drive entity
  container object (see samples).

- **Filter** (optional)

  Commercetools expresssion to filter results returned.
  See: [https://docs.commercetools.com/api/predicates/query](https://docs.commercetools.com/api/predicates/query)

- **Sort** (optional)

  Commercetools expression to sort the results ascending or descending.
  See: [https://docs.commercetools.com/api/general-concepts#sorting](https://docs.commercetools.com/api/general-concepts#sorting)

- **Expands** (optional)

  Commercetools expression(s) to expand the results. Returned objects will be expanded with additional data of
  referenced
  entities.
  See: [https://docs.commercetools.com/api/general-concepts#reference-expansion](https://docs.commercetools.com/api/general-concepts#reference-expansion)

- **Limit** (optional)

  Result set will be limited to number specified. Defaults to 20 and maximum is 500.
  See: [https://docs.commercetools.com/api/general-concepts#limit](https://docs.commercetools.com/api/general-concepts#limit)

- **OffSet** (optional)

  Number of items to skip in the result set.
  See [https://docs.commercetools.com/api/general-concepts#offset](https://docs.commercetools.com/api/general-concepts#offset)

- **WithNoTotal** (optional)

  Don't show totals (more efficient).

- **WithCount** (optional)

  Show totals above list of entities or in case of the root show totals next to each entity container.

#### Samples

```powershell
Get-ChildItem -Path ct-abc:\products
```

```powershell
Get-ChildItem -Path ct-abc:\ | Where-Object { $_.Name -eq 'carts'} | Get-ChildItem
```

```powershell
Get-ChildItem -Path ct-abc:\carts -Filter 'customerEmail="michael-williams@ehlt.com"'
```

```powershell
Get-ChildItem -Path ct-abc:\carts -Sort 'lastModifiedAt desc'
```

```powershell
Get-ChildItem -Path ct-abc:\products -Expands 'masterData.current.categories[*]'
```

```powershell
Get-ChildItem -Path ct-abc:\products -Limit 500
```

```powershell
Get-ChildItem -Path ct-abc:\products -Offset 10
```

```powershell
Get-ChildItem -Path ct-abc:\products -WithNoTotal
```

```powershell
Get-ChildItem -Path ct-abc:\products -WithCount
```

```powershell
Get-ChildItem -Path ct-abc:\
```

```powershell
Get-ChildItem -Path ct-abc:\ -WithCount
```

#### Root

Executing this cmdlet with the path parameter pointing to the root of the drive (see last two samples above) will return
a list of the entity containers that are supported by the provider. Only the '-WithCount' parameter is allowed in this
case. Providing other parameters will result in an exception. The output will look something like this:

![get-childitem on root](images/get-childitem_root.jpg)

## Get-Item cmdlet

Returns a Commercetools entity.

### Syntax

```powershell
Get-ChildItem [-Path <string[]>]
              [-Expands <string>]
```

#### Parameters

- **Path** (optional)

  Array of paths to the entity to be fetched.
  If the path is ommitted the current location will be used or the path value must come from a piped drive entity
  container object (see samples).

- **Expands** (optional)

  Commercetools expression(s) to expand the result. Returned object will be expanded with additional data of referenced
  entities.
  See: [https://docs.commercetools.com/api/general-concepts#reference-expansion](https://docs.commercetools.com/api/general-concepts#reference-expansion)

#### Samples

```powershell
Get-Item -Path ct-abc:\products\cd7ae8a9-ad1a-40a4-a78e-4b433f716513
```

```powershell
Get-Item -Path ct-abc:\products\cd7ae8a9-ad1a-40a4-a78e-4b433f716513 -Expands 'productType'
```

```powershell
Get-ChildItem -Path ct-abc:\products | Get-Item
```

## New-Item cmdlet

Creates a new Commercetools entity.

### Syntax

```powershell
New-Item [-Path <string>]
         [-Value <string>]
         [-Expands <string[]>]
```

#### Parameters

- **Path** (mandatory)

  Path to the entity container that is the parent of the entity to be created.

- **Value** (mandatory)

  Json representation of the entity draft to create.

- **Expands** (optional)

  Commercetools expression(s) to expand the results. Returned objects will be expanded with additional data of
  referenced entities.
  See: [https://docs.commercetools.com/api/general-concepts#reference-expansion](https://docs.commercetools.com/api/general-concepts#reference-expansion)

#### Samples

```powershell
New-Item -Path ct-abc:\channels -Value '{"key" : "test-channel", "name" : {"en-US" : "Test Channel"}}'
```

```powershell
New-Item -Path ct-abc:\apiclients -Value '{"key" : "test-api-client"}'
```

## New-PSDrive cmdlet

Adds a new drive connected to the API of a Commercetools project.

### Syntax

```powershell
New-PSDrive -PSProvider PSCommercetools
            -Name <string>
            -Root <string>
            -ProjectKey <string>
            -ClientId <string>
            -ClientSecret <string>
            -Scopes <string>
            [-ApiBaseAddress <string>]
            [-AuthorizationBaseAddress <string>]
```

#### Parameters

- **PSProvider** (mandatory)

  Value must be set to 'PSCommercetools' in order to use Powershell provider for Commercetools.

- **Name** (mandatory)

  Name of the drive. Used to reference the drive in paths.

- **Root** (mandatory)

  The root of the drive to create. This must be a concatenation of the drive name, followed by ':\' and optionally a sub path. The sub path can only exists of entity containers.

- **ProjectKey** (mandatory)

  Commercetools Api project key.

- **ClientId** (mandatory)

  Commercetools Api client id

- **ClientSecret** (mandatory)

  Commercetools Api client secret

- **Scopes** (mandatory)

  Commercetools Api scopes

- **ApiBaseAddress** (optional)

  Commercetools Api base url (defaults to: https://api.europe-west1.gcp.commercetools.com/).

- **AuthorizationBaseAddress** (optional)

  Commercetools Api authorization base url (defaults to: https://auth.europe-west1.gcp.commercetools.com/).

#### Samples

```powershell
New-PSDrive -PSProvider PSCommercetools `
            -Name ct-abc `
            -Root abc-company:\ `
            -ProjectKey abc-company `
            -ClientId abcdef1234abcdesfd `
            -ClientSecret Abac123avd343dfas3 `
            -Scopes manage_project:abc-company `
```

```powershell
New-PSDrive -PSProvider PSCommercetools `
            -Name ct-abc-prdct `
            -Root abc-company:\products `
            -ProjectKey abc-company `
            -ClientId abcdef1234abcdesfd `
            -ClientSecret Abac123avd343dfas3 `
            -Scopes manage_project:abc-company `
```

#### Default drive

The provider supports initialization of a default drive. This is a drive (named `ct-default`) that is configured and connected automatically whenever the provider module is loaded. In order to use the default drive, an .env file needs to be placed in the [PowerShell profile folder](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_profiles?view=powershell-7.5).

> **_!_** The profile folder can be found by executing $profile at a PowerShell prompt.

The contents of the .env file should look like this:

```
CTP_PROJECT_KEY=abc-company
CTP_CLIENT_SECRET=Abac123avd343dfas3
CTP_CLIENT_ID=abcdef1234abcdesfd
CTP_AUTH_URL=https://auth.europe-west1.gcp.commercetools.com
CTP_API_URL=https://api.europe-west1.gcp.commercetools.com
CTP_SCOPES=manage_project:abc-company
```

or with default url's:

```
CTP_PROJECT_KEY=abc-company
CTP_CLIENT_SECRET=Abac123avd343dfas3
CTP_CLIENT_ID=abcdef1234abcdesfd
CTP_SCOPES=manage_project:abc-company
```

![initialize default drive](images/initialize_default_drive.jpg)

> **_!_** If you want to temporarly skip initializing the default drive you can remove the .env file or you can set the variable `$SkipInitializeDefaultCommercetoolsDrive` to true before loading the provider module. This will skip initializing the default drive while an .env file is still be present in the profile folder.

## Publish-Product cmdlet

Publishes a Commercetools product

### Syntax

```powershell
Publish-Product [-Path <string[]>]
                [-Scope]
```

#### Parameters

- **Path** (optional)

  Array of paths to the products to publish.
  If the path is ommitted the current location will be used or the path value must come from a piped drive entity container object (see samples).

- **Scope** (optional)

The scope controls which part of the product information is published. Defaults to 'All'. See: [https://docs.commercetools.com/api/projects/products#productpublishscope](https://docs.commercetools.com/api/projects/products#productpublishscope)

#### Samples

```powershell
Publish-Product -Path ct-abc:\products\9579e2a9-f122-4d65-b436-8b4f2ff5b0f2
```

```powershell
Publish-Product -Path ct-abc:\products\9579e2a9-f122-4d65-b436-8b4f2ff5b0f2, ct-abc:\products\51c09fcd-40d3-4985-95b1-5d8f712f66d5
```

```powershell
Publish-Product -Path ct-abc:\products\9579e2a9-f122-4d65-b436-8b4f2ff5b0f2 -Scope Prices
```

```powershell
Publish-Product -Path ct-abc:\products\9579e2a9-f122-4d65-b436-8b4f2ff5b0f2 -Scope All
```

```powershell
Get-ChildItem -Path ct-abc:\products | Publish-Product
```

## Remove-Item cmdlet

Deletes an entity from Commercetools.

### Syntax

```powershell
    Remove-Item [-Path <string[]>]
                [-Version <long>]
                [-Expands <string[]>]         
```

#### Parameters

- **Path** (mandatory)

  Array of paths to the entities that need to be removed.

- **Version** (optional)

  Version of the entity to remove. Will be checked against the current version if provided as a safeguard to delete the correct data.
  It is recommended to always provide the version.

- **Expands** (optional)

  Commercetools expression(s) to expand the results. Returned objects will be expanded with additional data of
  referenced
  entities.
  See: [https://docs.commercetools.com/api/general-concepts#reference-expansion](https://docs.commercetools.com/api/general-concepts#reference-expansion)

#### Samples

```powershell
Remove-Item -Path ct-abc:\channels\e81116d0-fb6a-42c2-b38a-e1550720229e -Version 1
```

```powershell
Remove-Item -Path ct-abc:\channels\ad2fabce-6088-4af0-bfed-2c5415b1ba13, ct-abc:\channels\feaeb2c1-9c2f-400b-95db-bad37e74b868
```

```powershell
Get-Item -Path ct-abc:\channels\e81116d0-fb6a-42c2-b38a-e1550720229e | Remove-Item
```

## Remove-PSDrive cmdlet

Removes a drive pointing to the API of a Commercetools project.

### Syntax

```powershell
Remove-PSDrive [-Name <string>]
```

#### Parameters

- **Name** (optional)

  The name of the drive to remove. When omitted the input of this cmdlet must come from a piped drive object (see samples).

#### Samples

```powershell
Remove-PSDrive -Name ct-abc
```

```powershell
Get-PsDrive ct-abc | Remove-PSDrive
```

## Set-Location cmdlet

Changes the current path location of the drive.

### Syntax

```powershell
Set-Location [-Path <string>]
```

#### Parameters

- **Path** (mandatory)

  The path to switch the current location of the drive to.

#### Samples

```powershell
Set-Location -Path ct-abc:\
```

```powershell
Set-Location -Path ct-abc:\products
```

```powershell
Set-Location -Path ct-abc:\channels
```

```powershell
Set-Location -Path .\carts
```

```powershell
Set-Location -Path .\carts
```

```powershell
Set-Location -Path ..\carts
```

```powershell
Set-Location -Path ..
```

## Test-Path cmdlet

Tests if an entity or entity container exists in Commercetools.

### Syntax

```powershell
Test-Path [-Path <string[]>]
```

#### Parameters

- **Path** (mandatory)

  The paths to check if they exist.

#### Samples

```powershell
Test-Path -Path ct-abc:\orders\e81116d0-fb6a-42c2-b38a-e1550720229e
```

```powershell
Test-Path -Path ct-abc:\orders\e81116d0-fb6a-42c2-b38a-e1550720229e, ct-abc:\orders\ad2fabce-6088-4af0-bfed-2c5415b1ba13
```

## Unpublish-Product cmdlet

Unpublishes a Commercetools product

### Syntax

```powershell
Unpublish-Product [-Path <string[]>]
```

#### Parameters

- **Path** (optional)

  Array of paths to the products to unpublish.
  If the path is ommitted the current location will be used or the path value must come from a piped drive entity container object (see samples).

#### Samples

```powershell
Unpublish-Product -Path ct-abc:\products\9579e2a9-f122-4d65-b436-8b4f2ff5b0f2
```

```powershell
Unpublish-Product -Path ct-abc:\products\9579e2a9-f122-4d65-b436-8b4f2ff5b0f2, ct-abc:\products\51c09fcd-40d3-4985-95b1-5d8f712f66d5
```

```powershell
Get-ChildItem -Path ct-abc:\products | Unpublish-Product
```

## Update-Item cmdlet

Updates an existing Commercetools entity.

### Syntax

```powershell
Update-Item [-Path <string[]>]
            [-Version <long>]
            [-Actions <string>]
            [-CustomObjectDraft <string>]
            [-Expands <string[]>]
```

- **Path** (optional)

  Path to the Commercetools entity to be updated.
  If the path is ommitted the current location will be used or the path value must come from a piped drive entity
  container object (see samples).

- **Version** (optional)

  Version of the entity to update. Will be checked against the current version if provided as a safeguard to update the correct data. 
  It is recommended to always provide the version.

- **Actions** (optional)

  Action object or Json to be performed on the Commercetools entity.

- **CustomObjectDraft** (optional)

  Draft of the custom object to update.

- **Expands** (optional)
  Commercetools expression(s) to expand the results. Returned objects will be expanded with additional data of
  referenced entities.
  See: [https://docs.commercetools.com/api/general-concepts#reference-expansion](https://docs.commercetools.com/api/general-concepts#reference-expansion)

> **_!_** When updating a custom object the `CustomObjectDraft` parameter needs to be specified. When updating other
> Commercetools entities the `Actions` parameter needs to be specified. The two parameters cannot be used together in a
> single statement.

> **_!_** Updating an api-client is not possible. You can only create or delete an api-client.

#### Samples

```powershell
Update-Item -Path ct-abc:\products\006754dd-c316-4d56-96a0-9761137088b6 -Version 1 -Actions '[{"action": "changeName",  "name": { "en-US": "Updated Product Name" }}]'
```

```powershell
Get-Item -Path ct-abc:\products\006754dd-c316-4d56-96a0-9761137088b6 | Update-Item -Version 1 -Actions '[{"action": "changeName",  "name": { "en-US": "Updated Product Name" }}]'
```

```powershell
Add-Type -Path "c:\libs\commercetools\commercetools.Sdk.Api.dll"

$nameLocalizedString = [commercetools.Sdk.Api.Models.Common.LocalizedString]::new()
$nameLocalizedString.Add("en", "new Channel Name EN")

$actionsList = [System.Collections.Generic.List[commercetools.Sdk.Api.Models.Channels.IChannelUpdateAction]]@(
    [commercetools.Sdk.Api.Models.Channels.ChannelChangeKeyAction]@{ Key = "myNewChannelKey" },
    [commercetools.Sdk.Api.Models.Channels.ChannelChangeNameAction]@{ Name = $nameLocalizedString }
)

Update-Item -Path ct-test:\channels\006754dd-c316-4d56-96a0-9761137088b8 -Version 1 -Actions $actionsList
```

```powershell
Update-Item -Path ct-test:\customobjects\006754dd-c316-4d56-96a0-9761137088b7 -CustomObjectDraft {"container": "myContainer", "key": "myKey", "value": { "customObjectValue": {"field1" : "value1"}}}
```

