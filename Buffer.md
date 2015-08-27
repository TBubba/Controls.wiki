#Buffer#
The Buffer stores and updates the state of some controls. Currently it only keeps/updates "keyboard_direct only" and "mousewheel" controls (since GameMaker doesn't have support for check_pressed/released for those).

###Attributes###
The buffer is mostly working under the hood, the only interaction the user should have is calling the ```controls_buffer_update()``` function. However, the buffer stores the state of it's chosen controls in global variables named "controls_buffer_" followed by the control code of said control. For example, the state of control "vk_lshift" is stored in "controls_buffer_vk_lshift".

###Functions###
```controls_buffer_update() // Updates the buffer```  
**Note:** This function is recommended to be called once at the beginning of every step (or at least before checking any controls).

###Keep in mind###
Controls without official support for pressed and released <ins>can not</ins> be pressed and released at the same time. This is currently the case for all controls in the buffer.