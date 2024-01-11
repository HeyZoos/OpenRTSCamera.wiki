Unit selection is a bit of functionality unrelated to the camera, but since they often go together I added an implementation here for convenience.

1. Add the `RTSSelector` component to your `Player Controller` class.

![image](https://github.com/HeyZoos/OpenRTSCamera/assets/9408481/4ec8e019-772a-49d2-b0fb-7e9cfa8ac1d3)

This component provides access to an array of `Selected Actors` which you can use to implement unit orders.

![image](https://github.com/HeyZoos/OpenRTSCamera/assets/9408481/d585b577-8a01-4bf5-b26d-734e22c749a2)

2. In order to populate those selected actors we need to make use of the HUD. In the future I'd like to make this more composable, but HUD classes don't support component classes so for the time being I've provided a new HUD class. You'll want to create your own blueprint class as the `RTSHUD` class has plenty of hooks which can be [overridden](https://github.com/HeyZoos/OpenRTSCamera/blob/main/Source/OpenRTSCamera/Public/RTSHUD.h).

![image](https://github.com/HeyZoos/OpenRTSCamera/assets/9408481/7b5e960e-4508-4133-ab63-447a5166cf73)

3. Finally, in order to make actors in the scene selectable, their blueprints need to have an `RTSSelectable` component. You will also want to create your own blueprint class as this is how we customize the feedback when a unit is selected.

![image](https://github.com/HeyZoos/OpenRTSCamera/assets/9408481/79a55eaa-114a-46f5-8564-4124b49aa718)

4. In your own `RTSSelectable`-derived blueprint, we can set up some quick and dirty feedbacks by overriding the `On Selected` and `On Deselected` events.

![image](https://github.com/HeyZoos/OpenRTSCamera/assets/9408481/a4adaeab-8bd3-4027-a9eb-7ad85468296b)

![image](https://github.com/HeyZoos/OpenRTSCamera/assets/9408481/eee5f7eb-4987-4ea0-a944-f173a7e8b207)

5. Add this custom blueprint to an actor in the scene.

![image](https://github.com/HeyZoos/OpenRTSCamera/assets/9408481/3317e9c3-67cd-4605-a5db-464edba8d4d2)

6. Now drag-select the character, and the On Selection event should fire (it might be a little tricky to catch them if you're using the Top Down starter package like I am).

![image](https://github.com/HeyZoos/OpenRTSCamera/assets/9408481/ee0def66-7184-4beb-afd4-11283e17d978)

![image](https://github.com/HeyZoos/OpenRTSCamera/assets/9408481/f5e51fca-53d1-4d97-a53e-e441a59fee4d)

7. This is quite boring of course, so let's set up a unit highlighting system found in lots of traditional RTS games. First, start by adding a `Decal` component to the actor class containing your selectable component.

![image](https://github.com/HeyZoos/OpenRTSCamera/assets/9408481/1ebb80a1-bf4e-42aa-8388-86d1bf922db1)

8. Resize the decal to be facing down and near the actor's feet.

![image](https://github.com/HeyZoos/OpenRTSCamera/assets/9408481/07d47101-62b6-478a-8dde-df5e20352ceb)

9. I've included an example material `M_UnitSelection` for convenience.

![image](https://github.com/HeyZoos/OpenRTSCamera/assets/9408481/c254fe2e-6bdd-43dd-a11a-2da72f2d47d3)

10. Set the default visibility of the decal to be `false`.

![image](https://github.com/HeyZoos/OpenRTSCamera/assets/9408481/3a02616a-3fd1-4d1e-941c-26b924ef39b5)

11. Now, in your selectable blueprint, update the `On Selected` and `On Deselected` events to the following to toggle the visibility of the Decal component. That should do it!

![image](https://github.com/HeyZoos/OpenRTSCamera/assets/9408481/e8fa2f1b-9ce5-46b8-b51c-ee04ca73a065)

![image](https://github.com/HeyZoos/OpenRTSCamera/assets/9408481/1df81595-06fa-49db-8142-e14dc386f0ef)





