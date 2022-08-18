To get information about changes in statistics or modifiers, you need delegates (dispatchers).

The `XStatsComponent` has two delegates:

1. OnStatsChanged - Called when the value of the statistic changes. Called both on the server side and on the client side.

![image](https://user-images.githubusercontent.com/33525453/185495763-40baf0bf-7ec2-4527-8492-df847414c181.png)

2. OnXStatsModifiersUpdated - Called when modifiers are created or deleted. Called both on the server side and on the client side.

![image](https://user-images.githubusercontent.com/33525453/185496153-52493d7a-f5e1-4c13-b1aa-01bc358c26cb.png)
