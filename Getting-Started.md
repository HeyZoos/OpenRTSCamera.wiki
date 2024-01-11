1. In `Edit > Project Settings > Input > Default Classes` ensure that your input classes are using the Enhanced Input plugin classes.

![image](https://user-images.githubusercontent.com/9408481/168480294-048b94a3-d3d4-48da-9f70-e2b3fe206e80.png)

2. Click `Add` in the `Content Browser`

![image](https://user-images.githubusercontent.com/9408481/173247182-324f8220-c64f-4653-bdb8-766612bf70ee.png)

3. Create a new `BlueprintClass`

![image](https://user-images.githubusercontent.com/9408481/173247193-c2cf4779-93ce-4c6d-a35a-d50fa0558145.png)

4. Search for and choose `BP_RTSCamera`

![image](https://user-images.githubusercontent.com/9408481/173247222-6d48de35-66ca-4220-86b8-a6ed87964b92.png)

5. Drag it into your scene

![image](https://user-images.githubusercontent.com/9408481/173247265-f795f3d3-ae4b-41ac-ad43-87d58f0176ba.png)

6. Take over the view target in the `Begin Play` event of your camera class. Be aware that the `Set Active Camera` method makes use of a `Player Controller` instance that is not present on dedicated servers. You may need to also track down and disable other competing cameras. I don't know of a graceful way of dealing with this yet. 😞

![image](https://github.com/HeyZoos/OpenRTSCamera/assets/9408481/ed167081-8216-4a45-b8d5-4c198065efff)

If the RTS Camera is still competing with other cameras and camera managers, you can also try setting `Auto Manage Active Camera Target` in the `Player Controller` instance to false.

![image](https://user-images.githubusercontent.com/9408481/216800567-7287a1e7-e9c6-4ab5-9e1f-ef724ab1b340.png)

7. Click on the `Place Actors Panel`

![image](https://user-images.githubusercontent.com/9408481/173247336-5fb35eca-8dad-448e-9377-8ebbbf783719.png)

8. Search for and drag in a `RTSCameraBoundsVolume` to your scene

![image](https://user-images.githubusercontent.com/9408481/172726861-ba27ecb0-faa6-4404-8618-c2069c7751e0.png)

9. (Optional) [Customize the inputs](https://github.com/HeyZoos/OpenRTSCamera/wiki/Movement-Controls#using-a-custom-mapping)