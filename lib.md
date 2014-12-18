The library itself is very simple - just a couple of functions.

Here is a table of all functions/global variables and info on them.

| Item                                     | Description                                                                                        |
|------------------------------------------|----------------------------------------------------------------------------------------------------|
| gamepad_die(char* msg)                   | Exit with an error message.                                                                        |
| gamepad_bind(int evt, (*func)(int, int)) | Bind an event to a function.                                                                       |
| gamepad_unbind(int evt)                  | Unbind an event.                                                                                   |
| gamepad_mainloop(char* fn)               | Start the main (listen) loop. **fn** is the location of the joystick device (use JS0 for default). |
| EVT_*                                    | An event to which a function can be bound.                                                         |
| JS0                                      | Default location of the gamepad device (/dev/input/js0).                                           |
