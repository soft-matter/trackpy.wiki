**By Resonanz: 2018-03-17**

## These instructions are unfortunately not reliable..... more coming 

# MAKE A WORKING TRACKPY INSTALLATION

WSL, or Windows Subsystem for Linux, enables us to use Linux (no GUI, various distros) right inside Windows 10 (requires a newish build of Win10 -- I used Build 17115). To set this up is a really simple process: Enable WSL then go to the Windows App Store and click "Install". Here are the steps:

### 1. ENABLE WSL
Open PowerShell as Administrator and run:

`Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux`

Ref: https://docs.microsoft.com/en-us/windows/wsl/install-win10

### 2. INSTALL LINUX
Go to the Windows 10 App Store and search "Debian" (or other distro, but Debian is used in these notes). Click "Install" and wait a minute for it to install. (You do of course need an account to use the App Store).

_**NOTE:** Why use Debian? Because it is rock-solid and small (76 MB from the App Store)._

### 3. RUN LINUX
Press the Windows key on your keyboard and type "Debian" and run it. You should now be running the bash shell and can type commands. At the command prompt, enter a username and password (twice). That's it. Done. From now on, it literally takes a couple of seconds to run Linux and get the bash command line inside Windows 10!!!

_**NOTE:** You can start multiple separate Linux instances by just running it multiple times._

### 4. UPDATE LINUX
To update your system with the latest stuff, type:

`sudo apt-get update`

### 5. INSTALL BZIP2
This required for unzipping stuff (my install required the apt-get update (above)). 

`sudo apt-get install bzip2`

### 6. DOWNLOAD AND INSTALL ANACONDA
I downloaded Anaconda for Linux (> 500 MB; perhaps Miniconda at 50 MB would be sufficient?) to Win10 downloads folder then ran the install script directly from the Debian bash command line. You will need to change the following a little bit to enter the right path to the downloaded file. (As you can see, the Windows file system is directly available through the Linux /mnt/ folder, so the path in Windows syntax would be `C:\Users\YOUR_HOME_FOLDER_NAME\Downloads\`.)

`bash /mnt/c/Users/YOUR_HOME_FOLDER_NAME/Downloads/Anaconda3-5.1.0-Linux-x86_64.sh`

I used the default install locations. During the Anaconda install, you will be asked about installing Visual Studio Code (VSC). This take ages and adds piles of stuff. I don't think VSC is necessary if you are using `jupyter notebook` (see below) and wish I had not installed it :-(

### 7. RESTART DEBIAN TO SET ALL PATHS AND WHATEVER ELSE

Type:

`exit`

in the bash shell to close and exit your Linux system. Then restart Debian and log in.

### 9. INSTALL PIMS

To install pims type:

`pip install pims`

### 10. INSTALL THE LATEST TRACKPY (TRACKPY 0.3.3 CAN USE PYTHON 3.6)

Before installing trackpy, I updated conda as suggested by the conda installer (which is easy to miss):

`conda update -n base conda`

Then to get the latest trackpy, type:

`conda install -c conda-forge trackpy`

The following does NOT get the latest version:

`conda install -c soft-matter trackpy`

### 8. SET UP A SEPARATE PYTHON DEVELOPMENT ENVIRONMENT FOR TRACKPY

To create a separate python development environment for trackpy, type:

`conda create --name py36 python=3.6`

This creates an environment named "py36" that runs python 3.6. To activate the new environment, type: 

`source activate py36`

You can see all of the available conda environments by typing:

`conda env list`

To start working on your trackpy code, type:

`jupyter notebook`

or grab the trackpy demo code from GitHub using the next section.

# DOWNLOAD THE TRACKPY EXAMPLE CODE FROM GITHUB

### 1. INSTALL THE GIT STUFF

First switch back to the "root" environment by typing:

`source activate root`

then:

`sudo apt-get install git git-core`

Ref: https://www.cyberciti.biz/faq/debian-ubunut-linux-download-a-git-repository/

### 2. INSTALL THE TRACKPY EXAMPLE CODE

Switch back to the python3.6 environment "py36" by typing:

`source activate py36`

You will now be inside your own `home` folder:

`cd ~`

The following will download all the trackpy example code from Github into its own folder named "trackpy-examples". Navigate to the location where you want this folder (or do nothing to install in your `home` folder) and type the following.

`git clone https://github.com/soft-matter/trackpy-examples.git`

To start working on your trackpy code, type:

`jupyter notebook`

The full array of example code should now be viewable inside Jupyter Notebook at:

`/trackpy-examples/notebooks`. 