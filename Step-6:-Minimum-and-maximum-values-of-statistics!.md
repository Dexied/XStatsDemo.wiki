To set a minimum or maximum value for a statistic, we need to create a variable with the prefix `Min` or `Max`. In `Step 2` we did this with the `Health` variable.

It would look something like this.

![image](https://user-images.githubusercontent.com/33525453/185496616-11e4b8d8-78d1-4c6f-a841-22a2eaca932f.png)

![line](https://user-images.githubusercontent.com/33525453/185496693-42648327-d25b-4fcc-a875-8c6d97660158.png)

If you don't create a variable with the `Min` prefix, the default is `0` as the minimum value. If you do not create a variable with the prefix `Max`, then the maximum value for the statistics will be the maximum number float.

![line](https://user-images.githubusercontent.com/33525453/185496693-42648327-d25b-4fcc-a875-8c6d97660158.png)

For example, in this case the `Health` value will be automatically clamped between `MinHealth` and `MaxHealth`

![image](https://user-images.githubusercontent.com/33525453/185497216-5cff2f4b-f438-423e-8959-9ff1db606300.png)

![line](https://user-images.githubusercontent.com/33525453/185496693-42648327-d25b-4fcc-a875-8c6d97660158.png)

You can also get minimum and maximum values like this:

![image](https://user-images.githubusercontent.com/33525453/185498080-9465341c-f5c0-4a38-bf80-66394152a1fc.png)
