#Control Binding#
Control Bindings are what stores *control bindings* (keyboard key, mouse button etc.). These are essentially *key bindings*, but since they are not restricted to keys I chose to call them something else.

###Attributes###
The attributes of each control binding is split up into multiple (global) ds_lists. They are all named "controls_cb_" followed by the attribute name. For example, the attribute "name" is stored in "controls_cb_name".

| Attribute Name | Data Type | Description  |
| :------------- |:--------- | :----------- |
| name           | string    | Set and used by the user only. Makes handling ControlBinings a lot nicer. |
| control        | integer   | ID of control (button, key etc.) used. What control it is depends on the control type. |
| type           | integer   | ID of the control type used. This usually refers to a device (keyboard/mouse) but some devices has multiple control types. |

They also have a unique id each (which is their list index). This is not a reliable way to track them though, since it might change whenever another binding is removed or inserted.

###Functions###
```controls_create(name, control) -> id // Creates a control binding and returns it's id (or index)```

```controls_check(id) -> down // If control binding with given id is held down (and returns the result)```

```controls_check_name(name) -> down // If control binding with given name is held down```

```controls_check_pressed(id) -> pressed // If control binding with given id is pressed```

```controls_check_pressed_name(name) -> pressed // If control binding with given name is pressed```

```controls_check_released(id) -> released // If control binding with given id is released```

```controls_check_released_name(name) -> released // If control binding with given name is released```

```controls_find_id(name) -> id // Find control binding with given name and return it's id```

```controls_get_name(id) -> name // Get and return name of control binding with given id```

```controls_get_type(id) -> type // Get and return control type of control binding with given id```

```controls_get_control(id) -> control// Get and return control of control binding with given id```

```controls_get_control_name(id) -> name // Get and return name of control from control binding with given id```

```controls_set_name(id, name) // Set name of control binding with given id```

```controls_set_name(id, control) // Set control (and control type) of control binding with given id```