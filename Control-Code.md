#Control Code#
Control Codes are global constant variables, each represents a unique control. But since controls share ids, they have been separated into different groups (control types). This means that it is impossible to determine a control with a control code value alone. Therefore you more often than not use the name of the control code than the value itself, since the name can be used to determine both the control type and value.

##Syntax##
Every control code, except for Unicode characters (those that require ```ord()```), consists of two component. The first represents the control type (multiple control types can share this). The second component represents a control of that control type.

There are currently 3 types of the first component.
* ```vk_``` Virtual Keyboard
* ```mb_``` Mouse Button
* ```mw_``` Mouse Wheel *(new)*

##Values##
Since this extension uses the inbuilt input detection, there is little point in wrapping or recreating constants for each key. Therefore [```vk_```](http://docs.yoyogames.com/source/dadiospice/002_reference/mouse,%20keyboard%20and%20other%20controls/keyboard%20input/index.html) and [```mb_```](http://docs.yoyogames.com/source/dadiospice/002_reference/mouse,%20keyboard%20and%20other%20controls/mouse%20input/index.html) will be used here as well.

###Mouse Button###
| Control Code      | Value | Description  |
| :---------------- |-----: | :----------- |
| ```mb_any```      | -1 |   |
| ```mb_none```     | 0 |   |
| ```mb_left```     | 1 |   |
| ```mb_right```    | 2 |   |
| ```mb_middle```   | 3 |   |

###Mouse Wheel###
| Control Code      | Value | Description  |
| :---------------- |-----: | :----------- |
| ```mw_up```       | 0 |   |
| ```mw_down```     | 1 |   |

###Keyboard###
| Control Code      | Value | Description  |
| :---------------- |-----: | :----------- |
| ```coming_soon``` | 0 |  Every single ```vk_```. Even the keyboard_direct only ones. |

##Name vs Value##
```vk_space == 32```

```"vk_space" != 32```

```"vk_space" != vk_space```