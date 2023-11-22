To get the High Speed Direct Connect [COMiX commands](COMiX-commands) to work on the COMiX a new FW ROM is needed. 

When using the new ROM the following functionality will NOT be available anymore:
* PSAVE for tape save
* PLOAD for tape load
* TOUT (never document by COMX and rather useless)

Recommendation is to use a 32K ROM with one 16K bank with the original FW revisions and the second with the applicable HSDC FW. This to make switching between tape and HSDC version easier.

The 4 different FW versions are available in the [Firmware Files section](https://github.com/etxmato/COMiX-HighSpeedDirectConnect/tree/main/roms):
* [COMiX NTSC ROM](https://github.com/etxmato/COMiX-HighSpeedDirectConnect/raw/main/roms/comix.1.04_hsdc.1.00_ntsc.bin)
* [COMiX PAL ROM](https://github.com/etxmato/COMiX-HighSpeedDirectConnect/raw/main/roms/comix.1.04_hsdc.1.00_pal.bin)
* [COMX NTSC ROM](https://github.com/etxmato/COMiX-HighSpeedDirectConnect/raw/main/roms/comx.1.04_hsdc.1.00_ntsc.bin)
* [COMX PAL ROM](https://github.com/etxmato/COMiX-HighSpeedDirectConnect/raw/main/roms/comx.1.04_hsdc.1.00_pal.bin)

Note that the COMX ROMs are not tested on a real machine as it would mean (re)soldering the ROMs.