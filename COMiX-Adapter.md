The High Speed Direct Connect adapter circuit connects an FTDI USB to TTL Serial Adapter Cable to the COMiX-35 computer, providing the ability to use a terminal program like TeraTerm to load and save programs between the COMiX-35 and a host computer. The circuit uses the Q bit output on the CDP1802 to transmit data from the COMiX-35 to the host computer and the EF4 input on the CDP1802 receives data from the host computer.

The circuit to connect the COMiX-35 computer to the FTDI USB to TTL Serial Adapter Cable is shown below. 

![](https://github.com/etxmato/COMiX-HighSpeedDirectConnect/blob/main/images/COMiX%20FTDI%20Adapter%20Circuit.png)

Note: _The 1N914 diode on the EF4 line is necessary to prevent parasitic current drawn through the Rx on the TTL serial adapter cable. The 1N914 diode on the Q line is added as a precautionary measure as are the two 100 ohm resistors. _

Using the above circuit digram, you can wire a FTDI USB to TTL Serial Adapter plug directly to your COMiX-35 or you can use the adapter card that we have designed that plugs into the COMiX-35 expansion port. The KiCad files and Gerbers can be found in the [Hardware Files section](https://github.com/etxmato/COMiX-HighSpeedDirectConnect/tree/main/adapter) of this Github repository.

<p><img src="https://github.com/etxmato/COMiX-HighSpeedDirectConnect/assets/2935397/b3ecff28-b67f-4398-93b1-b49f1f1eb91e" width="25%" height=""></p>


We have tested the High Speed Direct Connect software and adapter circuit with several popular FTDI USB to TTL Serial adapter cables and all have worked as expected. Using a cable with a genuine FT232RL chip is a good idea. They can be found at most electronic retailers as well as online shops. 

If you need a recommendation for an adapter, we have tested the extensively with the [DTech FTDI USB to TTL Serial 5V Adapter Cable](https://www.amazon.com/Serial-Adapter-Female-FT232RL-Windows/dp/B07RBK2P47) Cable that can be found on Amazon and have found it to be highly reliable. 