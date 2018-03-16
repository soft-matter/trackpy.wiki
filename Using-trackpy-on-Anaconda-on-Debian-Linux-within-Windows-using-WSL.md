**2018-03-17**

WSL, or Windows Subsystem for Linux, enables us to use Linux (no GUI, various distros) right inside Windows 10. To set this up is a really simple process: Enable WSL then go to the Windows App Store and click "Install". Here are the steps:

### 1. ENABLE WSL
Open PowerShell as Administrator and run:

`Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux`

Ref: https://docs.microsoft.com/en-us/windows/wsl/install-win10

### 2. INSTALL LINUX
Go to the Windows 10 App Store and search "Debian" (or other distro, but Debian is used in these notes). Click "Install" and wait a minute for it to install. (You do of course need an account to use the App Store).

### 3. RUN LINUX
Press the Windows key on your keyboard and type "Debian" and run it. Enter a username and password (twice). That's it. Done.

### 4. UPDATE LINUX
To update your system with the latest stuff, type:

`sudo apt-get update`

### 5. INSTALL BZIP2
This required for unzipping stuff (my install required the apt-get update (above)). 

`sudo apt-get install bzip2`

### 6. DOWNLOAD AND INSTALL ANACONDA
Downloaded Anaconda for Linux (> 500 MB) to Win10 downloads folder then..... 

bash /mnt/c/Users/robwa/Downloads/Anaconda3-5.1.0-Linux-x86_64.sh

