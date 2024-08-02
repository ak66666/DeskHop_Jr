# Deskhop Jr.
A remix of Hrvoje Čavrak's original Deskhop (https://github.com/hrvach/deskhop).

The idea was to have a have a device which could be ordered fully assembled (at least the PCB part) and not requiring a case.
While it works just fine it is not good financially, the part installation fee makes it too expensive for small batches.

Side LED use different colors - green for side A (right) and red for side B (left).
I decided to create a spacer between the PCB, to protect the internal components, even though it blocks access to the reset buttons.

For the firmware I use a fork of the dev branch in which I added rudimentary support of QMK mouse keys and touchpad (https://github.com/ak66666/deskhop/tree/rc_ak66666).
The original firmware also works.

![Parts and fully assembled unit](https://github.com/ak66666/DeskHopRP2040/blob/main/Photos/Parts%20and%20Assembled.jpg)
![Assembled unit shown from a side](https://github.com/ak66666/DeskHopRP2040/blob/main/Photos/Assembled%20Side%20View.jpg)
![Front (connector) side](https://github.com/ak66666/DeskHopRP2040/blob/main/Photos/Assembled%20Front%20End.jpg)
![Back side](https://github.com/ak66666/DeskHopRP2040/blob/main/Photos/Assembled%20Back%20Side.jpg)
