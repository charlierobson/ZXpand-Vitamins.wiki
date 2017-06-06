# ZXpand+

The ZXpand+ is an all-in-one expansion solution for Sinclair ZX81 computers and some clones. It provides the following features:

* 32K of static RAM with software configurable mapping.
* SD/MMC card storage with transparent LOAD/SAVE integration.
* New support commands in an overlay ROM for instant availability.
* Support for all common software based high resolution systems.
* A reset button to save wear on the power jack connection.
* AY/Yamaha sound chip
* Joystick and serial I/O via extension connector
* Firmware update via SD card.

___
## COMPATIBILITY

The ZXpand will work with all standard Sinclair ZX81 and TS/1000 Computers.  However, it is quite common to come across ZX81s which have been modified in some way and so it cannot be guaranteed that the ZXpand will work in all circumstances. It is usually possible to find a solution though.

Some hi-resolution programs require additional modifications to the ZX81 in order to work. These will usually be identified as requiring ‘CHR$128’ or ‘UDG’ add-ons. These schemes cannot be easily implemented due to the way the ZX81 video generation works.

___
## WHAT DO I NEED

The ZXpand comes ready to switch on and go. However, you will need a standard SD card to be able to store files.

___
## GETTING STARTED

Format an SD card - you can use any of the standard FAT format types: 12, 16 and 32 are supported. For Mac users, download the [SD Association formatter](https://www.sdcard.org/downloads/formatter_4/).

Once formatted, you can save some ZX81 programs to it. These are widely available around the internet. They typically have the extension ‘.P’.  If you come across files with the .81 extension, these should be renamed – the formats are identical.

Because of program space restrictions in the firmware long filenames are not supported. Filenames should use a maximum of 8 characters, followed by the extension, A.K.A DOS short name standard.

You may want to organise your files on the card by creating directories, again using a maximum of 8 characters maximum in the name, and putting a few files in each. The ZX81 was never designed to make use of a file system and this should make finding the file you want much easier.

Connect the ZXpand to your computer, insert the SD card and switch on.

Enter the command:  
```
LOAD “MAZOGS”
```

This will load (for example) the file MAZOGS.P. It is not normally necessary to add the .P extension, it is assumed.

Once you have explored the joy of the 3D Monster Maze or the fields of the Fungaloids then kindly proceed to the command reference to see what else there is to play with!

___
## COMMAND REFERENCE

The built-in commands relating to the ZX printer have been replaced with those required to usefully operate the ZXpand interface. For example the CAT command replaces COPY - therefore to get CAT, you press the Z key in K mode.  

If your program needs access to one of the original commands then you will need to disable the ZXpand's overlay ROM at LOAD time or by using the appropriate configuration option. More on that later.

___
### CONFIG
```
CONFIG
CONFIG "x"
CONFIG "x=y"
```
_Press shift-G in K mode – replaces ‘LLIST’ command_

The CONFIG command is used to configure the ZXpand interface and how the ZX81 works with it. As the working of some programs and commands is affected by how the interface is set up, this will be dealt with first.

Parameters to the command and their effects are:

| Parameter | Function |
| --------- |----------|
| "V" | Displays the interface's firmware version string |
| "R=nnnnn" | Sets RAMTOP to the specified decimal value nnnnn and executes NEW. |
| “M=L” | Sets the 'Low' RAM mapping, 8-40K. See notes below. |
| “M=H” | Sets the 'High' RAM mapping, 16-48K. See notes below. |
| "M" | Displays the RAM mapping configuration, one of 8-40K or 16-48K. |
| "X" | Disables the overlay ROM until next reset. |
| "C=xx" | Sets the configuration byte's value, where xx is a 2 digit hexadecimal value, See notes below. |
| "C" | Displays the configuration byte's value as a 2 digit hexadecimal value. See notes below. |

#### Notes:  
The RAM address mapping set by CONFIG-M is preserved in the interface's EEPROM until it is next changed or a factory reset is performed. Some hi-res programs expect RAM in the 8-16K area. These are usually identified as using the ‘WRX’ scheme. Most 32K programs expect a continuous memory block from 16-48K.

Configuration bits are used to specify certain operating modes of the ZX81. The bits are combined into the configuration byte. 

Bit 7 controls whether shift enables or disables auto-booting of a program called MENU.P. When the bit is set then shift is required. This is default behaviour. Clearing bit 7 will auto-boot unless shift is held. This mode can be very useful for exhibitions or power station control type applications.

If MENU.P is not found, error 9 will be issued. 

Bit 6 controls the behaviour of space/break during program execution. With bit 6 set, behaviour is as normal. With bit 6 clear, you must press shift & space in order to break into the running BASIC code.

___
### CAT
```
CAT
CAT ""
CAT "directory"
CAT ">directory"
CAT "+directory"
```
_Press Z in K mode - replaces ‘COPY’ command_

 It is sometimes useful to know what files are available on the card. The CAT command will do this. It can also be used for directory navigation.

The CAT command without a parameter or an empty string will list the content of the current working directory (CWD).  To list the content of directories relative to this then you must specify the path as you might for a DOS based system.

 Directories are identified by a following forward slash. 

For example:
```
CAT ""
```
... might display:
```
GAMES/
UTILITY/
MYPROG.P       11K
```
Subsequently typing:
```
CAT "GAMES"
```
... might then display:
```
../
MAZOGS.P       15K
3DMONST.P      13K
```
To change the CWD you prefix the directory name with ‘>’. This implies ‘going to’ the directory.
```
CAT “>GAMES”
```
Having changed working directory then issuing one of the following commands:
```
CAT
CAT ""
```
... might show:
```
../
MAZOGS.P
3DMONST.P
```
... and from there:
```
CAT "../UTILITY"
```
... would show the content of the folder but not change to it.

There is support for wildcards when CATting files. Wildcard operators are similar to those used in DOS.

‘*’ will match with any sequence of characters  
‘?’ will match with a single character.
```
CAT “ST*”
```
... will show all files beginning with ‘ST’.  
```
CAT “S?T*”
```
... will show all files having S & T as the 1st and 3rd characters.

Wild cards may be used in conjunction with directory specifications.
```
CAT “../GAMES/S/STAR*”
```
... will show all the star-based games in the sub-folder specified.

To create a folder in the CWD you would issue the command:
```
CAT “+dirname”
```

Simple!

___
### LOAD
```
LOAD
LOAD "filename"
LOAD "filename;X"
LOAD "filename;address"
LOAD ""
```

 LOAD will take data from the file with the specified name on the card and place it in memory. The basic LOAD command will work just as you expect. Specifying an empty name will invoke the tape loader as normal to allow you to load a program from cassette.

 Some programs may require access to the printer routines (including commands such as LPRINT) or character table in ROM. These are unavailable when ZXpand is operating, so its overlay ROM must be temporarily disabled. Use the following command in this case:
```
LOAD "filename;X" 
```
Once the program is loaded full access to the internal system ROM is given. The overlay ROM remains disabled until the current session is ended with a hard reset (press and hold) or power cycle.

 To put data into specific locations in memory you can use the following form: 
```
LOAD "filename;nnnnn"
```
... where nnnnn represents a decimal number specifying the target address.

Folders other than the CWD can be specified.
```
LOAD "../GAMES/MAZOGS"
```

___
### SAVE
```
SAVE "filename"
SAVE "filename;ssss,llll"
SAVE "+…"
SAVE ">..."
```

 SAVE writes data to the specified file on the card. As with the LOAD command, the basic SAVE invocation will do as you expect. You will not be able to SAVE to cassette tape, unless you have explicitly disabled the overlay ROM with a CONFIG “X” command or used the LOAD "filename;X" form to load your program.

An alternate form of the command is used to save a specific memory location to the card, with a start address specified by ssss, and a length of llll bytes.
```
SAVE "filename;0,8192" 
```
This would, for example, save the content of the overlay ROM to the desired file.

Options exist to control how existing files are treated when SAVEing. Similar to the CAT command, the characters ‘>’ and ‘+’ modify the SAVE behaviour. 
```
SAVE “+filespec”
```
Prefixing any valid SAVE specification with ‘+’ will rename any existing file with the same name with a .BAK extension. If the backup file already exists, however, then an error will be generated.
```
SAVE “>filespec”
```
The ‘>’ prefix will unconditionally overwrite any existing file with the same name. 

___
### ZXPAND
```
ZXPAND "verb"
ZXPAND "verb arg arg ..."
ZXPAND "verb noun"
ZXPAND "verb noun arg arg ..."
```
_Press shift-S in K mode – replaces ‘LPRINT’ command_

__This command is intended to provide a more expressive way of interacting with ZXpand+. It is very early in the development of this command and so changes will occur.__

The arguments are typically a combination of verb, noun and argument. Verbs and nouns are identified by at least 3 characters and may be abbreviated as such. Typically the verb describes a desired action, and the noun specifies the target of the action. Verbs are:

* OPE[N]
* PUT
* GET
* CLO[SE]
* DEL[ETE]
* REN[AME]


|Verb|Noun|Args|Note|
|----|----|----|----|
| DEL[ETE] | | path | See extended note below. |
| REN[AME] | | path1 path2 | See extended note below. |
| OPE[N] | SER[IAL] | | Opens the serial device for IO at at 38400,8,n,1. |
| PUT | SER[IAL] | text | Puts the supplied text to the serial port. |
| PUT | SER[IAL] | *nnnnn lll | Puts lll bytes of data from memory address nnnnn to the serial port. |
| CLO[SE] | SER[IAL] |  | Closes off the serial port. |

#### Notes:  
Unlike LOAD and SAVE, the .P extension is not assumed for DELete or RENaming. This is by design and is intended to provide a small amount of extra security.

#### Examples:

Write the data in A$ to the serial port:
```
10 INPUT A$
20 ZXPAND "OPE SER"
30 ZXPAND "PUT SER " + A$
40 ZXPAND "CLO SER"
```
Write 100 bytes of data from memory to the serial port:
```
10 LOAD "MYDATA;30000"
20 ZXPAND "OPE SER"
30 ZXPAND "PUT SER *30000 100"
40 ZXPAND "CLO SER"
```

___
## THE RESET BUTTON

The reset button has different effects depending upon how it is pressed. The three available reset types are:

* SOFT RESET
   A short tap will reset the ZX81 only. The green LED will flash.
* HARD RESET
   A longer press, approximately 1.5 seconds, will reset the ZX81 and the interface controller. The green and red LEDs will flash. 
* FACTORY RESET
   A 5+ second press of the button will restore the content of the EEPROM to its factory default. The red LED will blink.

___
## FIRMWARE UPDATES

Interface firmware updates are performed via the SD card boot loader. The firmware's binary image should be copied to a freshly formatted card. This is then inserted and the interface rebooted by executing a hard reset or power cycle. The yellow LED will come on and the green will flash. When the firmware has updated then the ZX81 will be reset.

The firmware revision is displayed at power-on.

The ZXpand+ contains some programmable logic in the form of a CPLD and this can also be updated in-place. Should the need arise then a file should placed on the SD card and the device rebooted. Because the main firmware is in charge of this process, rather than the space-limited bootloader, then the restrictions outlined above are not relevant.

To determine which revision of overlay ROM you have, type 
```
PRINT PEEK 7679 / 10
```
This will yield a version something like ‘7.1’. Although not planned at this time it may become necessary to update the ROM. This should be easier than with the classic ZXpand as the code is stored in an EEPROM. It is not possible to update the code in place, however, as the chip does not support this. An external programmer is required but no eraser is necessary. If an update is desired then the chip can be returned to base for reprogramming or a new chip supplied for a minimum cost.

___
## SOUND HARDWARE

The on-board AY/YM chip is addressed using the same port number pairs as the de-facto standard ZON-X interface, namely $CF & $0F or $DF & $1F. Unlike ZON-X, however, these port addresses are fully decoded. 

$CF/$DF are the register number latches,  
$0F/$1F are the data latches

Turbo-AY is possible with the addition of an inexpensive circuit board and additional AY/YM chip.

Information relating to the programming of this chip is beyond the scope of this document. Many online resources are available however, not least [the ZON-X manual](https://k1.spdns.de/Vintage/Sinclair/82/Peripherals/Bi-Pak%20ZON%20X%20Sound%20Module/ZON%20X%20Manual/) which contains much relevant information.

___
## ROM FUNCTION ENTRY VECTORS

In order to maintain compatibility across version revisions a number of fixed address 'entry vectors' exist in the ROM. These are primarily used for low level access to ZXpand functionality by machine code programmers, but some may be of use to BASIC programmers too.

| Symbolic name | Address (decimal) | Address (hex) | Arguments | Notes |
|--|:--:|:--:|--|--|
| api_zxpandcmd | 8178 | $1ff2 | | |
| api_streamread | 8180 | $1ff4 | | |
| api_responder | 8182 | $1ff6 | | Waits until the previously started command has finished executing, A = error code |
| api_fileop | 8184 | $1ff8 | DE = filename pointer, A = mode | mode $00: load, $7F: delete, $FF: save |
| api_sendstring | 8186 | $1ffa | DE = high bit terminated string | |
| api_xfer | 8188 | $1ffc | DE = memory to xfer, L = len, A = mode | mode = $00: read, $01: write |
| api_rdjoy | 8190 | $1ffe | | Returns the raw joystick bit field in A, BC |

___
## ERROR CODES

The interface can report the following errors. They are shown in inverse video to distinguish them from standard system report codes.

|Code|Meaning|
|--|--|
|1| Disk error - the card file system is unreadable. This is fatal. |
|2| Internal error - the card file system structures are inconsistent. Reset should fix this. |
|3| Not ready - the card is not responding or no card is present. |
|4| File not found - no such file exists. |
|5| No path - no such directory exists. |
|6| Invalid name - the specified name contains illegal characters. |
|7| File is read only - an attempt has been made to open a read-only file for writing. |
|8| File exists - an attempt was made to open a file for writing but the name is already used. |
|9| Auto-boot menu not found - menu.p was not found. |
|D| No file system - card is not formatted or is damaged. |
|F| Timeout - a times operation took too long to complete. |


