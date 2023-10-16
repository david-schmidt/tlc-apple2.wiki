This page is a personal journal of my particular quests with the TLC.
As a bit of background, this wiki author, [@david-schmidt](https://github.com/david-schmidt), is also the author of the Apple II data transfer program known as [ADTPro](https://adtpro.com).
A goal of mine has always been to be sure ADTPro can run on any Apple II-like hardware out there.  That has led me to personally collect approximately one of everything that fits that description.  One of the first times I veered off that path was getting a hold of an Apple ///, which has a built-in serial port... perfect for serial communications ADTPro was known for.  And while there are a lot of similarities with the Apple II line, the underlying operating system and memory management (SOS vs. ProDOS) required reworking a number of things.  Not the least of which was the method of bootstrapping without floppy disks - which will come into play with the TLC many years later.

So that leads us to the TLC.  Somewhere along the line I learned about this little marvel, and noticed that it too had a serial port.  So naturally I wanted to run ADTPro on it so that we could inspect the disk volumes it knew about and transfer software onto and off of it.  So I set up my eBay email alert and waited.  And waited.  I think it was about 4 years; finally, August 31, 2010, it arrived:  
https://groups.google.com/g/comp.sys.apple2/c/BbyaD_si-Zs/m/8JMhj3Ul3WQJ  
>  ...the serial port should be the male DE9 on the back, and is wired to need a
null modem in order to talk to another DTE (like a typical computer on
the other end of a USB/RS-232 dongle). So far, no luck - PR/IN#2
isn't doing anything like I expect. The cursor changes a bit, but it
doesn't take Ctrl-A commands...

And so the problem with the serial port was immediately apparent.  I've never heard of anyone successfully communicating with a TLC before or after.  It was the equivalent of being both deaf and mute, or so I thought.  It of course wasn't really, but it took a _long_ time for some things to dawn on me.

More years passed.  Every once in a while someone would come around and ask a question about it, and it'd pique my interest - and I'd pull it off the shelf again in all its enigmatic glory and try some more things.  This one time, it finally hit me: it has sound.  And I know how to encode data with sound.  Here's exactly when that lightning bolt hit, just about 10 years later... June 3, 2020:  
https://groups.google.com/g/comp.sys.apple2/c/NxWOfrzaRvo/m/6Trx2nqRAAAJ

#### Steal all teh Cassette ROM

In the dark ages, when dinosaurs roamed the Earth, there was cassette tape.
As an analog-digital storage medium.  It was slow, crappy, error-prone, and all
that - but it at least worked.
Early Apple II specimens came with this audio interface built-in - the original Apple ][,
all the way through to the last Apple IIe.
But the audio jacks and attendant ROM code was missing from the IIgs, the IIc, and the IIc+.
And the TLC.

Handily enough, the early ROM code is quite tidy and compact; this is before the days of the crazy
gymnastics of the IIe and beyond that moved Heaven and Earth to keep the entry points constant
(because programmers are bad, and used them literally).  The angle of attack:
 * Copy out just enough Apple II ROM code to do the moral equivalent of the monitor's save memory to tape command (i.e. `*300.400W`)
 * Change cassette output (`$C020`) to speaker output (`$C030`)
 * Assemble and get a raw hex dump of that code
 * Type that code into the TLC's RAM and run it, dumping all non-banked ROM (`$C100-$FFFF`)
 * Capture the audio on a modern computer (make sure it's not compressed - we need the zero crossings)
 * Run that audio through CiderPress, which knows how to take tape audio and reconstruct data from it
 * ???
 * Profit

The motivating factor for this foray was to see what system ROMs looked like... in pursuit of figuring out if there was SSC firmware in slot 2.  And there is.  RS-232 isn't coming out of the "serial" port, though.  While it's not TTL-level, I now know what that actually means and how to deal with it.  But in order to learn that, I needed to learn this next thing.

#### Wait, It Has a Joystick Port

One of my periodic questioners came by "recently" and asked about the boot sequence of the TLC.  I hadn't really looked at the software side of things (i.e. what was written on the boot volume and how that worked) so once again, my interest was piqued - and off the shelf the little TLC came.  I booted the thing up, got to the BASIC window and poked around in the ProDOS global page to see what it was thinking about when it was booting, and [wrote that stuff down](https://github.com/david-schmidt/tlc-apple2/wiki/Firmware,-Operating-System#startup) for my friend.  I got to thinking, it's got a joystick port - maybe I can simulate waggling the stick as data input.  That seemed to be kind of messy, so I abandoned that and went straight for what Woz always planned for us: the pushbuttons.

The Apple II computers with 16-pin joystick ports have glorious input and output opportunities, and plenty of early networking options existed for those.  Annunciators and pushbuttons could be harnessed for 2-way traffic.  But... along came the IIe (and IIc, etc.) and they hobbled the joystick port to the sad 9-pin thing it is now and stripped all the annunciators off.  But it still has pushbutton input, and that's what I needed... input.  Could I [bit-bang](https://en.wikipedia.org/wiki/Bit_banging) that and receive serial data?  Why, yes!  It turns out I can.

So off I went to learn the exact meaning of bits per second, baud, bit time, start/stop bits, and all that stuff that serial hardware masks for us.  I mean, you have to know `9600,8,n,1`, but if *you* are the hardware interface... you need to know down to the millisecond exactly what needs to happen and when.  I'm not new to cycle counting, so the [joystick bitbanger](https://github.com/david-schmidt/tlc-apple2/blob/main/src/bitbangr.asm) was born.
It was functional (i.e. it actually worked) but it was chonky.  My assembly skills are akin to my woodworking skills: I can make things that work and are perfectly functional, but they are not artful.
The thing about our bootstrap loader is that some poor soul has to sit in front of the awful TLC keyboard and punch this thing in.  So compactness is of the essence.
I put out a call to help [code-golf](https://en.wikipedia.org/wiki/Code_golf) my baroque bootstrap loader to something smaller, more streamlined, and even more functional.  The Apple II community did not disappoint.  Experts such as Kent Dickey (of KEGS fame) and Peter Ferrie (of _everything 6502_ fame) gave me more help than I could consume.  I was like a firehose.  But in a good way.

#### TTL vs. RS-232

I do software, not hardware.  I mean, I can do "hardware" with an Arduino - but that's still basically software.  So in order to get this thing really off the ground, I had to ask some pretty naïve questions from some very forgiving hardware people.  Just so you don't have to ask: RS-232 looks a lot like TTL.  Except RS-232 swings between -12v and 12v to encode bits, and TTL swings between 0v and 5v.  Oh, and they're opposite polarities from each other.  Because reasons, that's why.  The pushbutton input on the Apple (and TLC) is looking for TTL-level signals.  So I can't just plug my serial adapter to it and hope for the best.  I needed what's called a level shifter.  It does just what its name implies... it takes RS-232 and makes it into TTL.  And back again.  I can't use the return trip (no annunciators, remember) but I can still use it to receive on the TLC end.

I had one more hardware lesson to learn.  I can't just point the varying TTL signal at the pushbutton input on the TLC - that's not what it's "looking for."  It's looking for a +5v connection (through a resistor) or not based on your mashing a button.  Or not.  So I need an electronic switch that is flipped based on the state of a TTL signal.  Do you know what does that job?  That's right!  A _transistor_.  I looked up what hardware and software guru Michael J. Mahon used for his [NadaNet project](http://michaeljmahon.com/NadaNet.html) and used what he did, a 2N4401 NPN one.  I googled "tell me how a transistor works like I'm a 5th grader" and even though they didn't at all do that, I did have what I needed.  Here is my explanation of an NPN transistor: a signal (or voltage) will flow from Collector to Emitter based on the presence or absence of a [different] signal arriving at the Base.  In other words, the Base is the switch, and the signal flows or doesn't based on the state of that switch from the Collector to Emitter.  There you go, 5th grader.  (PNP is kind of the opposite, I think.  I didn't get that far in 5th grade.)

Here's my crayon rendering of the schematic - the DE-9 connector is male, plugging into the joystick port:  
![JoyBang schematic picture](https://github.com/ADTPro/adtpro/blob/tlc-grub/doc/images/JoyBangCircuit.png)  
The level shifter could be any of a number of devices that perform similarly to this non-specific example:  
https://mou.sr/3F9Yp4H

#### Tying it All Together

So I now have both input and output engines: sound can push data out, and one of the joystick pushbuttons plus a bunch of electronic signal transformery coupled with my cycle-counted bit bangery can pull data in.  Now what we need is... software on the TLC.

I've solved the initial bootstrapping problem before very simply on the Apple II: just tie your serial port to the keyboard input, and push away... you can simply and easily push whatever you want to.  We can't do that on the TLC because 1) we don't have a real serial port, and 2) my bitbanger doesn't have an easy way to hook into the input vector and maintain timing.  Since the timing needs to be tightly controlled by software, it won't work that way.

We can't do that on the Apple /// either, because it doesn't have the rich ROM that would allow it even though it _does_ have a serial port.  So the technique I arrived at with the /// is what I call a "grub" (after the Linux grub bootstrap loader).  It's a tiny machine language program that you, dear reader, have to type in that will read the serial port and accept information that is then used to build a more elaborate environment we want to create.  I am as merciful as I can be by making the grub the absolute fewest bytes I know how to (with copious help of the Apple II community mentioned above), but it's still a pain to do.

Adapting this for the TLC, its grub waits for a signature on the wire, and upon finding that signature, starts reading as much data as that signature specified.  Once done, it just calls that code and off we go.  The code that we send it is a hybrid version of ADTPro that pushes data over audio, but receives data via the bitbanged joystick port.  And so - we have the means to inspect volumes the TLC has mounted and send as we like.  We can of course receive as well, but the only thing we will be able to actually write on the TLC end via ADTPro is the RAM disk in its entirety.
