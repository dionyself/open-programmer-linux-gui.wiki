## Welcome to the open-programmer-linux-gui wiki!

### GTK graphical interface for Windows and Linux.
OPGUI uses the GTK libraries so under Windows it's necessary to install the GTK Runtime Environment.
A screenshot of Opgui:
screenshot

A quick guide: buttons to read, write, load and save files are on the toolbar.
The "Data" tab shows what the programmer is doing.

On the "Device" tab it's possible to choose the device and modify some programming options, such as writing ID and calibration words, using the eeprom etc.; only settings compatible with the current device are considered.
Under "Options" are various general settings: USB connection, errors, log file, expansion boards; using the "Hardware Test" function and a voltmeter is possible to check that the circuit is working.

The "I2C/SPI" tab is useful for communicating with generic I2C and SPI devices; in case of I2C it's always necessary to specify the control byte (and address, if not zero); RW bit is handled automatically.
For example, to write manually 3 bytes on a 24xx16 at address 64 write: A0 40 1 2 3
From version 0.7.10 it is included an ICD debugger, working more or less like pdb; in addition it supports coff files.

The "I/O" tab allows to control individual I/O lines and the power supplies.
Under "Utility" there are functions to convert a single hex line to data and vice versa.
There is no installer since there aren't any libraries and the executable is very small.
The program accepts hex8 and hex32 files, and also binary files in case of serial memories.
Supported languages are currently English and Italian; to add other languages it's necessary to generate the languages.rc file (-langfile option) and to modify it; the language id is before the respective strings, enclosed in square brackets [].

The language is chosen at startup by matching the system language (it can also be forced with -lang).
To enable access to the programmer under Linux see chapter Command line interface.
You can find more info on the OpenProg and Opgui user's guide or in the source code guide.

To compile the program from source (optional) you need to install the GTK libraries, GCC and the maketools (MinGW/MSYS in Windows); then write:
`> make`
To install it under Linux(if you wish):
`> make install`

Download the compiled program ... or the sources.