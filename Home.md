# Info
Lost UI's main purpose is to allow you to copy window position, character settings, overview settings, drone groups, keybinds, etc. from any character to any amount of other characters.

# Tutorial
1. [Setup](https://github.com/CurryFurious/eve-profile/wiki#setup) 
    * [Download](https://github.com/CurryFurious/eve-profile/wiki#download)
    * [Initial Layout](https://github.com/CurryFurious/eve-profile/wiki#initial-page-layout)
1. [Change Folder](https://github.com/CurryFurious/eve-profile/wiki#change-folder)
1. [Import](https://github.com/CurryFurious/eve-profile/wiki#import)
1. [Copy Settings](https://github.com/CurryFurious/eve-profile/wiki#copying-settings)
    * [Character Settings](https://github.com/CurryFurious/eve-profile/wiki#character-settings)
    * [Account Settings](https://github.com/CurryFurious/eve-profile/wiki#account-settings)
    * [Account & Character Settings](https://github.com/CurryFurious/eve-profile/wiki#account--character-settings)
1. [Linking](https://github.com/CurryFurious/eve-profile/wiki#linking)
    * [Preface](https://github.com/CurryFurious/eve-profile/wiki#preface)
    * [Linking Process](https://github.com/CurryFurious/eve-profile/wiki#linking-process)
1. [Backups](https://github.com/CurryFurious/eve-profile/wiki#backups)
1. [Credits](https://github.com/CurryFurious/eve-profile/wiki#credits)

# Setup
## Download
Download latest release here: [Latest Release](https://github.com/CurryFurious/eve-profile/releases/latest)

Extract file to any location. To run the program, execute `EveProfile.exe`. You may be prompted by windows firewall, you will need to select `More Info`, then `Run Anyways`.

![](https://i.imgur.com/Lan16Nv.png)

Mac instructions soon(tm)

## Initial page layout

![](https://i.imgur.com/VxXqCzx.png)

Selected directory is shown in the top right corner. By default, it is selected to be the tranquility folder of the top drive, and the first settings folder in alphabetical order (usually settings_Default)

# Change Folder
You can change this directory at any time by selecting the `Change Folder` Button

![](https://i.imgur.com/GymV1Uy.png)

By clicking this button, you will show the following pop up:

![](https://i.imgur.com/Xs2hC3j.png)

The first option allows you to select the drive. If you have/had eve installations on multiple drives, you will be able to select it here. By default, it selects the top drive tranquility folder.

You can click the drop down to view all options to select

![](https://i.imgur.com/RSCLEYt.png)

After selecting a drive, you can select a specific profile within the drive folder you selected:

![](https://i.imgur.com/A5hNiTD.png)

Once you select the profile, you can click `Select` to switch to that profile.

![](https://i.imgur.com/wZCcy4G.png)

# Import
You are able to import characters and accounts from other profiles on the same drive. To start this process, select the import button at the top:

![](https://i.imgur.com/rLKRZLq.png)

If you have no other unique characters or accounts that are not already located in this profile, you will get the following pop-up:

![](https://i.imgur.com/1NuQzmt.png)

If there are characters or accounts that are not located in this profile, you will get the following pop-up:

![](https://i.imgur.com/N5u8tWC.png)

You will get a list of expansion tabs for the other profiles in the same drive directory. Each of these tabs will have the respective characters/accounts on that profile that does not already exist on the current profile.

![](https://i.imgur.com/ov2Cy16.png)
![](https://i.imgur.com/RLMOYRy.png)

From this, you will be able to
1. Import a certain amount of accounts and characters by selecting them, and then pressing `Import Selected`
2. Import all characters and accounts by pressing `Import All`

![](https://i.imgur.com/JsHhbcv.png)

After pressing the import, your characters / accounts should be imported and ready to go!

![](https://i.imgur.com/D7GqSgr.png)
![](https://i.imgur.com/Qs3ywvp.png)


# Copying Settings
## Character Settings
Starting from the main page:

![](https://i.imgur.com/lbGgFwH.png)

This is the Character copy page. In the top left, below Primary Character, there is a drop down. This will allow you to select the "Source" character.

![](https://i.imgur.com/pF66YKW.png)

In this drop down, you will have a list of all the characters displayed. By default, if you have no character selected, no actions can occur.

![](https://i.imgur.com/R7Dr8mp.png)

Select the character you have the desired settings on, and want to copy over to the other characters.

![](https://i.imgur.com/DN3u8vh.png)

Once you have selected a character, all the characters you can copy these settings to will become enabled. You can click `Select All` to toggle the selection of all characters. After you have selected the characters you want to transfer settings to, simply push `Update Characters`

![](https://i.imgur.com/hsM6X2S.png)
![](https://i.imgur.com/P10Nlhf.png)

After pressing Update, the character settings will be copied. In this example, I am taking `Asher Elias`'s character settings, and transferring them to `Chevis Preston`. After every update, the application will make a backup of the pre-existing files, which is covered in the [Backups](https://github.com/CurryFurious/eve-profile/wiki#backups) section.

## Account Settings
From the main page, press the Account navigation tab at the top left:

![](https://i.imgur.com/LKfwBTl.png)
![](https://i.imgur.com/oQOIuya.png)

The idea here is the same as the character page. You might be wondering why some of these accounts have no names with them.

Since I can only read publicly available data, and trying to read the data within the .dat files would be a breach of EVE EULA, I have made a semi-automated process to link characters to accounts, which can be read in the [Linking](https://github.com/CurryFurious/eve-profile/wiki/Linking) section. This will only have to be completed once for all accounts.

## Account & Character Settings
If you have linked accounts to characters, you are able to copy both account & character settings at the same time on the `Character` Main page. For this example, here is a sample layout of linked accounts:

![](https://i.imgur.com/0SLOuvk.png)

On the main page, if you select a character that is not linked, the page will not change: 

![](https://i.imgur.com/NXbVq6J.png)

However, after you choose your primary character, and select characters that have linked accounts, a new button will, appear.

![](https://i.imgur.com/2RBXsQP.png)

This option will allow you to copy the associated account settings of the primary character to the selected characters, if they are on different accounts. The process after this is same as above, and the backup will still complete, storing the old values for both character & account settings.

# Linking
## Preface
Due to how the .dat files are protected under CCP's EULA, There is no way for me to get any information from the `core_user` files in order to see what characters are linked to it. Therefore, I have concocted a way to detect accounts by using the last modified date on the file. Since every time a client is launched and loaded, the account file does get updated, I am able to find the latest modified file. With a little user input, the application will be able to show which characters are on what accounts, and will allow for easier copying of account settings file.

## Linking Process
To start the linking process, make sure all eve clients are closed. It is imperative that no clients are running, or there is a chance it could link the the wrong account. After this, select the `Link` button at the top.

![](https://i.imgur.com/k6gmy6K.png)

Now this next sequence will be a little more involved than the previous steps. In the drop downs, select up to 3 characters that are on the same account.

![](https://i.imgur.com/NJQC0B8.png)

Once you have selected the characters, open the account that has the selected characters on it. Make sure it has the same profile as the one that you have currently selected in the top right corner

![](https://i.imgur.com/Hy5m0ZY.png)

Once the client loads to the main screen, it should be ready to go, but press `ESC`, change a setting or two, wait a few seconds, and then revert the changes. This should make your account .dat file modified so that my program can detect it. You can now close the client. Once that's done, press the button that says `Link`. This will now link those characters to the last modified account. These values will persist on any folder/profile you select, so this will only have to be done once per account.

![](https://i.imgur.com/Io6GOTZ.png)

# Backups
After every Update operation, a backup is created with the original file(s) before they are modified. To begin the restore process, select `Restore` at the top.

![](https://i.imgur.com/MFK9Kc0.png)

You will be prompted with this pop-up:

![](https://i.imgur.com/5ZO3NJM.png)

In the drop down, you will be able to see the date of the copy operations:

![](https://i.imgur.com/vAo0Uh9.png)

By selecting a backup, you will be able to see which characters will be affected. If you are following along with this wiki, you can see this shows the three accounts we copied settings to in the Copy Settings page.

![](https://i.imgur.com/vg5Odbl.png)

After pressing the restore button, the original files will be restored. Each backup is linked to either a character copy operation, or an account copy operation. You can view all the backups at `%localappdata%/CCP/EVE/{drive_folder}/{profile_folder}/evep/`

# FAQ
### Q: Why does this have a large file size?
### A: I made this app with the hope that it will be cross platform, so I used the Electron framework, as well as Angular 7 for the UI components. The downside to making an app in the Electron environment is that it has to bundle essentially a micro-chrome executable, which takes up a large amount of the file size.

### Q: What makes this better than other alternatives?
### A: This allows you to modify profiles from any drive folder, and from any profile within those drive folders, without having to do any renaming of the folders. Additionally, It has ESI integration with character profiles and names instead of spewing character IDs. It has general QoL improvements over other profile editors and allows for more advanced operations.

# Credits
[Cpt Ashen](https://zkillboard.com/character/1082715597/), my CEO: For pretending to care when I explain the app.

[Charles Jouslain](https://zkillboard.com/character/96024113/): For telling me what the buttons do.

[Tiger Venn Ronuken](https://zkillboard.com/character/97103811/): For giving me 4 pages of feedback.

[LOST.](https://zkillboard.com/corporation/98469412/) is kinda recruiting.