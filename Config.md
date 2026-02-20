The configuration file is found at "VSxxRx PCFULL\BepInEx\config\VSVRMod2.cfg"\
It can be opened with any text editor.

## Current options

### Gameplay

Extra Urge Timeout - Addional time to accept or reject urges. If you find yourself struggling to say phrases on time with voice control, increasing this Setting type: Single (Any number above 0)\
Default value: 0

### Controls

Use Head Movement - Enable or disable the ability to press buttons by nodding or shaking your head.\
Setting type: Boolean (true or false)\
Default value: true

Yes Threshold - How many vertical movements of your head trigger the left option. 2 means up then down (or vice versa).\
Setting type: Int32 (whole number)\
Default value: 2

No Threshold - How many horizontal movements of your head trigger the right option. 3 is recommended since headshakes are more sensitive than nods.\
Setting type: Int32 (whole number)\
Default value: 3

Automatic Screen Swap - Automatically swap the game output to your monitor when your headset is removed. Only works on Oculus and WMR headsets.\
Setting type: Boolean (true or false)\
Default value: true

Visible Controllers - Places a particle effect and L/R indicatiors where your VR controllers are. Makes it easier to find them if you set them down.\
Setting type: Boolean (true or false)\
Default value: true

### Camera

VR Camera Scale - Scale of the VR camera. A value of 0.5 would make the camera half size, making everything else appear twice as large.\
Setting type: Single (Any number above 0)\
Default value: 1

Fix Camera Height - Makes the VR camera respect the actual distance from your head to the floor, instead of being scene dependent. Not recommended.\
Setting type: Boolean (true or false)\
Default value: false

Fix Camera Rotation - Makes the VR camera respect the actual rotation of your head relative to the floor, instead of being scene dependent. Not recommended.\
Setting type: Boolean (true or false)\
Default value: false

### UI

Show Button Prompts - Show images beside various UI elements demonstrating how to interact with them using VR controllers.\
Setting type: Boolean (true or false)\
Default value: true

UI Distance - How far away the UI appears from your face in meters.\
The relative size will not change, i.e. if you make it closer to you it will also become smaller such that it takes up the same FOV.\
Setting type: Single (Any number above 0)\
Default value: 0.5

Task Gradient - Enable or disable the semitransparent gradient behind the task text. May not work in all circumstances.\
Setting type: Boolean (true or false)\
Default value: true

UI Scale - Scale the overall size of the UI up or down.\
Lowering this could be helpful if some UI elements are difficult to see in your headset due to limited FOV.\
Setting type: Single (Any number above 0)\
Default value: 1

UI Height Offset - Vertically moves the UI. 10 units corresponds to about 1 degree in VR.\
Changing this could be helpful if some UI elements are difficult to see in your headset due to limited FOV.\
Setting type: Single (Any number)\
Default value: 0

UI Position Smoothing - How slowly the UI snaps to the position you are looking. LOWER is snappier.\
Setting type: Single (Any number above 0)\
Default value: 0.08

UI Rotation Smoothing - How slowly the UI snaps to the rotation you are looking. HIGHER is snappier.\
Setting type: Single (Any number above 0)\
Default value: 10

### Greenscreen

Greenscreen Color - Color of the greenscreen in RGBA format. Default is R:00 G:00 B:FF A:FF for full opacity blue.\
Setting type: Color (RRGGBBAA hex code)\
Default value: 0000FFFF

Use Greenscreen Background - If true, the session background will be set to the greenscreen color background.\
**<u>IMPORTANT</u>: For this to have an effect, turn off the ingame environment in Options -> General -> Graphics Settings -> No Background.**\
If you enable this setting, you should probably also enable "Fix Camera Height," "Fix Camera Angle," and disable "Task Gradient" in this config.\
Other apps, like [[Virtual Desktop](https://www.vrdesktop.net/)](https://www.vrdesktop.net/), can key out a greenscreen for passthrough.\
I don't really recommend using full passthrough, as many poses will look very strange.\
Setting type: Boolean (true or false)\
Default value: false

UI Greenscreen - Enables a toggleable greenscreen that covers everything except the UI, making it possible to find things without removing your headset.\
Setting type: Boolean (true or false)\
Default value: false

### Speech Recognition

Enable Speech Recognition - Enables local speech recognition with Vosk.\
Setting type: Boolean (true or false)\
Default value: false

Press Buttons With Voice - The words on the two main buttons can be said aloud to press them. Speech recognition must be enabled for this to do anything.\
Setting type: Boolean (true or false)\
Default value: true

Speak Urges With Voice - Speak urges will automatically be accepted if the given phrase is said. Speech recognition must be enabled for this to do anything.\
Setting type: Boolean (true or false)\
Default value: true

Urge Give in/Resist With Voice - All urges can be accepted or declined by saying 'give in' or 'resist'. Speech recognition must be enabled for this to do anything.\
Setting type: Boolean (true or false)\
Default value: true

Yes and No - Saying 'yes' and 'no' will always press the left and right buttons, respectively. Speech recognition must be enabled for this to do anything.\
Setting type: Boolean (true or false)\
Default value: true

Safeword - The phrase that will activate the safeword feature when said. Speech recognition must be enabled for this to do anything.\
Setting type: String (text)\
Default value: Red Light