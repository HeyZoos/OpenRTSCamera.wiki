# Getting Started Fast

1. In `Edit > Project Settings > Input > Default Classes` ensure that your input classes are using the Enhanced Input plugin classes.

![image](https://user-images.githubusercontent.com/9408481/168480294-048b94a3-d3d4-48da-9f70-e2b3fe206e80.png)

2. Simply set the current level's `World Settings > GameMode Override` to `BP_OpenRTSGameMode`, this will set the default player pawn to be the RTS Camera

![image](https://user-images.githubusercontent.com/9408481/172019451-dbc92678-3c80-475a-997e-4d5b5c5a2fa9.png)

3. Drag in a `BP_CameraBoundsVolume` to your scene

![image](https://user-images.githubusercontent.com/9408481/172019469-1275612d-50c2-4b2b-ab90-1520ad4e5149.png)

# Getting Started Normally

1. In `Edit > Project Settings > Input > Default Classes` ensure that your input classes are using the Enhanced Input plugin classes.

![image](https://user-images.githubusercontent.com/9408481/168480294-048b94a3-d3d4-48da-9f70-e2b3fe206e80.png)

2. Create a new blueprint subclassing `BP_OpenRTSCamera`.

![image](https://user-images.githubusercontent.com/9408481/167229695-50670968-3492-4aef-9167-1fb015ca0b26.png)

3. Create a new blueprint subclassing `BP_OpenRTSGameMode` or create your own game mode! All that matters is that you set the `Default Pawn Class` in the game mode to your camera class.

![image](https://user-images.githubusercontent.com/9408481/167229756-4991d756-6306-4f11-a956-e37448bd56c9.png)

4. Set the default game mode in your project settings.

![image](https://user-images.githubusercontent.com/9408481/167230261-e09073d0-1934-4c8d-8edd-cfbcd27fed07.png)

5. Drag and drop a `Player Start` actor somewhere in the world, make sure it's near to the ground!

![image](https://user-images.githubusercontent.com/9408481/167229805-7af62691-f493-4f56-9bb3-2886ab6f2ae7.png)

![image](https://user-images.githubusercontent.com/9408481/167229790-a67d8dca-f586-45e6-b7f8-ff72a8987148.png)

6. In `BP_YourCamera`, set the input mapping context to the provided `IMC_InputRTSCameraInputs`. Now you should be able to move the camera around!

![image](https://user-images.githubusercontent.com/9408481/167230001-76018b48-aa3b-4c78-8511-eb08fb2a07b6.png)

7. (Optional) If you want to customize the inputs, copy `IMC_OpenRTSCameraInputs` or create a new `Input Mapping Context` data asset and update the reference. You'll need to provide bindings for the input actions in the `OpenRTSCamera Content > Inputs` folder.

![image](https://user-images.githubusercontent.com/9408481/167230068-0e023fee-9f20-4631-beb9-da824b1b7761.png)
