With the help of `modifiers` you can manage the statistics, for example to change the `health` or `mana`. 

Modifiers are of two kinds: 

1. `XStatsModifier` - has two events, `PostActivate` and `PostDeactivate`. Used to create effects that are independent of time, such as when we want to increase the health level if the player enters a certain area and decrease the health level when the player leaves the area.
2. `XStatsModifierTickable` - has three events, `PostActivate`, `PostDeactivate` and `PostTick`. Used to create effects that are triggered depending on the time. For example, if we want to make a regeneration effect that will restore the player's health every second.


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

