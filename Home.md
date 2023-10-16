### Introduction
The Tiger Learning Computer (TLC) was a "toy" computer that had an Apple IIe at its core.  Tiger manufacturing was and is famous for children's electronics, and in 1996, they engaged with Apple Computer, Inc. to license Apple IIe technology for a new computer they were interested in marketing.  The TLC was built and test-marketed in four cities prior to the 1996 Christmas season, but it was ultimately not quite ready for volume production.  Each existing example was largely hand-soldered with several jumper (bodge) wires throughout, so it's no wonder they couldn't get to their volume production targets yet.  There were problems with the keyboard; it has trouble with keypresses coming in too fast, making touch-typing all but impossible.  There are no working examples in the wild of working serial ports, which would normally be the de facto input-output mode of an Apple II computer without an external disk drive system.  And since it used solid-state cartridges in lieu of physical floppy disks, there is essentially no means of input or output to this system.  until now.

![Tiger Learning Computer, opened and showing its original software cartridges](https://github.com/david-schmidt/tlc-apple2/blob/main/doc/images/04TLCOpen2.jpg)

The TLC looks a little like an early Mac PowerBook, but the deceptive "lid" is really just storage for the cartridges and is not a screen as you might expect.

### The System

There is a UI that starts by default that was an early, proprietary windowing system that was little more than a program launcher.
It allowed you to change the COM port configuration (to no avail), view and launch cartridge software, copy files from one cartridge to another, which was really only meaningful when copying to the the only writeable cartridge - the RAM drive, and so on.  Importantly, it allowed you to launch into BASIC - which was the Apple IIe that underpinned the entire system.

The computer starts up with this splash screen, and plays a fanfare:  
![Tiger Learning Computer initial splash screen](https://github.com/david-schmidt/tlc-apple2/blob/main/doc/images/07BootPretty.png)

Once the desktop is displayed, a female voice says "Hello!  Please choose an activity."  The mouse pointer appears, and it's ready for use:  
![Tiger Learning Computer desktop](https://github.com/david-schmidt/tlc-apple2/blob/main/doc/images/08Desktop.png)

Even without a working mouse, you can still navigate among the icons and menu items with the arrow keys.  The highlighting is a little difficult to discern depending on the monitor you're looking at; the contrast isn't generally great and the composite signal can be quite washed out.

There are two hardware cartridge slots on the bottom of the TLC, one on each side.  Cartridges have ROM images of varying sizes; there's a RAM disk that is 256 blocks (128k), and the other five cartridges range in size from 280 blocks (the standard Apple II floppy size: 143k) to 512 blocks (256k) depending on how much space a program took up on disk.  Except for the RAM cartridge, they're all read-only so if you needed to write something with AppleWorks, you needed to also insert the RAM cartridge for your own storage.  The RAM cartridge is backed up by a button cell battery.
