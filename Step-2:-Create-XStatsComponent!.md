Let's create a new blueprint from the XStatsComponent. In this component we will add our attributes.

![image](https://user-images.githubusercontent.com/33525453/185365597-9d8db638-a953-418c-8bd3-f938390707de.png)

![image](https://user-images.githubusercontent.com/33525453/185365884-faf2f454-25c6-40da-9371-aae19d7de8ab.png)

I will name it **BP_XStatsComponent**

![image](https://user-images.githubusercontent.com/33525453/185366009-40283fa9-d011-4526-a849-a98530db3d7d.png)

![line](https://user-images.githubusercontent.com/33525453/185366292-4bbfb8f6-8fa1-4bc5-8203-572e5fa60e8f.png)

Now let's open `BP_XStatsComponent` and add a `Health` variable to it, which will be of the `float` type! Let's also add the `MinHealth` and `MaxHealth` variables!

![image](https://user-images.githubusercontent.com/33525453/185366682-81c4ff74-909b-41f2-8375-7e859dc5ab5d.png)

![line](https://user-images.githubusercontent.com/33525453/185366292-4bbfb8f6-8fa1-4bc5-8203-572e5fa60e8f.png)

Let's make the `Health` variable replicable by selecting `RepNotify` in the `Details` panel on the right

![image](https://user-images.githubusercontent.com/33525453/185366974-e53bd36c-a683-475e-a1c3-2390553f5bb9.png)

***

After that we will have the `OnRep_Health` function, open it and add `OnStatsChanged` there!

**In version 5.8 and above, you must call the CallOnStatsChanged function instead of the OnStatsChanged delegate.**
THIS IS IMPORTANT, as this function will automatically call the OnStatsChanged delegate in the game thread!

<img width="740" height="432" alt="image" src="https://github.com/user-attachments/assets/e8f83889-2331-4e70-9d1b-4a0a45e906f3" />


*
**In VERSIONS 5.5-5.7 you can use a simple delegate!**
![image](https://user-images.githubusercontent.com/33525453/185367372-6315890d-58b9-4d46-8fd4-9958adf02290.png)

![image](https://user-images.githubusercontent.com/33525453/185367612-2ae3ccbd-3ce7-4e8d-b440-a19bf10d9a85.png)



***

Now let's set the default values.

`Health` will be set to `100`.

Let's set `MinHealth` to `0`.

Let's set `MaxHealth` to `200`.

![line](https://user-images.githubusercontent.com/33525453/185366292-4bbfb8f6-8fa1-4bc5-8203-572e5fa60e8f.png)

Now compile and save this blueprint!

![image](https://user-images.githubusercontent.com/33525453/185368377-5051deef-9f99-4cda-8eb2-927c85a2e7b3.png)

![line](https://user-images.githubusercontent.com/33525453/185366292-4bbfb8f6-8fa1-4bc5-8203-572e5fa60e8f.png)
