***
# Setup
## Prerequisites
> **Microsoft PowerShell 7.5** (or higher) is required to run the provider.
## Install
1. Start a new PowerShell session.
2. Type `Install-Module PSCommercetools.Provider`.
> The provider will be downloaded from PowerShell gallery after which a warning will appear indicating it is an untrusted repository.
3. Press `Y` or `A` to continue.
## Update
1. Start a new PowerShell session.
2. Type `Update-Module PSCommercetools.Provider`.
> The provider will be downloaded from PowerShell gallery after which a warning will appear indicating it is an untrusted repository.
3. Press `Y` or `A` to continue.
## Uninstall
1. Start a new PowerShell session.
2. Type `Uninstall-Module PSCommercetools.Provider`.
### Installed versions overview
> As different versions of the provider can be installed side-by-side it might be necessary to get an overview of what versions are installed.
1. Start a new PowerShell session.
2. Type `Get-Module PSCommercetools.Provider -ListAvailable`.
***
# Starting the provider
## Prerequisites
> Installed provider [(see Setup / Install)](#install).
## Manually start the provider
1. Start a new PowerShell session.
2. Type `Import-Module PSCommercetools.Provider`.
## Start the provider automatically
> The provider can be loaded and started automatically when PowerShell starts by adding it to the PowerShell profile.
> Below descriptions are based on Windows OS. For other operation systems (MacOS or Linux) some steps might be different.
1. Start a new PowerShell session.
2. Type `notepad $PROFILE`.
3. Add `Import-Module PSCommercetools.Provider` to the file.
4. Save the file.
5. Close the PowerShell session.
6. Start a new PowerShell session.
> The provider will be loaded now and is ready to receive commands.
## Using the provider in Visual Studio Code
# Manage Commercetools drives
## Create a new Commercetools drive
## Automatically