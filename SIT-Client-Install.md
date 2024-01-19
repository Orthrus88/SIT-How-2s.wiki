# StayInTarkov Coop Mod Install Guide for Client

[IF YOU ARE RUNNING THE SERVER FOR YOUR FRIENDS FOLLOW THIS GUIDE](https://discord.com/channels/1175114933713776690/1178076298803949588/1178076379171008632)
This is for all the clients only and these steps should be completed in order. When in doubt start over and try again or reach out [HERE](https://discord.com/channels/1175114933713776690/1175127842737094656) for support
**NOTE:** After the copying of the Escape From Tarkov files you should **NOT** touch the live version of EFT again.

## Prerequisites:

Escape from Tarkov is up to date and **RUN THE GAME AT LEAST ONCE**

## Install Steps

1. Download the latest [SIT Manager](https://github.com/stayintarkov/SIT.Manager/releases/latest/download/SIT.Manager.zip)
2. Create a new folder to house your client 'Game' and 'Launcher' folders. i.e. a folder called SIT
3. Inside this folder create 2 more folders called 'Game' and 'Launcher'. Your folder structure should resemble below


SIT/

├── Game/

└── Launcher/

4. Copy all the files from your **'live'** Escape From Tarkov folder to your 'Game' Folder. It should resemble the image below
![](https://i.imgur.com/QGBbogr.png)
5. Download the latest downgrader from [HERE](https://discord.com/channels/1175114933713776690/1191743370326982686)
6. After the downgrader is downloaded extract the contents so that 'patcher.exe' and 'AKI_Patches' are in the 'Game' directory. Your 'Game' directory should now resemble this.
![](https://i.imgur.com/AuHNgYA.png)
7. Run 'patcher.exe' and **WAIT** for it to complete before moving on to the next steps. It will prompt you when finished. You can close the box and then delete 'patcher.exe'.
**NOTE:** It will delete the 'Aki_Patches' folder while it is downgrading Tarkov. This is normal and expected behavior. 
![](https://i.imgur.com/oVZf6hq.png)
8. Next extract the 'SIT.Manager.zip' and copy the contents to the 'Launcher' folder. It should resemble the image below.
![](https://i.imgur.com/lLoH6ib.png)
9. Now start the launcher by running the 'SIT.Manager.exe' file that's located in your 'Launcher' directory. 
![](https://i.imgur.com/sbJu3Iv.png)
10. In the SIT.Manager you need to set the EFT Path. This will be where your **COPIED** EFT files are that you patched in step 7 
- Select 'Settings' 
- click 'Change' for 'EFT Path' setting.
- Select your 'SIT/Game' folder
It should resemble the image below.
![](https://i.imgur.com/q0Krb7U.png)
11. Select the 'Tools' menu and click 'Install SIT'. The launcher will grab the latest release of SIT.
![](https://i.imgur.com/Vbb0FKD.png)
12. Make sure to select the version of SIT that is appropriate for your version of EFT. If you don't know this then you need to go to your game folder and do the following
- Right click 'EscapeFromTarkov.exe'
- Click 'Properties'
- Click the 'Details' pane
- Look at the 'Product version' it is 0.13.9.1-27622 at the time of writing this document.
![](https://i.imgur.com/ySW5GjY.png)
- Selecting your SIT version for your EFT version 
![](https://i.imgur.com/XvOqqXg.png)
- Since I have 0.13.9.1.27622 I can use any of the corresponding 'StayInTarkov.Client' versions that utilize that EFT version. Unless otherwise stated though it is best to choose the latest release for your EFT version.
13. Make your selection and click 'Install' after it is complete you need to get the IP of the server from whoever is hosting and place it in the 'Play' tab. For this example I am using my local host IP for security reasons, but yours should **RESEMBLE** this.
![](https://i.imgur.com/l14Sawx.png)
14. Now enter a username and password (Nothing sensitive as these are stored in plain text). Select 'Remember Me' and Click 'Connect'