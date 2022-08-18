With the help of `modifiers` you can manage the statistics, for example to change the `health` or `mana`. 

Modifiers are of two kinds: 

1. `XStatsModifier` - has two events, `PostActivate` and `PostDeactivate`. Used to create effects that are independent of time, such as when we want to increase the health level if the player enters a certain area and decrease the health level when the player leaves the area.
2. `XStatsModifierTickable` - has three events, `PostActivate`, `PostDeactivate` and `PostTick`. Used to create effects that are triggered depending on the time. For example, if we want to make a regeneration effect that will restore the player's health every second.


![image](https://user-images.githubusercontent.com/33525453/185454887-51b3f467-176c-46ee-8081-641d3ee72443.png)

![line](https://user-images.githubusercontent.com/33525453/185454906-be92595e-24cd-4ce1-88ff-5ba136711fd3.png)

