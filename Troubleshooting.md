Common issues with solutions will be placed here.

### Stuttering/Delayed camera movement
* Try restarting your PC.
* Switch your OpenXR runtime to the one that best matches your headset. For Oculus/Meta, in the Meta app, go to Settings -> General -> OpenXR Runtime -> Set Meta Quest Link as the active OpenXR runtime.
  * I recommended SteamVR in the setup guide, but this is because Oculus/Meta will not allow you to interact with the main menu without wearing your headset, even though it won't display in the headset. You can get around this by putting a finger over the sensor in the top of the headset.

### Controllers don't work
* Press the "Check for Controllers" button. This will print any active VR devices to the console.
![image](https://github.com/Feen801/VSVRMod2/assets/130795536/fda5ec87-8e20-4b9a-ba25-c678e482c0ec)
  * On Oculus devices, you *might* need to be wearing the headset for controllers to be found.
* The radial menu is disabled during the session intro, it will not work until afterwards.

### I'm floating way above her
* Press the "Reset/Center Camera" button

### Doing a second session doesn't work properly
* Restart the game after each session

### How do I uninstall the mod?
* If you just want to play without VR, use the "Virtual Succubus NO VR" shortcut.
* If you want to stop it from launching VR entirely, delete the mod file at "VSxxRx PCFULL\BepInEx\plugins\VSVRMod2.dll"
* If you want to also remove BepInEx, the mod loader, deleting "VSxxRx PCFULL\winhttp.dll" will stop it from loading.
  * The other BepInEx files are "VSxxRx PCFULL\.doorstop_version", "VSxxRx PCFULL\changelog.txt", "VSxxRx PCFULL\doorstop_config.ini", and the folder "VSxxRx PCFULL\BepInEx". You can delete those as well.

### If your issue isn't listed here, you can ping or DM me on Discord and I will try to help.