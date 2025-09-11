<img width="628" height="50" alt="mcm_keycode" src="https://github.com/user-attachments/assets/6faf7c3c-c660-47b4-86d1-7f92842a0ebf" />

```gdscript
_config.set_value("Keycode", "testKeycode", {
	"name" = "Test Keycode",
	"tooltip" = "A test keycode",
	"default" = KEY_ALT,
	"value" = KEY_ALT
})
```
* Section - "Keycode"
* The Inputs action name will be the value name you set here for this example it would be `testKeycode`
* "name" - The friendly name of the value that will be displayed in the configuration menu.
* "tooltip" - A short description of the value that will be displayed when hovering over the name in the configuration menu.
* "default" - The default value that the player can revert back to in the configuration menu.
* "value" - The current value that is set.

An important note about Keycode's is that MCM will handle both registering it to the `InputMap` and updating the `InputMap` with any new values that the player sets. So as the author you will only ever need to set the value in the initial config file creation and just call `Input.is_action_just_pressed()` with whatever you named the value.

[Update next: Registering Your Mod With MCM >](https://github.com/DoinkOink/Mod-Configuration-Menu-Road-To-Vostok/wiki/Registering-Your-Mod-With-MCM)