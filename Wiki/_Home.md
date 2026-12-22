This is a Unity setup guide for ATLYSS, we will be using it for [**MapLoader**](https://thunderstore.io/c/atlyss/p/FireNoobsta/MapLoader/). Though it is applicable for [Prop Placer](https://thunderstore.io/c/atlyss/p/FireNoobsta/Prop_Placer/), [Emote Wheel](https://thunderstore.io/c/atlyss/p/SnivyXXY/Atlyss_Emote_Wheel/), and any other projects that require using Unity Editor.

If you get lost at any point, you can refer to the [**ATLYSS Modding Resources**](https://github.com/AtlyssModding/ATLYSS-Modding-Resources) for any useful tools or additional guides. You can ask for help on GitHub or Discord if you're having issues, a guide is faulty, or missing!

It's worth noting we are not building or creating our own ATLYSS version, these are decompiled scripts of ATLYSS that we are utilising during mapping. Neither AssetRipper or AssetBundles contain C# Scripts inside of them, they're only references.
## Available Guides
- [**How to import ATLYSS into Unity**](How-to-import-ATLYSS-into-Unity)
- [**How to add Post Processing**](How-to-add-Post-Processing)
- [**What are NetIDs**](What-are-NetIDs)

External guides:
- [**Atlyss Custom Emotes**](https://github.com/WolfKann/Atlyss-Custom-Emotes/wiki) by [WolfKann](https://github.com/WolfKann).
<!-- - [**Atlyss Custom Emotes Creation**](https://github.com/AtlyssModding/ATLYSS-Custom-Emotes-Creation/wiki) -->
## What is MapLoader?
MapLoader is a **required** helper mod to load maps contained in a Unity AssetBundle, it searches through the BepInEx plugins folder and finds bundles that end with `.mapbundle`. Then it'll load them and create up to 12 portals in the Sanctum spawnpoint, adding them as entries in the bottom right (or last) in the World Portal. Portals are captioned using the bundled scene's name and the package's `icon.png` if present in the same folder.