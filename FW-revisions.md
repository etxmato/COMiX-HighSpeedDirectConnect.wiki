# COMX BASIC V1.00 

Original COMX ROM release

# COMX BASIC V1.01

Removed the red dot in the ! shape

# COMX BASIC V1.02

Added one LDA R0 in the interrupt routine to secure that R0 is constantly incremented to handle the lack of DRAM refresh in the COMiX

# COMX BASIC V1.03

Bug fix for issue that was causing some address values to be corrupted on a reset (0x4FF7 to 0x4FFF). This was caused by the fact that the stack counter was initially loaded with 0x4FFF. Later in the start up it was changed to 0xBDFF. It was possibly designed to work on a COMX with only 4K RAM. 

# COMX BASIC V1.04 & HIGH SPEED DIRECT CONNECT V1.00

Bug fixes:
* Shape of #: top horizontal line 1 line lower 
* Shape of &: 1 line up
* Crash fixed when 65535 (or higher) line number is used
* Crash fixed when typing READ x when no DATA statement is available in the loaded BASIC program
* Crash fixed when EDIT x was used where x was not an integer value like EDIT (10

Included High Speed Direct Connect FW V1.00, see also [HSDC - COMiX Commands](https://github.com/etxmato/COMiX-HighSpeedDirectConnect/wiki/HSDC-%E2%80%90-COMiX-Commands).
