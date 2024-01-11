# Input Mappings

All of the movement control mappings are declared in the `OpenRTSCameraInputs` file in the plugin folder. If you can't see this file, you probably need to enable viewing plugin content in the `Content Browser > Settings` menu. 

![image](https://user-images.githubusercontent.com/9408481/168482091-2e36b875-92f5-4323-bdc6-59cb1c268f4d.png)

There you can see the default mappings. 

![image](https://user-images.githubusercontent.com/9408481/168482148-7848ac27-0718-481c-b740-c1a5e6d4fa08.png)

# Using a custom mapping

If you want to use your own bindings, you can create a new `InputMappingContext` or just duplicate this one. Then overwrite the mapping context in your camera blueprint.

![image](https://user-images.githubusercontent.com/9408481/168482348-89f90f3f-8316-48d7-b12e-6bce5692342d.png)

Make sure to take note of what kind of data the input actions expect, you can check by looking at the `Value Type` for each of the `Input Actions` in the plugin's `Inputs` folder.

![image](https://user-images.githubusercontent.com/9408481/168482368-30a36028-cb40-485f-8d42-43f2abb943fc.png)
