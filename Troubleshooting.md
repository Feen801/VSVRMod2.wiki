Common issues with solutions will be placed here.

### Stuttering/Delayed camera movement
* Try restarting your PC.
* Switch your OpenXR runtime to the one that best matches your headset. For Oculus/Meta, in the Meta app, go to Settings -> General -> OpenXR Runtime -> Set Meta Quest Link as the active OpenXR runtime.
  * I recommended SteamVR in the setup guide because using the Meta app will force freeze the game when the headset isn't being worn. Because of that, toggling the game to your monitor in a session will not work properly. You can get around this by putting a finger over the sensor in the top of the headset, and using the toggle key in shown on the controls page.

### VR doesn't start
* The main menu does not output to VR, try starting a session.
* Check that the mod file is located at "VSxxRx PCFULL\BepInEx\plugins\VSVRMod2.dll"
* There should be a second window with debug output that launches when you run the game. If not, BepInEx is installed wrong, or you have the wrong version. Check that you have the exact version of BepInEx stated in the installation guide.
   * <details closed>
      <summary>Expected Contents of "VSxxRx PCFULL" with BepInEx installed (CLICK TO EXPAND)</summary>
      BepInEx<br/>
      MonoBleedingEdge<br/>
      Virtual Succubus_Data<br/>
      .doorstop_version<br/>
      changelog.txt<br/>
      doorstop_config.ini<br/>
      UnityCrashHandler64.exe<br/>
      UnityPlayer.dll<br/>
      Virtual Succubus NO VR.lnk (Only appears after the game is run with the mod at least once.)<br/> 
      Virtual Succubus.exe<br/>
      winhttp.dll
    </details>
* Ensure the monitor that is displaying the game is connected to the same GPU as the VR headset. Don't plug your monitor into your motherboard/iGPU and the headset into your dedicated card.

### There is a crash with an error message when I try to run the game
* Make sure the mod is installed correctly. Most likely, you made a mistake when copying Virtual Succubus_Data.
   * If files are missing, its probably easiest to try installing again on a fresh copy of the game. You won't lose save data, that is stored elsewhere.
   * <details closed>
      <summary>Expected Contents of "VSxxRx PCFULL\Virtual Succubus_Data" (CLICK TO EXPAND)</summary>
      Managed<br/>
      Plugins<br/>
      Resources<br/>
      StreamingAssets<br/>
      UnitySubsystems<br/>
      app.info<br/>
      boot.config<br/>
      globalgamemanagers<br/>
      globalgamemanagers.assets<br/>
      globalgamemanagers.assets.resS<br/>
      level0<br/>
      level0.resS<br/>
      level1<br/>
      level2<br/>
      level2.resS<br/>
      level3<br/>
      level4<br/>
      level4.resS<br/>
      level5<br/>
      level6<br/>
      resources.assets<br/>
      resources.assets.resS<br/>
      resources.resource<br/>
      RuntimeInitializeOnLoads.json<br/>
      ScriptingAssemblies.json<br/>
      sharedassets0.assets<br/>
      sharedassets0.assets.resS<br/>
      sharedassets1.assets<br/>
      sharedassets1.assets.resS<br/>
      sharedassets1.resource<br/>
      sharedassets2.assets<br/>
      sharedassets2.resource<br/>
      sharedassets3.assets<br/>
      sharedassets3.assets.resS<br/>
      sharedassets3.resource<br/>
      sharedassets4.assets<br/>
      sharedassets5.assets<br/>
      sharedassets5.resource<br/>
      sharedassets6.assets
    </details>

### Controllers don't work
* Press the "Check for Controllers" button. This will print any active VR devices to the console.
![image](https://github.com/Feen801/VSVRMod2/assets/130795536/fda5ec87-8e20-4b9a-ba25-c678e482c0ec)
  * On Oculus devices, you *might* need to be wearing the headset for controllers to be found.
* The radial menu is disabled during the session intro, it will not work until afterwards.

### I'm floating way above her
* Press the "Reset/Center Camera" button

### How do I uninstall the mod?
* If you just want to play without VR, use the "Virtual Succubus NO VR" shortcut.
* If you want to stop it from launching VR entirely, delete the mod file at "VSxxRx PCFULL\BepInEx\plugins\VSVRMod2.dll"
  * There will still be some left over Unity plugins in Virtual Succubus_Data that the mod required to run. Deleting all of these would be a hassle, and they won't do anything if the mod isn't present. If you really want them removed its easiest to install a fresh copy of the game. You won't lose save data, that is stored elsewhere.
* If you want to also remove BepInEx, the mod loader, deleting "VSxxRx PCFULL\winhttp.dll" will stop it from loading.
  * The other BepInEx files are "VSxxRx PCFULL\\.doorstop_version", "VSxxRx PCFULL\changelog.txt", "VSxxRx PCFULL\doorstop_config.ini", and the folder "VSxxRx PCFULL\BepInEx". You can delete those as well.

### If your issue isn't listed here, you can ping or DM me on Discord and I will try to help.