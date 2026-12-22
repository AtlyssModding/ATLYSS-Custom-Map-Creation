- [**Unity**](#unity)
- [**ThunderKit**](#thunderkit)
- [**AssetRipper**](#assetripper)
- [**Importing assets into Unity**](#importing-assets-into-unity)
  - [Testing if scripts work](#testing-if-scripts-work)
- [**Asset Bundle Browser**](#asset-bundle-browser)
# Unity
Before starting, you need to acquire **Unity Hub** and **Unity Game Engine**. Preferably Unity [**2022.3.62f2**](https://unity.com/releases/editor/whats-new/2022.3.62f2) as of ATLYSS **12026.a3**.

Inside Unity Hub click on "New Project"; ensure the version is `2022.3.62f2` and the core is `3D (Built-In Render Pipeline)`. Change the project from cloud to local by clicking on the cloud icon and make sure to set the location of the Unity Project. (Advised to put it in a drive with sufficient storage)\
![New Project](../raw/main/Wiki%20Dump/Importing/01.webp)\
Once installed and created, open Unity.
#
# ThunderKit
Using [**ThunderKit**](https://github.com/PassivePicasso/ThunderKit), we will acquire the ATLYSS scripts to create maps, without it we're unable to make custom maps. There is two methods for getting ThunderKit; but start by installing [**Git**](https://git-scm.com/install/), then inside Unity Editor navigate to `Window > Package Manager`. Left of where it says `Packages: In Project`, press the plus icon and `Add package from git URL...`, then paste this URL and click "Add": https://github.com/PassivePicasso/ThunderKit.git \
![Package Manager](../raw/main/Wiki%20Dump/Importing/02.webp)

Alternately if that doesn't work... Navigate to `\ExportedProject\Packages\manifest.json` and directly add the Thunderkit URL as a dependency: `"com.passivepicasso.thunderkit": "https://github.com/PassivePicasso/ThunderKit.git",`. After saving, refocus the Unity tab and it should automatically install.\
![manifest.json](../raw/main/Wiki%20Dump/Importing/03.webp)

Once ThunderKit is installed, it will open up the settings window. Navigate to the `Import Configurations` then turn off `Import Addressable Catalog`, and change `Import Project Settings -> Everything.`\
![Import Configurations](../raw/main/Wiki%20Dump/Importing/04.webp)

Go to `ThunderKit Settings`, then enter the ATLYSS game path and executable (`ATLYSS.exe`) by using the "Browse" button, using Steam you can get here through right-clicking ATLYSS and using `Manage > Browse Local Files`. While here check both `Generate ThunderKit Assets Project` and `Fix Local Disk Packages`.

Afterwards press "Import"; ThunderKit will try to find and reference the ATLYSS scripts, also restart the project when told to. Once complete, check if the scripts have been installed by going into the Package Manager and seeing `ATLYSS 0.0.1 Custom`.
#
# AssetRipper
Using [**AssetRipper**](https://github.com/AssetRipper/AssetRipper/releases/latest), we will get the ATLYSS assets to put into the Unity Project; read [**"How to preview & export game assets"**](https://github.com/AtlyssModding/ATLYSS-Modding-Resources/wiki/How-to-preview-&-export-game-assets#assetripper) on how to use the program. Once you get it running, go into `File > Settings` and change "Script Export Format" from `Hybrid -> Dll Export Without Renaming`, then check `Save Settings to Disk` and click "Save".\
![Script Export Format](../raw/main/Wiki%20Dump/Importing/05.webp)

During the export you will want to use `Export Unity Project` instead of `Export Primary Content`. Afterwards go to the folder and inside "ExportedProject", rename `Assets -> ATLYSS`, then delete both the `Editor` and `Plugins` folders inside.
#
## Importing assets into Unity
This is simple but may take a while. Once done with AssetRipper, go back to the Unity Project and navigate to Assets in the Project tab. Inside File Explorer where you have the assets, navigate back to "ExportedProjects" and drag the ATLYSS folder to the Project tab on Unity. (This may take several minutes depending on hardware)\
![Importing folder](../raw/main/Wiki%20Dump/Importing/06.webp)\
![Importing progress](../raw/main/Wiki%20Dump/Importing/07.webp)
### Testing if scripts work
Once the ATLYSS folder is inside Unity, open the `Scenes` folder inside of it. Go to the `File > Build Settings` in Unity and drag all of the scenes into `Scenes In Build`, then close the window. (Do not "Build" or "Build and Run")\
![Scenes in Build](../raw/main/Wiki%20Dump/Importing/08.webp)\
<sup>(Note: Screenshot is from Unity 6 which has a different layout, They're "Build Profiles" and "Scene List" respectively now)</sup>
<!-- <sup>(Note: Screenshot is from Unity 6, They were called "Build Settings" and "Scenes In Build" previously)</sup> -->

Testing to make sure everything works; double click on `01_rootScene.unity` and press the play icon, if you see the main menu then success! (Ignore the black & blocky fire, that's due to the uncompiled shaders by AssetRipper, it can be fixed later)
#
## Asset Bundle Browser
Asset Bundle Browser (ABB) is required for exporting MapBundles and Scriptable files. Refer back to [ThunderKit](#thunderkit) for installation:\
\- https://github.com/Unity-Technologies/AssetBundles-Browser.git \
\- `"com.unity.assetbundlebrowser": "https://github.com/Unity-Technologies/AssetBundles-Browser.git",`

Once installed you want to keep note of two file formats:\
\- `.mapbundle`: What MapLoader uses to load the map inside ATLYSS.\
\- `.scriptable`: Unity's `ScriptableObject`s which can be used for creating Items, Skills, Creeps, Quests, etc...

Begin using ABB by pressing on a scene you've created a map for and click on `Inspector` in the right, at the bottom there'll be "Asset Labels". The two boxes are the file name and extension respectively, which should be something like `[Name].mapbundle` or `[Name].scriptable` if you're creating those.\
![Asset Labels](../raw/main/Wiki%20Dump/Importing/09.webp)\
Note: AssetBundles will produce random files as leftovers (like `.manifest`), ignore these as they're insignificant and only include `[Map].mapbundle`/`[Scriptable].scriptable` in your Thunderstore packages.