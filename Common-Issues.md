# Actor components disappearing when resetting the editor

I'm not sure what causes this issue. The only thing I've found that works for me the following:
1. Re-add the components to the blueprints
2. Duplicate the blueprint
3. Select **both the corrupted blueprint and the duplicate**

![image](https://github.com/HeyZoos/OpenRTSCamera/assets/9408481/35556222-9bc7-4621-a601-3279eb8427c4)

4. Right click and select to `Asset Actions > Replace References`

![image](https://github.com/HeyZoos/OpenRTSCamera/assets/9408481/40c2842d-e512-4758-b16f-d439fc54efa3)

5. Select the duplicate and click `Consolidate Assets`

![image](https://github.com/HeyZoos/OpenRTSCamera/assets/9408481/e5c3ac3d-93d1-414e-ac06-8346c429c1df)

6. When closing the editor, **save all the assets**.

7. To restore the original name, you need to fix up the redirectors, first you need to filter for them:

![image](https://github.com/HeyZoos/OpenRTSCamera/assets/9408481/c2c95af4-bb5b-4f6c-9824-ed7135b9c173)

8. Then right-click them and select `Fix Up`, you will then be able to rename the duplicate back to the original

![image](https://github.com/HeyZoos/OpenRTSCamera/assets/9408481/b1c11135-feca-4522-89af-4ddb0695e6b5)


If this doesn't work there's also variety of things to try, this seems to be a known issue with the live-coding in particular:

- [UE5 Blueprint reset and requires code compile](https://www.reddit.com/r/unrealengine/comments/uagkhc/ue5_blueprint_reset_and_requires_code_compile/?utm_source=share&utm_medium=web2x&context=3)