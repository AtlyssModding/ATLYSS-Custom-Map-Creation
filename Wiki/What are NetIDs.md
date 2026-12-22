- [**Network Identifiers**](#network-identifiers)
- [**Using Network Objects**](#using-network-objects)
- [**Network Identifier don'ts**](#network-identifiers-donts)
- [**Fixing NetIDs**](#fixing-netids)
  - [Notes](#notes)
## Network Identifiers
A **Network Identifier** in Mirror Networking is the `netId` provided by Mirror to all networked objects so the server and clients know which object is which. A network object is what the server uses to control, synchronise, and spawn over the Network. Without the Network Identifier, networked objects would not function as intended.

Networked objects can be the following:
- `_Environment`
- `Portal` (one that transitions you to another scene)
- `MapInstance`
- `NetNPC`
- Etc...

Mirror assigns these objects with a `netId`, which is important for whether or not the object is networked. With MapLoader these objects can range from either a `Portal` or a `MapInstance`, as these components are required to have a Network Identifier to function. Without the NetIDs these portals would not function correctly in multiplayer as a client and will send Unity Error logs in the console. (During singleplayer these are not used in the game, as you're simply the local player)

For more information, visit Mirror Networking's docs: [**Network Identity**](https://mirror-networking.gitbook.io/docs/manual/components/network-identity).
#
## Using Network Objects
As an example, we can use the `Portal` component. In Unity these are listed as `_entity_portal`.\
![_PORTALS](../raw/main/Wiki%20Dump/NetID/01.webp)\
We will be using the portal for Sanctum Arena: `_entity_portal (Assets/Scenes/map_pvp_sanctumArena.unity -> spawnPoint)`

![Inspector](../raw/main/Wiki%20Dump/NetID/02.webp)\
In the inspector to the right of Unity, we can see that this `GameObject` is using a `Network Identity` component, a `Portal` component, as well as the `Sphere Collider`. Informing us that the current `GameObject` requires a NetID to function.
#
Here's a technical look of the code used for the Portal component. Note that [**ILSpy**](https://github.com/icsharpcode/ILSpy/releases/latest) is a simple decompiler, and the code presented isn't 100% accurate and may include errors.
```C#
using System.Runtime.InteropServices;
using Mirror;
using UnityEngine;
using UnityEngine.SceneManagement;

public class Portal : NetworkBehaviour
{
    [Header("Portal Parameters")]
    public ScenePortalData _scenePortal;

    [Space]
    [SyncVar]
    public bool _netDisablePortal;

    public bool _isPortalOpen = true;

    public bool _disableIfSoloMode;

    [Header("Visual")]
    public GameObject _portalVisualContainer;

    public ParticleSystem _portalEffect;

    private AudioSource[] _aSrcCache;
```
Since this component is using `Mirror` and `public class Portal : NetworkBehaviour`, we can confirm it requires a NetID!
#
Simply using this object; it must *not* be inside of the `_Environment` GameObject parent as that object is also networked. You also shouldn't mess with anything inside of the component: `assetID`, `Visual`, etc... leave them alone.

When the object is inside of the scene, you're allowed to do anything you want with it as long as the `Network Identity` component is left intact. Once complete with said object, test the map in multiplayer to see if the client user can enter the portal or not. (Requires the MapBundle on both host and clients)
#
## Network Identifier don'ts
Don't modify the `Network Identity` component in the Inspector, and don't duplicate objects that share the same `Network Identity` data. Mirror already assigns each networked object a unique NetID at runtime, and if two objects with the same identity were to appear in the same scene / during a transition, Mirror's safety checks will disable them.

That is why entering a map that shares the same NetID setup as another map can break the transition. When both versions of the object appear at once, Mirror detects the duplicate NetIDs and prevents them from working. So if "Map #1" is using a copy of Sanctum Arena's `MapInstance`, then "Map #2" can't use a copy of neither "Map #1" or Sanctum Arena's `MapInstance`.

Preventing this problem requires you to place a **vanilla network object of another object that isn't a copy of the same object** into your scene. These objects already come with valid `Network Identity` data, including a proper NetID, which MapLoader cannot generate on its own. Repeat this process for every `Portal`, `MapInstance`, or `_Environment` you plan to use. Doing so ensures each one has a unique identity and prevents duplicated NetIDs from appearing in the same scene / during transitions.

It is pretty easy albeit annoying to understand. That's why we rely on asking each other (map developers) for help where possible if any of this is too confusing.
#
# Fixing NetIDs
Written by [**FireNoobsta**](https://github.com/FireNoobsta)\
This fix assumes that you have already followed this [guide](How-to-import-ATLYSS-into-Unity) to create a Unity Project for mapping. Our method of decompiling the game's assemblies results in a version of Mirror Networking without any Unity Editor utilities, so networked objects are not automatically given valid scene IDs when you make a custom map. FireNoobsta copied and slightly modified the code Mirror would use to assign scene IDs to work with this specific Unity Project setup. Download the [**script**](../blob/main/NetID%20Fix/NetworkScenePostProcess.cs) and [**Assembly Definition**](../blob/main/NetID%20Fix/NetworkScenePostProcess.asmdef) from the repository overview.
#
Open your Unity Project. In the project window, look in your Packages folder for ATLYSS and find the Mirror assembly within it.\
![Find Mirror](../raw/main/Wiki%20Dump/NetID/03.webp)

Select it and look in the inspector. Check the "Auto Reference" box and apply.\
![Auto Reference](../raw/main/Wiki%20Dump/NetID/04.webp)
#
In your Assets folder, create a new folder called "Editor".\
![Editor](../raw/main/Wiki%20Dump/NetID/05.webp)

Within the Editor folder, import `NetworkScenePostProcess.cs` and `NetworkScenePostProcess.asmdef`.\
![Import Scripts](../raw/main/Wiki%20Dump/NetID/06.webp)

Unity should automatically compile it, and also check the console for any errors. To verify if the script is working, you can duplicate any networked object in your map, save the scene, then close and reopen the scene. Upon reopening you should see a message in the console that looks like this.\
![Debug Log](../raw/main/Wiki%20Dump/NetID/07.webp)
#
### Notes
With this script active you should be able to reuse network objects from any other scene since a new scene ID is created when copied to a new scene. Also, when copying an object from one scene to another, you won't see a console message for a new scene ID since a hash based on the scene path already ensures that the IDs will be different.

**IMPORTANT:** If you duplicate a networked object, a new scene ID is not created until you close and reopen the scene, so remember to do that before building your bundles (also save after reopening).