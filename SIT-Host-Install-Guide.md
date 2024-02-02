
# StayInTarkov Coop Mod Install Guide for Host

  

[IF YOU ONLY RUNNING THE CLIENT AND NOT THE SERVER FOLLOW THIS GUIDS](https://github.com/Orthrus88/SIT-How-2s/wiki/SIT-Client-Install)

This is for all the clients only and these steps should be completed in order. When in doubt start over and try again or reach out [HERE](https://discord.com/channels/1175114933713776690/1175127842737094656) for support

**NOTE:** After the copying of the Escape From Tarkov files you should **NOT** touch the live version of EFT again.

  

## Prerequisites:

Escape from Tarkov is up to date and **RUN THE GAME AT LEAST ONCE**
### Downloads
[SPT AKI Server 3.7.6](https://pixeldrain.com/u/jCCfDEsi)

[SIT Server Mod](https://github.com/stayintarkov/SIT.Aki-Server-Mod/releases)

[SIT Manager](https://github.com/stayintarkov/SIT.Manager/releases/latest/download/SIT.Manager.zip)

## Install Steps

1. Create a new folder to house your client 'Game' and 'Launcher' folders. i.e. a folder called 'SIT'

2. Inside this folder create 3 more folders called 'Game', 'Launcher', and 'Server'. Your folder structure should resemble below

SIT/

├── server/      # SPT-Aki Server / SIT Server Mod

├── game/        # EFT Client

└── launcher/    # SIT Manager

4. Copy all the files from your **'live'** Escape From Tarkov folder to your 'Game' Folder. It should resemble the image below

![](https://i.imgur.com/QGBbogr.png)

5. Download the latest downgrader from [HERE](https://discord.com/channels/1175114933713776690/1191743370326982686)

6. After the downgrader is downloaded extract the contents so that 'patcher.exe' and 'AKI_Patches' are in the 'Game' directory. Your 'Game' directory should now resemble this.

![](https://i.imgur.com/AuHNgYA.png)

7. Run 'patcher.exe' and **WAIT** for it to complete before moving on to the next steps. It will prompt you when finished. You can close the box and then delete 'patcher.exe'.
**NOTE:** It will delete the 'Aki_Patches' folder while it is downgrading Tarkov. This is normal and expected behavior.
![](https://i.imgur.com/oVZf6hq.png)

8. Extract the SPT AKI Server 3.7.6 and copy the files to the 'Server' directory. It should resemble the image below.
![](https://i.imgur.com/EWYhXvU.png)
9. Extract the SIT Server Mod and copy the contents to ```server\user\mods\``` directory. It should resemble the image below.
![](https://i.imgur.com/L0Nx5az.png)
10. Navigate to the ```SIT\server``` directory and run the 'Aki.Server.exe' so that it will generate the configuration files. Wait until you see 'Happy playing!!' then close the window.
![](https://i.imgur.com/0JKJgTn.png)
11. Next extract the 'SIT.Manager.zip' and copy the contents to the 'Launcher' folder. It should resemble the image below.
![](https://i.imgur.com/lLoH6ib.png)
12. Configure IP Settings
### - If you are using Radmin follow this section
	
	- Navigate to ```Server\user\mods\SITCoop\config```. Right click the 'coopConfig.json' file and select 'edit in notepad'.
	- Edit the 'externalIP' to match that of your Radmin IP. (This is the IP under your computer name)
		![](https://i.imgur.com/MHrNEmu.png)
	- Navigate to ```Server\Aki_Data\Server\configs```. Right click the 'http.json' file and select 'edit in notepad'.
	- Edit the 'ip' to match that of your Radmin IP as well.
		![](https://i.imgur.com/E5kvr7A.png)
	- Continue to Step 13

### - If you are using port forwarding follow this section. **Note:** If you are unfamiliar on what port forwarding is I recommend to use the Radmin option. If you are still set to do it this way and are unfamiliar check out this [guide](https://portforward.com/how-to-port-forward/#how-to-set-up-a-port-forward). As there are a lot of different configurations for how your individual network is setup this section will be extreemly vague. 
	- Please do the research necessary for your particular system. This will just be a basic guide for the steps. How to accomplish time will be on you.

	- Port forward your router. Set ports 6969 and 6970 to point to the IP of the PC where the server will be running.
	- Allow ports 6969 and 6970 through the firewall of the PC that will be hosting the server
	- Navigate to ```Server\user\mods\SITCoop\config```. Right click the 'coopConfig.json' file and select 'edit in notepad'.
	- Edit the 'externalIP' to match that of the computers IP that is hosting the server.
	![](https://i.imgur.com/MHrNEmu.png)
	- Navigate to ```Server\Aki_Data\Server\configs```. Right click the 'http.json' file and select 'edit in notepad'.
	- Edit the 'ip' to match that of the computers IP that is hosting the server as well.
	![](https://i.imgur.com/E5kvr7A.png)

13. Navigate to the ```SIT\server``` directory, run the 'Aki.Server.exe', and minimize the window. This will need to be running anytime you wish to play SIT.
14. Now start the launcher by running the 'SIT.Manager.exe' file that's located in your 'Launcher' directory.
![](https://i.imgur.com/sbJu3Iv.png)

15. In the SIT.Manager you need to set the EFT Path. This will be where your **COPIED** EFT files are that you patched in step 4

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
