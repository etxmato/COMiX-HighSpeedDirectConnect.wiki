
To simplify the connection between a COMiX-35 computer and the host computer to load and save programs using a terminal program like TeraTerm, we have designed an adapter card that plugs into the 44 pin expansion plug on the upper right side of the COMiX-35 computer. 

<p><img src="https://github.com/etxmato/COMiX-HighSpeedDirectConnect/assets/2935397/b7123bac-f90f-4d21-bc57-60f1fa69645a" width="25%" height=""></p>

The circuit for the card is detailed in the [COMiX Direct Connection](COMiX-Direct-Connection) page. The adapter card has a 6-pin header for the FTDI USB to TTL Serial Adapter Cable and a 44-pin edge connector for the COMiX-35 computer. Below is a photo of our COMiX-35 computer under test, using the COMiX Edge Adapter card to connect to a host Windows computer using the Teraterm terminal program. 

![IMG_9917 2](https://github.com/etxmato/COMiX-HighSpeedDirectConnect/assets/2935397/c516a5d7-429e-469b-bbd5-555d4c44601d) 

KiCad files and Gerbers can be found in the [Hardware Files section](https://github.com/etxmato/COMiX-HighSpeedDirectConnect/tree/main/adapter) of this Github repository that you can use to have a board fabricated using an online PCB fabrication service.

We have tested the High Speed Direct Connect software and adapter circuit with several popular FTDI type USB to TTL Serial adapter cables and all have worked as expected. Using a cable with a genuine FT232RL chip is recommended but any FTDI type cable found at electronic retailers and online shops should work.

If you need a recommendation for an adapter, we have tested the extensively with the [DTech FTDI USB to TTL Serial 5V Adapter Cable](https://www.amazon.com/Serial-Adapter-Female-FT232RL-Windows/dp/B07RBK2P47) that can be found on Amazon and have found it to be highly reliable. 

We’ve also designed a COMiX Slim Edge Adapter. [Click here](https://github.com/etxmato/COMiX-HighSpeedDirectConnect/wiki/COMiX-Slim-Edge-Adapter) to view the COMiX Slim Edge Adapter.