<<<<<<< HEAD
Welcome to the sys80b-emu-rb wiki!!
=======
# Welcome to the sys80b-emu-rb wiki!

This software is part of a project for a replacement of the control board of some pinballs of 80s, namely the _**Gottlieb**_ Pinballs based on the **System 80/B** platform.

In that context, the development of easy-to-mount, versatile and cheap replacement boards, based on modern electronic ICs, has its appeal in the perspective of keeping alive the soul of such fascinating machines. 
Sys80b “EMU” PRB would be a nice, cheap replacement of the original Sys80b main board based on EMUlation approach. The main features of the EMU board should be:

* smaller footprint mainboard, based on a modern low-cost microprocessor prototypal board and other general purpose electronics
* original CPU, RAM, ROM, I/O and other original hardware components emulated by software
* ROM data supplied by a file on SD flash card

A notable feature of the SIM board would be the ability to run code of any original Gottileb PROM, i.e. could be placed in any of the Gottlieb pinball based on System 80/B platform. It should be enough to copy game-specific PROM code on a uSD card.

The most advanced Arduino board on the shelf at the time of the project birth was the **Arduino DUE**, with an ARM Cortex CPU @ 80 Mhz. Would it be able to execute the complex real-time C code for a full emulation of the original board ? There was no preliminary certainty the DUE has enough power to achieve the aimed result.

You can find the PCB board desing [here](https://easyeda.com/fabvolpi/Sys80b_EMU_PRB-n4EQqoJjh).

The software for Arduino DUE board has been written with Arduino IDE in C/C++ language and is composed by several modules for specific functions.

Modules are linked together as “header” files (with “.h” extension) which are called by the main C source file named sys80b.c . This is the only way I found to approach project software complexity creating several specific source files that are not only header files but are extentions with specific variables and functions definitions.
>>>>>>> origin/master
