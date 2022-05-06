1. Create a `BlockingVolume` instance, set it to whatever scale you'd like, only the X and Y values of the volume will be used

![image](https://user-images.githubusercontent.com/9408481/167170505-fd329ebf-39bd-4ca4-bbd4-3a932aa50c2c.png)

2. (Optional) Disable all collision responses so that the volume does not interfere with your game's systems

![image](https://user-images.githubusercontent.com/9408481/167170629-60550ef9-a3a5-490d-83d3-748ad4e980da.png)

3. Add `@CameraBounds` to the `Actor Tags` of this instance

![image](https://user-images.githubusercontent.com/9408481/167170778-d2c50c54-a153-4677-afeb-519b22b98a6b.png)

The `AC_RTSCamera` component will now detect the camera bounds on spawn and restrict its position to within the volume.