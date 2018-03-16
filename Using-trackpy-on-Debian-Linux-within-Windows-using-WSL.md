2018-03-17

WSL, or Windows Subsystem for Linux, enables us to use Linux (no GUI, various distros) inside Windows 10. To set this up is a really simple process: Enable WSL then go to the Windows App Store and click "Install". Here are the steps:

### 1. ENABLE WSL
Open PowerShell as Administrator and run:

`Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux`

Ref: https://docs.microsoft.com/en-us/windows/wsl/install-win10

### 2. Install Linux
Go to the Windows 10 App Store and search "Debian" (or other distro, but Debian is used in these notes). Click "Install" and wait a minute for it to install. (You do of course need an account to use the App Store).