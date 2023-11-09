# September 23rd, 2023

The High Speed Direct Connect project was triggered by Hank (Riley) when he asked (on the COSMAC ELF Group) if there was any bit-banged serial port software available for the COMX 35. Marcel (van Tongeren) replied: Sorry, not that I know of.

Of course we have the SuperBoard which is much more than just a COMX <-> PC interface, Hank was looking for a simple solution. 

# September 24th

Marcel started!

The initial thought was to create HW including FW which could be accessed by CALL commands. However as we expected all COMiX users to have the option to replace the COMX System ROM we decided to try and replace the COMX cassette routines (PLOAD, PSAVE, DLOAD, DSAVE) with bit-banged routines. This of course directly forced us to look for routines optimized for size.

# September 25th-26th

We ported the RCA BASIC3 PLOAD routines to the COMX and got them running on Emma 02 via CALL statements to load RCA BASIC3 .pload files. 

# September 27th

Ported the VIP2K files to the COMX, however the BASIC3 routines only support 7 bit text files. VIP2K routines support 8 bit and as such were deemed easier to use for .comx file support. 

# September 28th-29th

Andrew (Wasson) joined us as tester on COMiX HW!

Chuck (The Eagle) provided his routines, which were ported and tested on a Emma 02 COMX emulator. Chuck's routines looked very promising for supporting multiple CPU speeds and baud rates. Disadvantage for us was the larger size of these routines.

Hank suggested to use Lee's binary load bit-bang routine as described 'here' on Herb's site. We hesitated over these as we just had Chuck's routines working.

# September 30th

Tony (Hefner) provided input about his formats which were indeed very interesting but we decided to stick with .comx format to keep compatibility with already existing COMX routines in Emma 02 and the SuperBoard.

We concluded that Chuck's routine unfortunately would not fit into the available COMX System ROM space. Due to this we moved to Lee's more compact load routine. Routines were ported and tested on a Emma 02 COMX emulator. 

Test ROM V1.00 made available including a routine for loading .pload files using 9600 baud.

# October 2nd

Test ROM V1.01 made available adding an option to load .comx files.

We never got these working on real HW we suspect it was due to a need to reverse EF.

# October 3rd

Test ROM V1.02 made available one using 1200 and one using 9600 baud, both with reversed EF.

# October 4th

Andrew managed load multiple programs on a real COMiX using 1200 baud! The reversal of EF was one of the issues. 

Nothing loads correct on 9600 baud, suspicion is that the code between Lee's byte load routines takes too much time. 

# October 5th

Test ROM V1.04 made available with a major optimization in the code.

# October 7th-8th

Test ROM V1.05 made available including PSAVE code and a 4800 baud version.

Andrew managed to get 4800 baud load to work but 9600 still didn't work at all. At this time we have no idea why 9600 baud doesn't work.

# October 9th-10th

Test ROM V1.06 made available with a corrected byte load routine???

Unfortunately this version didn't load anything on the real COMiX and just came back with ERR CODE 57.

# October 11th

Test ROM V1.07 made available with some long shot changes but this also didn’t work.

# October 12th

Plan is to move Emma 02 testing to windows so we can connect the same terminal SW (TeraTerm) that Andrew is using to see if that gives the same problems as on the real COMiX.

In the meantime Andrew confirmed that PLOAD with ML code only works on 4800 baud.

# October 13th-14th

Initially it looked like the Emma 02 setup with PC terminal SW behaved the same as the real COMiX setup, however this was not the case. At this stage I felt it was getting difficult to get it working on 9600 baud.

As another long shot we decided to reduce the delay with two instructions as when using autobaud routines that delay was sometimes showing. For this Test ROM V1.08 made available.

# October 15th

We finally got load on 9600 baud working, the delay reduction paid off! 

Save still came back with strange results and we could make no sense of the data received on the PC. I think at some stage Andrew mentioned that we should maybe reverse Q as well. I kind of dismissed that as on Emma 02 I was not using a reversed Q.

We also started discussing if it would be good to add an auto baud routine so we could handle different CPU speeds (PAL, NTSC, COMiX, COMX, turbo mode etc.).

# October 16th-17th

Instead of guessing the delay timing Hank rightly pointed out that calculating it was a better approach. This was done for V1.09. I got the feeling that the data received on the PC looked a bit inverted. Not exact but every low  byte came over as high and the other way around. So next to the calculated delay I added a version with reversed Q as Andrew had suggested a few days earlier.

And YES - PSAVE was working and on 9600 baud. 

We did still have some smaller issues and noticed PSAVE was indeed running on 9600 baud but PLOAD was very slow.

# October 20th-22nd

We figured out that TeraTerm and other terminal SW we tried was adding delays between sending bytes. When we set that delay to 0ms we got the 9600 baud. Due to the optimization we did in the PLOAD code it actually worked with a 0ms additional delay. Most other existing routines demand a 5ms delay if I’m correct which would slow down loading a bit.

As it started to look like we were getting to the end of this project we discussed the welcome message on startup. You can see the result yourselves!

We also still had the idea to add an auto baud and with that maybe support for COMiX turbo mode. In theory with a 6 Mhz CPU we should be able to get baud rate up to 19200.

I provided Test ROM V1.11 with option to patch delay values manually with POKE commands.

# October 23rd

My wife and me were on our way for a 5 day trip to London and Andrew reported that Turbo 6 Mhz CPU worked perfectly both on 9600 and 19200 baud!

At this stage I was quite proud that in one month we had reached this milestone, and managed to load and save 20K files over a serial cable in 10 seconds! Note time spend on this project on a daily basis was probably only 1 hour per person.

# October 28th

Test ROM V1.12 with BAUD command and also a small addition to show execution address when loading ML only .comx files.

# November 1st-2nd

I found a bug causing problems loading some specific SW. This bug was in the code since the start but would only happen on .comx files that were originally loaded from floppy disk. All SW recovered from tapes did work. A bit of an error from my side as I had kept the PLOAD BASIC 'parameter setting routine' (DEFUS and EOP) as is, however that assumed DEFUS value is always stored on 0x4400 (or in the first actual data byte). That is not (always) the case for files loaded from floppy disk.

Test ROM V1.13 fixed this issue.

November 3rd-7th

I had DLOAD/DSAVE working for a while but the implementation wasn’t compatible with the SuperBoard or Emma 02 .comx format. Probably not the most important but I thought it would be better to try and make them compatible. This took a few versions but in the end I managed to do this without a need to update the SB FW. New Emma 02 and SB PC SW is needed.

Final version was Test ROM V1.17.




