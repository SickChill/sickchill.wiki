## Introduction

---

For many novice users installing SickChill on a Windows machine can be confusing.
Therefore we have created a Windows installer to simplify the process. This installer will download all the necessary files and automatically install them for you.
It also will take care of creating a service, so that SickChill will automatically start with Windows.
Both x32 and x64-bit installations are supported and automatically recognized.

For more detailed information checkout https://github.com/SickChill/SickChillInstaller#sickchillinstaller

## Network drive mappings

The installer uses a service (account) to run SickChill automatically on startup. This is a different account than your Windows user account which you use to login to Windows. Meaning that any network drive mappings do not exist for that (service) account and need to be created.
Or edit the service to run with another [account](https://technet.microsoft.com/en-us/library/cc755249.aspx) that has the network drive mappings setup.
You can manually change the account from the command prompt (administrative rights) with the below commands. :

```
sc config "SickChill" obj= "username" password= "password"
sc restart SickChill
```

If you are unable to get those setup correctly, you can always disable the service and start SickChill manually. SickChill will then run as the user that is logged in to Windows. Alternatively, you can also install SickChill [manually](SickChill-Windows-Installer#manual-installation-guides-for-windows)

### Enable Linked Connections

If you are having issues with networked drives, you likely need to [enable linked connections](https://learn.microsoft.com/en-us/troubleshoot/windows-client/networking/mapped-drives-not-available-from-elevated-command):

#### With Registry tool:

```
reg add "HKEY_LOCAL_MACHINE\Software\Microsoft\Windows\CurrentVersion\Policies\System" /v "EnableLinkedConnections" /t REG_DWORD /d 0x00000001 /f
```

OR

#### With PowerShell:

```
New-ItemProperty -Path 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System' -Name EnableLinkedConnections -Value 1 -PropertyType 'DWord'
```

---

## Installing SickChill on Windows

Head over to the [SickChill Package Installer](https://github.com/SickChill/SickChillInstaller/releases) and download the latest release.  
(Special thanks to VinceVal for compiling this installer.)

Browse to the folder/location where you have placed the installer file and execute/run it.  
(You might get a warning from `users account control` that the program is `Unknown`. Just ignore the warning, and click on `OK`.)

--

![1](images/winsc3.png)

You will be greeted by the welcome screen.
Click on `Next >` to proceed with the installation.

--

![2](images/winsc4.png)

The next window lets you select the destination folder where you want SickChill to be installed. the default is `C:\SickChill`  
Use `Browse...` if you would like to change that location. Or enter the destination manually in the text field.  
Click on `Next >` to proceed with the installation.

--

![3](images/winsc5.png)

The next window will ask if you would like a shortcut to be created in your start menu.  
If not than check the check-box `Don't create a Start Menu folder`  
Click on `Next >` to proceed with the installation.

--

![4](images/winsc6.png)

The next window will let you set the port on which SickChill will run. The default is `8081` and it's advised not to change this, unless you have a good reason for it.  
Click on `Next >` to proceed with the installation.

--

![6](images/winsc7.png)

The next window will ask if you would like to create a shortcut for SickChill on your desktop.  
For ease, it's recommended to create a shortcut on the desktop. But you can also decide to save the URL as a bookmark/favorite in your browser later.  
Click on `Next >` to proceed with the installation.

--

![7](images/winsc8.png)

The next window shows you an overview of the settings you have selected and the dependencies that will be installed together with SickChill.  
(Those dependencies are needed to run and update SickChill on your Windows machine.)  
Click on `Install` to proceed with the installation.

--

![8](images/winsc9.png)

The next window will start downloading the necessary files that are going to be used to install SickChill.

--

![9](images/winsc10.png)

The next window will show you the installation of the downloaded files, this can take a moment depending on your machine.

--

![10](images/winsc11.png)

When the installation is complete you will get the `Finish` screen. Simply click on `Finish` to complete the installation.  
Congratulations, you have successfully installed SickChill.! :+1:

--

![11](images/winsc12.png)

Now you can access SickChill by opening your favorite browser and go to http://localhost:8081 to open SickChill's Web-interface.

--

---

## Manual installation guides for Windows

In case you prefer to do the installation manually, then you can have a look at the below guides. Note that Cheetah isn't necessary anymore, so you don't have to install it.

`Official Windows installer:`  
https://github.com/SickChill/SickChillInstaller

## Manually install non Pypi version for Windows

Here's a procedure that should enable updating from Pypi SickChill to newer.
[Windows guide](https://github.com/SickChill/sickchill/wiki/SickChill-Windows-Installer)

First are you installing master or develop branch?

*Master Note*

You can install from zip without installing Git.
Otherwise install [Git for windows](https://git-scm.com/install/windows) with option “Git from the command line and also from 3rd-party software”


**Preparation**
1. Backup SC and ensure the zip file is in a safe location.
2. Stop SC if running by

   a) Closing all open SC browser tabs

   b) Run `Admin CMD` prompt `C:\SickChill\Installer\nssm.exe stop SickChill`

   c) Wait for SickChill to stop.
3. Uninstall old version (as packages needs to be rebuilt in the new 3.14 folder).


**Main SETUP for Python 3.14**
This installs Python 3.14.11 and SickChill from PyPi (2024.3.1)
1. Download SickChill windows installer and put in `C:\folderA\` (folderA name can be anything, used for convenience). 
2. Download the PR 52 [seed.ini](https://github.com/BKSteve/windows-sickchill/blob/Python-3.14.11/seed.ini) and save as `C:\folderA\seed.ini`
3. Run standard `CMD` prompt and `CD C:\` as this will install as your current user.
4. Run the installer `C:\folderA\SickChillInstaller.exe /SEED=C:\folderA\seed.ini` [this will use the updated PR 52 file not GitHub SC master version and load Python 3.14.11]

**Main Version Install**

5. Open `Admin CMD` and `CD C:\SickChill`
6. Stop SC Prep 2. a),b),c) above: `C:\SickChill\Installer\nssm.exe stop SickChill` 

*A) Master install without Git.*

7. C:\SickChill\Python3\tools\python.exe -m pip install --force-reinstall "https://github.com/SickChill/SickChill/archive/refs/tags/2026.12.12.zip"

OR

*B) Develop install using Git.*

7. Install Develop branch - `C:\SickChill\Python3\tools\python.exe -m pip install --force-reinstall git+https://github.com/SickChill/SickChill.git@develop`

   Note `@develop` can be changed to other branch or left off for master.

*Continued*

8. Restart - `C:\SickChill\Installer\nssm.exe start SickChill`
9. Open SC and check [Help & Info](http://localhost:8081/config/)
10. If showing a "Revision: develop@ ######" then restore your backup.

**Future updates**

Just do steps 5 to 9 as 1 to 4 are for python 3.14 installation.


