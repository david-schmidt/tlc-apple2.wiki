The ROM for the system is essentially the same as the Enhanced IIe; some differences are noted by @inexorabletash:  
https://github.com/david-schmidt/tlc-apple2/issues/1#issue-1658966158

#### File contents

The TLC comes with a virtual disk available in slot 6, drive 1 as volume `/LTWIN`.  It's not physically removable, and if you insert two cartridges of your own, it gets disconnected.  This is the volume that is booted when the machine turns on.
The contents of it are as follows:

```
]catalog

/LTWIN

 NAME          TYPE  BLOCKS  MODIFIED         CREATED          ENDFILE SUBTYPE

 BASIC.SYSTEM   SYS      21   6-DEC-91 16:48   6-DEC-91 16:48    10240
 PRODOS         SYS      35   6-MAY-93 17:10   2-NOV-92 21:09    17128
 STARTUP        BAS       1  <NO DATE>        <NO DATE>            176
 KERLT101       BIN      50  11-JAN-96  9:18  11-JAN-96  9:18    24764 A=$1400

BLOCKS FREE:  14     BLOCKS USED:  114     TOTAL BLOCKS:  128
```

The `PRODOS` included is modified, probably with a substituted device driver for the cartridge ports and for shuffling the boot volume out of the way if two cartridges are present.  It won't boot as-is on an emulator.

#### STARTUP

Bootstrapping the TLC follows the normal Apple II boot sequence and loads up `PRODOS` and then runs the `STARTUP` Applesoft program from `/LTWIN`.
`STARTUP` looks like this:

```
]load startup
]list

 10  PRINT CHR$ (4);"BLOAD KERLT101" 
 20  CALL 5120
 30 A = PEEK (25)
 40  IF A=1THEN GOTO 10
 50  HOME
 60  VTAB 10: HTAB 10: PRINT "To return to Desktop,"
 70  VTAB 11: HTAB 11: PRINT "please type LTWIN"
 80  POKE (49304),0
 90  POKE (49326),1
 100  END
```

The command `LTWIN` is a command that Tiger inserted into the ProDOS external command list (clumsily) 
that basically reboots the system so that you end up back at the graphical interface.

#### KERLT101

The contents of `KERLT101` has been dumped and the beginnings of a [6502bench SourceGen](https://github.com/fadden/6502bench/releases) project are here:

  * [`KERLT101.bin`](https://github.com/david-schmidt/tlc-apple2/blob/master/file/KERLT101.bin) - Raw binary
  * [`KERLT101.bin.dis65`](https://github.com/david-schmidt/tlc-apple2/blob/master/file/KERLT101.bin.dis65) - SourceGen disassembly project
  * [`KERLT101.bin_cc65.lst`](https://github.com/david-schmidt/tlc-apple2/blob/master/file/KERLT101.bin_cc65.lst) - ca65 assembly output listing

Entry is at $1400 which immediately jumps over a data area and starts up for real at $171F.  There are clearly a lot of softswitches in the $C0xx space
that the TLC is using.  Figuring out what they do should be an interesting challenge.
