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

Andrew managed to get 4800 baud load to work but 9600 still didn't work at all. At this time we have no idea why 9600 baud doesn't work. Plan is to move Emma 02 testing to windows so we can connect the same terminal SW (TeraTerm) that Andrew is using to see if that gives the same problems as on the real COMiX.

# October 9th

Test ROM V1.06 made available with a corrected byte load routine. Instead of guessing the delay timing Hank rightly pointed out that calculating it was a better approach. This was done for V1.06.

Unfortunately this version didn't load anything on the real COMiX and just came back with ERR CODE 57.




... to be continued




