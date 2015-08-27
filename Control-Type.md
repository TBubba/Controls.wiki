#Control Type#
Control Types are (somewhat arbitrary) groups of controls. The reason for grouping controls is because a lot of them share control code values.

###Types###
All control types are defined in the global enum ```C_TYPE```.

| Type Name       | CCP\* | id  | Description  |  
| :-------------- | :------------------ | --: | :----------- |  
| Keyboard        | ```vk_```           |   0 | Almost every keyboard key |  
| Keyboard_direct | ```vk_```           |   1 | Keyboard keys without pressed/released  |  
| Mouse           | ```mb_```           |   2 | All mouse buttons |  
| Mouse_wheel     | ```mw_```           |   3 | Mouse wheel scrolling |  
___\*CCP___ _= Control Code Prefix_

More types might come soon. Joysticks maybe?