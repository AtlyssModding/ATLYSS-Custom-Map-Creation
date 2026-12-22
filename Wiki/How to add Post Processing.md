This requires [**AtlyssPostProcessing**](https://thunderstore.io/c/atlyss/p/Marioalexsan/AtlyssPostProcessing/) by Marioalexsan.
- [**Installation**](#installation)
- [**Layer & Volume**](#layer-&-volume)
- [**Effects**](#effects)
- [**Camera Layer**](#camera-layer)
- [**Testing & Troubleshooting**](#testing-&-troubleshooting)
## Installation
1. Open `Window > Package Manager`.
2. Set the dropdown to `Unity Registry`.
3. Search for `Post Processing` and click "Install".

If it doesn't appear, click the plus button and choose `Add package by name...`, then enter `com.unity.postprocessing`.
#
## Layer & Volume
- Creating a **Post Processing Layer**: Open `Edit > Project Settings > Tags and Layers`, then add a new layer called `PostProcessing` in **Layer 31**. This layer is what links the volume to the camera, so keep all the names consistent!
1. In your scene, create an empty GameObject (`GameObject > Create Empty`) called `PostProcessVolume`, and set its layer to `PostProcessing`.
2. Click `Add Component` and add `Post-process Volume`.
3. Disable `Is Global` so the effects only apply in the map. If enabled, it will leak to other maps for the host.
4. Click "New" next to the Profile field to create a profile asset. Save it somewhere in the project, like `Assets/PostProcessing`.
#
## Effects
With the volume selected, click `Add effect...` in the profile. Common choices include:
- `Bloom`: Soft glow around bright areas. Keep Intensity low to avoid washing out the scene.
- `Color Grading`: Tone, contrast, saturation, and overall mood.
- `Ambient Occlusion` (AO): Adds contact shadows in corners and crevices. It can look off on characters; recommend leaving this off if you don't like see-through, ambient occlusions on the character.
- `Depth of Field` (DoF): Blurs distant or near objects.
- `Auto Exposure` (AE): Adjusts brightness automatically.
- `Vignette`, `Chromatic Aberration`, `Grain`: Stylistic extras, best used lightly.

Tick the checkbox next to each parameter to override it, otherwise the default value is used.
#
## Camera Layer
This is already setup by AtlyssPostProcessing. However if you want to see the effects, it's recommended to create a camera or use the skybox camera in the scene. For effects to render, the camera needs a Post-process Layer component: Select your scene's camera or a testing one, add the component, and set the layer to `PostProcessing`. (Anti-Aliasing is not required).

Certain effects won't show on the skybox camera, so it's recommended tot make your own and going into the "Game View" intead of Scene View. Do not publishh your map with a custom mera you made for post-processing, or a Post-process Layer in the skybox camera.
#
## Testing & Troubleshooting
Preview in the Scene or use "Game View" with your test camera. Build the map and load it in ATLYSS, then compare it to the editor preview. Lighting, Exposure, and Ambient Occlusion often look different in-game, so expect to tweak values after the first build.

| Problems                       | Likely causes                                           | Fixes                                                        |
| ------------------------------ | ------------------------------------------------------- | ------------------------------------------------------------ |
| No effects in editor!          | Camera's missing Post-process Layer, or layer mismatch? | Check the layer on both the camera and volume.               |
| Scene is too bright or dark!   | `Auto Exposure` or HDR colour grading?                   | Narrow the EV range, or lower Post-exposure.                 |
| Characters look dirty or dark! | `Ambient Occlusion` is too strong?                      | Lower Intensity or disable AO or just disable it completely. |
| Everything looks blurry!       | `Depth of Field` focus distance is wrong?               | Adjust Focus Distance and/or Aperture or lower the effect.   |
| Bloom blows out highlights!    | Intensity or Threshold is too aggressive?               | Lower Intensity & raise Threshold.                           |

For more information, check out the official Unity documentation for [**getting started**](https://docs.unity3d.com/Packages/com.unity.postprocessing@3.4/manual/Quick-start) and [**Post Processing Stack v2**](https://docs.unity3d.com/Packages/com.unity.postprocessing@3.4/manual/index) by Unity.
- Change one effect at a time to see what each one does.
- Keep "Bloom" and "Depth of Field" subtle to avoid weird bright objects and blurry maps.
- Duplicate the profile before experimenting, so you can easily revert.
- Test with a player character in the scene, since some effects react differently to character models than to the environment. The `[Race.FBX]`s from [Mellodonix](https://www.youtube.com/channel/UCW1qQXqYp3aKW5S5y6nyGdg)'s [**Google Drive**](https://drive.google.com/file/d/16WAI8ZDaQgxyEnAIMqZd2nFjj1SXCtHx/view) can be used.
<!-- https://github.com/AtlyssModding/ATLYSS-Modding-Resources/tree/main/Vanilla%20Assets ->>
