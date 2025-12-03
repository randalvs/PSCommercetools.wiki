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