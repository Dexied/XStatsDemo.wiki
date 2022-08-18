With the help of `modifiers` you can manage the statistics, for example to change the `health` or `mana`. 

Modifiers are of two kinds: 

1. `XStatsModifier` - has two events, `PostActivate` and `PostDeactivate`. Used to create effects that are independent of time, such as when we want to increase the health level if the player enters a certain area and decrease the health level when the player leaves the area.
2. `XStatsModifierTickable` - has three events, `PostActivate`, `PostDeactivate` and `PostTick`. Used to create effects that are triggered depending on the time. For example, if we want to make a regeneration effect that will restore the player's health every second.

**`You can replicate any values in the modifiers. Also, PostActivate, PostDeactivate, PostTick only work on the server side.`**

![image](https://user-images.githubusercontent.com/33525453/185454887-51b3f467-176c-46ee-8081-641d3ee72443.png)

![line](https://user-images.githubusercontent.com/33525453/185454906-be92595e-24cd-4ce1-88ff-5ba136711fd3.png)

* `PostActivate` - This event is triggered as soon as the modifier is created. At this point you can already get `XStatsComponent` and `CustomData`.

![image](https://user-images.githubusercontent.com/33525453/185455643-d2b409f5-a699-45f9-9638-e8a8dd7138a2.png)

![line](https://user-images.githubusercontent.com/33525453/185454906-be92595e-24cd-4ce1-88ff-5ba136711fd3.png)

* `PostDeactivate` - This event is triggered as soon as the modifier is destroyed. 

![image](https://user-images.githubusercontent.com/33525453/185455565-e4d5d086-5cc9-4cc9-b7b0-a466b94bbe8f.png)

![line](https://user-images.githubusercontent.com/33525453/185454906-be92595e-24cd-4ce1-88ff-5ba136711fd3.png)

* `PostTick` - This event only works in `XStatsModifierTickable`. It starts immediately after `PostActivate` and will run until the modifier is destroyed. For example, you can make the player's energy decrease every second.

![image](https://user-images.githubusercontent.com/33525453/185456139-814afefe-40cb-48f7-a4cf-5cef3005f0c6.png)


![line](https://user-images.githubusercontent.com/33525453/185454906-be92595e-24cd-4ce1-88ff-5ba136711fd3.png)

Now that you know how modifiers work, let's create one modifier that will increase our health every second.

First, create a new blueprint from the `XStatsModifierTickable`.

![image](https://user-images.githubusercontent.com/33525453/185456953-c4bc96d5-111a-493d-8c86-f704c30e6a36.png)

![image](https://user-images.githubusercontent.com/33525453/185457018-d27962cb-0bc6-495f-be0f-a7686d8c07c8.png)

I will name it `BP_HealthRegenerationModifier`.

![image](https://user-images.githubusercontent.com/33525453/185457076-ccd7017b-cb83-4313-b49a-c69888080987.png)

Now let's open this modifier blueprint! In the open blueprint, add this functionality.

![image](https://user-images.githubusercontent.com/33525453/185457807-3f01d302-78b6-4898-a1a8-feb4b60d1a36.png)

Now let's improve this functionality and make it so that this modifier is automatically deleted after a certain time. 

![image](https://user-images.githubusercontent.com/33525453/185458385-b318dd29-10ff-432e-b916-bbfa7c300e80.png)

![line](https://user-images.githubusercontent.com/33525453/185454906-be92595e-24cd-4ce1-88ff-5ba136711fd3.png)

Also, in the modifier blueprints, if you open `ClassDefaults`, you will see an array of `ModifierTags` in the `Details` panel. With these tags you can easily find modifiers and remove them.

![image](https://user-images.githubusercontent.com/33525453/185472850-5df221b1-bec7-4184-a428-5ae39d6d4f7a.png)

For example:

![image](https://user-images.githubusercontent.com/33525453/185473314-91cd2b16-755a-4107-9839-fb2961e3ae65.png)

![image](https://user-images.githubusercontent.com/33525453/185473528-2122ca84-5c34-45cc-950a-9009cdec85ef.png)

![line](https://user-images.githubusercontent.com/33525453/185454906-be92595e-24cd-4ce1-88ff-5ba136711fd3.png)

Now you can add modifiers and remove them. To add a modifier you have to call functions from the XStatsComponent.

![image](https://user-images.githubusercontent.com/33525453/185493894-7fad1291-2ac6-4326-9239-ba76ce4babfd.png)

![line](https://user-images.githubusercontent.com/33525453/185454906-be92595e-24cd-4ce1-88ff-5ba136711fd3.png)

If you are using multiplayer, you must create server-side modifiers. For example like this

![image](https://user-images.githubusercontent.com/33525453/185494179-e53b24fa-bd1f-4e2a-8f1b-2b5329d3f7c5.png)

![line](https://user-images.githubusercontent.com/33525453/185454906-be92595e-24cd-4ce1-88ff-5ba136711fd3.png)

To remove modifiers, use these functions.

![image](https://user-images.githubusercontent.com/33525453/185494508-0a6ef94b-9644-4560-bbb6-4bada97f76f8.png)

For example, in multiplayer it would look like this:

![image](https://user-images.githubusercontent.com/33525453/185494634-c6024131-ae28-4893-a85d-bcdfceb30715.png)

![line](https://user-images.githubusercontent.com/33525453/185454906-be92595e-24cd-4ce1-88ff-5ba136711fd3.png)

You can find a complete list of functions here:

![image](https://user-images.githubusercontent.com/33525453/185494814-5f8a94bf-4a17-42ee-ae14-bb8634f01e5f.png)

![line](https://user-images.githubusercontent.com/33525453/185454906-be92595e-24cd-4ce1-88ff-5ba136711fd3.png)

