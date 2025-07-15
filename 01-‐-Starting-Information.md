![](https://i.imgur.com/wDMLd1Y.png)
## Required PC Specifications
Boston Exclusion Zone was built and is played on my streaming rig. I cannot give you an exact answer to any questions that are “Can my system run this?” Truthfully, I have no idea if you can. However, in general, it seems to play this mod list at 1440p/60FPS in most areas (excluding the City of Boston), you need similar or better specs than mine.
* CPU: AMD Ryzen 7 7700X 4.5 GHZ 8-Core Processor
* Liquid CPU Cooler: Corsair iCUE LINK H150i LCD 63.1 CFM Liquid CPU Cooler
* Motherboard: ASRock B650M PG RIPTIDE WIFI Micro ATX AM5 Motherboard
* Memory (RAM): Corsair Vengeance RGB 64 GB (2 x 32 GB) DDR5-6000 CL40 Memory
* Storage (Boot): Corsair MP600 PRO LPX 500 GB M.2-2280 PCIe 4.0 X4 NVME Solid State Drive
* Storage (Game Drive): Corsair MP700 1 TB M.2-2280 PCIe 5.0 X4 NVME Solid State Drive
* Storage: Samsung 870 QVO 2 TB 2.5" Solid State Drive
* Storage: Samsung 870 EVO 4 TB 2.5" Solid State Drive
* Storage: Seagate BarraCuda 3 TB 3.5" 7200 RPM Internal Hard Drive
* Storage: Seagate Barracuda Compute 8 TB 3.5" 5400 RPM Internal Hard Drive
* Video Card: Asus ROG STRIX GAMING OC GeForce RTX 4080 SUPER 16 GB Video Card
* Case: Corsair 2500X MicroATX Mini Tower Case
* Power Supply Unit: Corsair RM850e (2023) 850W 80+ Gold Certified Fully Modular ATX Power Supply
* Operating System: Microsoft Windows 11 Home
* Main Monitor: ViewSonic VX2758-2KP-MHD 27.0" 2560 x 1440 144 Hz Monitor

## Storage Requirements
Boston Exclusion Zone is a pretty massive mod list that is constantly being expanded. Expect to download and install somewhere between 150 to 350+ GB of mods. You 1000% need an SSD to play this mod list on, playing on a HDD is possible, but can and will lead to very long load times and hang-ups. I also suggest you don't play this list on an external drive. I know this is probably a low chance you do this, but if you try, I’m just going to say the likelihood of this working is slim to none.

## Deleting Fallout 4
My mod list requires you to have a freshly installed Fallout 4 game via Steam. If you have an existing game that you modded with Vortex or whatever, I would highly recommend you delete or rename the Fallout 4 folder in your Steam Common folder and reinstall the game entirely, as well as delete or rename your Fallout 4 folder in your Documents folder.
(Game File path will be something like this: D:\(something something)\steamapps\common\Fallout 4)
(Documents File path will be something like this: C:\Users\Owner\OneDrive\Documents\My Games\Fallout4)

## Disabling the HD Texture Pack
Bethesda, in their all mighty glory, released a HD SUPER TEXTURE PACK for Fallout 4 PC many years ago. All this pack does is moderately “improve” the textures and over doubles the size of the game directory. So we are going to disable it. Go to Steam> library > Fallout 4 > scroll until you see Manage DLC, click that, then uncheck the texture pack DLC. This should save you like 30+GB of downloading for something you will overwrite anyway. 
Note: If you don’t see the HD pack in your DLC list, then you can disregard this.

## Fresh Fallout 4 Install
Now that you have uninstalled the game, cleaned your Fallout 4 in My Documents, and disabled the bloatware that is the HD texture pack, you can finally install the game.

## Start Fallout 4
Once you have installed Fallout 4, launch the game through Steam to the main menu and then close the game. This will build the required ini files and such that you will need for future steps.

## Changing Steam Update Behaviors
Fallout 4 has to be on a specific downgraded version of the game to work; otherwise, this mod list simply will not work. So, to prevent it from updating after we downgrade in the next step, you need to disable auto updates for the game. To do this, you need to go to your Steam library, right-click Fallout 4, select properties, Updates, and set Automatic Updates to ‘Only Update This Game When I Launch It’. This will make it so that Fallout 4 will only update EVER if you launch it through Steam, and since we will now and forever be launching via F4SE, this will never be a problem.

## Downgrading Fallout 4
As of April 25th, 2024, the oh great and powerful Todd has updated the game to version 1.10.984. This update broke everything for what amounted to basically nothing but some bloat content and resolution support for wide monitor (which already existed, you just needed to enable it in the ini). Due to this fact, you will need to downgrade Fallout 4 back to the previous version 1.10.163. To do this, you will need to download this file from Nexus [Simple Fallout 4 Downgrader](https://www.nexusmods.com/fallout4/mods/81933?tab=files) (Downgrader - For v1.10.194). Take the contents of that zip file (the 6 files) and put them in your base Fallout 4 folder (the folder that has the game's exe in it), then run the fo4downgrader application. A warning may pop up saying it's dangerous, I assure you it's not (I have used it multiple times), just click “More Info” and then “Run Anyway”. A command prompt window will appear, and it should quickly downgrade your game for you. After it's done, you can close the command prompt window and delete those 6 files you put in that folder, as you no longer need them.

## Fallout 4 Script Extender
After installing and starting Fallout 4, you will need to download and install Fallout 4 Script Extender (F4SE). Specifically, you want the “Fallout 4 Runtime 1.10.163 - Build 0.6.23” file. Due to changes made on April 25th, 2024 (The Fallout 4 Next-Gen Update), the newest version of F4SE will not work with my mod list. You will need to use the version compatible with Fallout 1.10.163. Here is a direct [download link](https://f4se.silverlock.org/archive/f4se_0_06_23.7z) from the F4SE website’s archive section to the required F4SE version. Please use this and not any other found either on Nexus or on the F4SE site, as it is likely not compatible with the version of Fallout this mod pack runs on. Once the file is downloaded, go to your Fallout 4 Base Folder (Located in the Steam Common folder), open the zipped file, and drag all the contents into the Fallout 4 folder, and run the game via the “f4se_loader.exe”.

## ENB Series and REACTOR ENB
You now need to install the ENB Series for Fallout 4. You will need to install a specific version ([v496](http://enbdev.com/enbseries_fallout4_v0496.zip)). After downloading the file, open the zip file, go into the WrapperVersion older, and take the d3d11.dll and the d3dcompiler_46e.dll files and put both in your base Fallout 4 folder (the folder that has the Fallout4.exe in it). 
Next, you will need to download [REACTOR ENB](https://www.nexusmods.com/fallout4/mods/57321). Just download the main file for now, open the zip file, go into “1 - MAIN FILE>[Fallout 4] Folder” and take the 3 files inside and put them in your base Fallout 4 folder (where you previously put the 2 DLL files). Please make sure to disregard the 2 - OPTIONAL folder as the effect inside is not compatible with the BEZ Mod list