The configuration file is found at "VSxxRx PCFULL\BepInEx\config\VSVRMod2.cfg"\
It can be opened with any text editor.

## Current options

### Controls
Use Head Movement - Enable or disable the ability to press buttons by nodding or shaking your head.\
Setting type: Boolean (true or false)\
Default value: true

Automatic Screen Swap - Automatically swap the game output to your monitor when your headset is removed. Only works on Oculus/Meta and WMR headsets, but not when using Oculus/Meta as your default runtime.\
Setting type: Boolean (true or false)\
Default value: true

Visible Controllers - Places a particle effect and L/R indicatiors where your VR controllers are. Makes it easier to find them if you set them down.\
Setting type: Boolean (true or false)\
Default value: true

### Camera
VR Camera Scale - Scale of the VR camera. A value of 0.5 would make the camera half size, making everything else appear twice as large.\
Setting type: Float (Any number above 0)\
Default value: 1

Fix Camera Height - Makes the VR camera respect the actual distance from your head to the floor, instead of being scene dependent. Not recommended.\
Setting type: Boolean (true or false)\
Default value: false

Fix Camera Rotation - Makes the VR camera respect the actual rotation of your head, instead of being scene dependent. Not recommended.\
Setting type: Boolean (true or false)\
Default value: false

### UI
Show Button Prompts - Show images beside various UI elements demonstrating how to interact with them using VR controllers.\
Setting type: Boolean (true or false)\
Default value: true

UI Distance - How far away the UI appears from your face in meters.\
Setting type: Float (Any number above 0)\
Default value: 0.5

Task Gradient - Enable or disable the semitransparent gradient behind the task text.\
Setting type: Boolean (true or false)\
Default value: true

UI Scale - Scale the overall size of the UI up or down.\
Lowering this could be helpful if some UI elements are difficult to see in your headset due to limited FOV.\
Setting type: Float (Any number above 0)\
Default value: 1

UI Height Offset - Vertically moves the UI. 10 units corresponds to roughly 1 degree up in VR.\
Changing this could be helpful if some UI elements are difficult to see in your headset due to limited FOV.\
Setting type: Float (Any number)\
Default value: 0

### Greenscreen
Greenscreen Color - Color of the greenscreen in RGBA format. Default is R:00 G:00 B:FF A:FF for full opacity blue.\
Setting type: Color (RRGGBBAA hex code)\
Default value: 0000FFFF

Use Greenscreen Background - If true, the session background will be set to the greenscreen color background.\
**<u>IMPORTANT</u>: For this to have an effect, turn off the ingame environment in Options -> General -> Graphics Settings -> No Background. You should probably turn off particles too.**\
If you enable this setting, you should probably also enable "Fix Camera Height," "Fix Camera Angle," and disable "Task Gradient" in this config.\
Other apps, like [Virtual Desktop](https://www.vrdesktop.net/), can key out a greenscreen for passthrough.\
I don't really recommend using background passthrough, as many poses will look very strange.\
Setting type: Boolean (true or false)\
Default value: false

UI Greenscreen - Enables a toggleable greenscreen that covers everything except the UI, making it possible to find things without removing your headset.\
Setting type: Boolean (true or false)\
Default value: false