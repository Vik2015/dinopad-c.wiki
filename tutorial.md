I've written this library for Logitech Wireless GamePad F710, but it should (hopefully) work with any controller which supports DInput mode.

## Button X

Creating your own driver (_handler_) is pretty easy. You should include `dinopad.h`, bind some events to functions and then call `gamepad_mainloop(DEV_LOC)`, where `DEV_LOC` is the location of the joystick device (use `JS0` for default). Here is a small example:

```c
#include <stdio.h>
#include "dinopad.h"

void button_x(int state, int value2) {
    printf("Button X: %i\n", state);
}

int main() {
    gamepad_bind(EVT_BUTTON_X, button_x);
    gamepad_mainloop(JS0);
}
```

And yey! You can now compile the program and run it:
```bash
$ gcc -o driver driver.c dinopad.c
$ ./driver
# You press button X
Button X: 1
# You release button X
Button X: 0
```
Pressing CTRL+C will terminate the program.

## Joystick movement
Pretty easy too! Just bind the correct events:
```c
#include <stdio.h>
#include "dinopad.h"

void j1_vert(int unknown, int push) {
    printf("J1 VERT: %i\n", push);
}

int main() {
    gamepad_bind(EVT_J1_VERT, j1_vert);
    gamepad_mainloop(JS0);
}
```
**_Note_: I don't really know what is `int unknown` (aka action string's byte #5 [#4 if you start counting with #0]) used for here, guessing it is some sort of acceleration? If anybody knows, please send me a PM :)**

Now if you compile and run it:
```bash
$ gcc -o driver driver.c dinopad.c
$ ./driver
# Moving left joystick UP VERTICALLY
J1 VERT: 254
<skipped>
J1 VERT: 128
# Moving left joystick DOWN VERTICALLY
J1 VERT: 1
<skipped>
J1 VERT: 127
```
I will add a function later, which will automatically convert them to -100 -> +100 but for now you'll have to convert them yourself :)

I hope I've explained enough stuff here. If you have any problems/questions - PM me or post an issue here. Also, if this project was useful for someone, I'd really like to know. Thanks for reading :)