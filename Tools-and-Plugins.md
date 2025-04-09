## Content

1. [VR Template](https://github.com/fish8148/VRexperiance/wiki/Tools-and-Plugins#vr-template)
2. [3rd Person Template](https://github.com/fish8148/VRexperiance/wiki/Tools-and-Plugins#3rd-person-template)
3. [Variant Manager](https://github.com/fish8148/VRexperiance/wiki/Tools-and-Plugins#variant-manager)
4. [UMG UI Designer](https://github.com/fish8148/VRexperiance/wiki/Tools-and-Plugins#umg-ui-designer)
5. [Open XR](https://github.com/fish8148/VRexperiance/wiki/Tools-and-Plugins#open-xr)
6. [Meta Horizon](https://github.com/fish8148/VRexperiance/wiki/Tools-and-Plugins#meta-horizon)   

<br>

## VR Template
![](https://github.com/fish8148/VRexperiance/blob/main/wiki-files/Pasted%20image%2020250407122952.png)


Default template for VR games from Unreal Engine. Relevant assets include:
- Grabbable_SmallCube
- Grab Component
- Menu
- VRGameMode
- VRPawn
- VRTeleportVisualizer
- WidgetMenu

[Official Documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/vr-template-in-unreal-engine?application_version=5.5)

<br>

## 3rd Person Template
![](https://github.com/fish8148/VRexperiance/blob/main/wiki-files/Pasted%20image%2020250407123005.png)
Default template for 3rd person games in Unreal Engine. 

[Official Documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/third-person-template-in-unreal-engine)

<br>


## Variant Manager
![](https://github.com/fish8148/VRexperiance/blob/main/wiki-files/Pasted%20image%2020250407123353.png)

The Variant Manager is a specialized UI panel in the Unreal Editor that you can use to set up multiple different configurations of the Actors in your Level. Each of these configurations is referred to as a Variant. The Variant Manager helps you to:
- Set up these Variants
- Organize the Variants into categories called Variant Sets.
- Define what Actor properties each Variant should control, or what functions the Variants should invoke.
- Activate or "switch on" different Variants in the Unreal Editor.

[Official Documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/variant-manager-template-overview?application_version=5.5)

<br>


## UMG UI Designer
![](https://github.com/fish8148/VRexperiance/blob/main/wiki-files/Pasted%20image%2020250407123501.png)

Unreal Motion Graphics UI Designer (UMG) is a visual UI authoring tool which can be used to create UI elements such as in-game HUDs, menus or other interface related graphics you wish to present to your users. At the core of UMG are Widgets, which are a series of pre-made functions that can be used to construct your interface (things like buttons, checkboxes, sliders, progress bars, etc.). These Widgets are edited in a specialized Widget Blueprint, which uses two tabs for construction: the Designer tab allows for the visual layout of the interface and basic functions while the Graph tab provides the functionality behind the Widgets used.

[Official Documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/umg-ui-designer?application_version=4.27)

<br>


## Open XR
![](https://github.com/fish8148/VRexperiance/blob/main/wiki-files/Pasted%20image%2020250407123825.jpg)

OpenXR is a royalty-free, open standard that provides high-performance access to XR platforms and devices. With OpenXR, you can create an immersive experience in Unreal Engine that can run on any system that supports the OpenXR APIs. The OpenXR plugin in Unreal Engine supports extension plugins so you can add functionality to OpenXR without relying on engine releases.

[Official Documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/openxr?application_version=4.27)

<br>

## Meta Horizon
![](https://github.com/fish8148/VRexperiance/blob/main/wiki-files/Pasted%20image%2020250407124319.jpg)

Developing for Meta's VR products, like the Quest 3s, requires a plugin on top of OpenXR, and other developer tools/softwares. This plugin allows Unreal to control features custom to Meta Horizon's platform, including hand tracking, locomotion, cameras, notifications and [more](https://developers.meta.com/horizon/downloads/unreal). 

<br>

### Meta XR Plugin for UE5
The Meta XR plugin is required to customize Unreal Engine for developing Meta Horizon OS applications.

[Setting up the Meta XR plugin for your project](https://developers.meta.com/horizon/documentation/unreal/unreal-setting-up-metaxr-plugin/)
[Choosing an OpenXR Backend](https://developers.meta.com/horizon/documentation/unreal/unreal-openxr) -> Epic Native OpenXR Plugin




