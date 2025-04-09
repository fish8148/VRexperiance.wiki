## Content  
1. [VR Menu](https://github.com/fish8148/VRexperiance/wiki/Blueprints#vr-menu---in-game-menu-for-vr-game-modes)
2. [Dynamic Panel](https://github.com/fish8148/VRexperiance/wiki/Blueprints#dynamic-panel----panel-that-can-display-slides-of-content)
3. [Media Player](https://github.com/fish8148/VRexperiance/wiki/Blueprints#media-player---blueprints-that-enable-video--audio-playback)
4. [Player & Interactions](https://github.com/fish8148/VRexperiance/wiki/Blueprints#player--interactions---the-blueprints-that-enable-player-controls-and-interactions)

## VR Menu - *In game menu for VR game modes*


#### Widget menu  
UMG GUI widget for the in game menu. Is called up when menu button is selected in VR. Used the 'WidgetMenu' Blueprint from VRTemplate as a base. Built out features on menu, including:
- Sliders for room brightness, light temperature, and media volume
- Media controls for Media Player
- Change materials function using Variant Manager

#### Menu  
Blueprint Class that is included in the VR default template. Contains logic for opening the menu, load animation, and input controls.


## Dynamic Panel  - *Panel that can display slides of content*


#### WB_DynamicPanelWidget
Contains UMG menu that displays content. Can increment both ways and change information on BP_DynamicPanel and BP_DynamicLight. Content is passed via S_PanelInfo objects stored in array.

#### S_PanelInfo  
Structure that passes in 5 values (title, year, description, brush, light color). Is used to store information per 'page' on WB_DynamicPanelWidget, and the light color for BP_DynamicLight.

#### WCB_DynamicPanelComponent  
Widget Component that has WB_DynamicPanelWidget as it's class. Allows us to add panel to any actor by adding this component.

#### BP_DynamicPanel  
Contains a Static mesh panel with WCB_DynamicPanelComponent component added at the bottom. The static mesh has a material that is changed dynamically depending on what is displayed on WB_DynamicPanelWidget.

#### BP_DynamicLight  
Contains spotlight with color variable that is changed dynamically depending on what is displayed on WB_DynamicPanelWidget.

#### BP_DynamicLight_Small  
Is a smaller, child BP of BP_DynamicLight. Identical in everyway other than radius size for light.

#### List Blueprints  
In the Dynamic Panel Widget, there is an auto populating list. The blueprints that enable the list are: BP_ListViewData, S_ListViewData, & BI_List
You should not have to deal with these blueprints, but if you have issues with the list these may be the culprits.



## Media Player - *Blueprints that enable video & audio playback*

#### Media_MediaPlayer  
Media Player asset you add videos/music/playlists to. It is used to connect materials, media playlists, and more together.

#### Media_Playlist  
A user can create Media Playlists to play a user-defined selection of media from the Media Player. Playlists are activated from the blueprint that is using/controlling the media. In this projects case, that is [[VR Menu]]'s blueprint.

#### BP_Projector  
Blueprint containing three lights, R, B, & G. Each projecting a different color way from the current video playing on the video playlist. This BP can be used as a projector, or for dynamic ambient lighting in your project.

#### Media_ProjectorBlue/Green/Red  
materials used to enable BP_Projector.

NOTE: *Controls for Media Player are located in the VRMenu Widget*

#### Relevant Links  
[Play a Video File](https://dev.epicgames.com/documentation/en-us/unreal-engine/play-a-video-file-in-unreal-engine)  
[Using Media Playlists](https://dev.epicgames.com/documentation/en-us/unreal-engine/using-media-playlists-in-unreal-engine)  



## Player & Interactions - *The blueprints that enable player controls and interactions*

#### VRPawn
A pawn is the physical representation of the user and defines how the user interacts with the virtual world. In the VR Template, the Pawn contains the logic for input events from the motion controllers.

#### BP_HUD  
Overlays on top of the VRPawn, and acts as a user hud. This project uses this bp to display subtitles, but this could be substituted out for other features.

[Attaching Items to the Head-Mounted Display](https://dev.epicgames.com/documentation/en-us/unreal-engine/attaching-items-to-the-hmd-in-unreal-engine)

#### Grab Component
Allows a user to interact with and manipulate virtual objects by simulating the act of grabbing and moving them. Achieved by attaching the component to the object. There are 2 main types of grabs: fixed and snappable.

![](https://github.com/fish8148/VRexperiance/blob/main/wiki-files/Pasted%20image%2020250408103017.png)  

#### Variable: Grab distance variable
Allows for snappable objects to be grabbed from a Distance. Only enabled for snappable grab components. Grab Distance variable (measured in Unreal Units) allows you to change the grab distance of objects, and is located in the VR pawn BP.