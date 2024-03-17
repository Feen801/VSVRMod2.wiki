# If you are just updating the mod, instead of installing for a fresh copy of the game, you can skip to step 4.

1. Ensure that you have SteamVR and that it is set as your default OpenXR runtime.
   * Other runtimes may work, but I can't guarantee reliability. Oculus, for instance, does not allow in-game buttons to be clicked unless the headset is being worn.
 
2. Download [BepInEx](https://builds.bepinex.dev/projects/bepinex_be), a Unity mod loader. I used #682, BepInEx Unity (Mono) for Windows (x64) games.

3. Extract the contents of the BepInEx zip into your "VSxxRx PCFULL" folder. It will look like this:

![Screenshot 2023-12-31 214803](https://github.com/Feen801/VSVRMod2/assets/130795536/2caba109-9d83-43d8-95df-8b75711a6a0f)

4. From the VSVR2 zip, drag the "Virtual Succubus_Data" folder into your "VSxxRx PCFULL" folder, like this:
   * If you are upgrading the VR mod instead of installing it on a new copy, choose "replace" if you are asked what to do with existing files.

![Untitled](https://github.com/Feen801/VSVRMod2/assets/130795536/f044eaeb-7df1-4e56-82d3-2d93f9e94af3)

5. Put the VRVRMod2.dll file into "VSxxRx PCFULL\BepInEx\plugins"

6. Run the game, it should start SteamVR. It will start outputting to VR once a session is started.