SYSTEM.CNF is a small plain-text configuration file placed in the root of the game and tells the PS2 how to start the game. It is not a binary or executable itself but a human-readable manifest that points the system to the real program to load and supplies a few simple metadata and boot parameters. You will find it at the top level alongside other key files and folders.

The primary role of SYSTEM.CNF is to instruct the loader which file to execute. The most important entry is the BOOT2 line, which gives a path to the executable. When the game begins its boot sequence this file is first and the BOOT2 directive is followed to load the game’s main program into memory.

Typical SYSTEM.CNF lines are simple key = value pairs. These are BOOT2, VER and VMODE.  Each meaningful instruction is expressed on a separate line using a recognizable keyword.

The BOOT2 entry will use the executable name which is SLUS_213.00. 

The VER field is meant for the game's version. The VMODE field is meant to indicate if it is PAL or NTSC.

Because SYSTEM.CNF is just text, changing the BOOT2 line is a straightforward way to point the game to a different executable. 



In short, SYSTEM.CNF is a concise but essential file that directs how the game boots. It contains the BOOT2 entry that names the program to run, a VER for version, and VMODE.
