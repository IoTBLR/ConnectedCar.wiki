All cars built since January 1, 1996 have OBD-II systems. Manufacturers started incorporating OBD-II in various models as early as 1994. Some early OBD-II cars were not 100% compliant.
Two factors will show if your vehicle is definitely OBD II equipped:
 1) There will be an OBD II connector as shown below, and
 2) There will be a note on a sticker or nameplate under the hood: "OBD II compliant".

![An OBD II Port](http://www.obdii.com/images/connectorblue.GIF)

Pin 2 - J1850 Bus+  
Pin 4 - Chassis Ground  
Pin 5 - Signal Ground  
Pin 6 - CAN High (J-2284)  
Pin 7 - ISO 9141-2 K Line  
Pin 10 - J1850 Bus  
Pin 14 - CAN Low (J-2284)  
Pin 15 - ISO 9141-2 L Line  
Pin 16 - Battery Power  

There are five signaling protocols that are permitted with the OBD-II interface. Most vehicles implement only one of the protocols. It is often possible to deduce the protocol used based on which pins are present on the J1962 connector:  
* SAE J1850 PWM (pulse-width modulation — 41.6 kB/s, standard of the Ford Motor Company)  
* SAE J1850 VPW (variable pulse width — 10.4/41.6 kB/s, standard of General Motors)   
* ISO 9141-2. This protocol has an asynchronous serial data rate of 10.4 kbit/s. It is somewhat similar to RS-232; however, the signal levels are different, and communications happens on a single, bidirectional line without additional handshake signals. ISO 9141-2 is primarily used in Chrysler, European, and Asian vehicles.   
* ISO 14230 KWP2000 (Keyword Protocol 2000)   
* ISO 15765 CAN (250 kbit/s or 500 kbit/s). The CAN protocol was developed by Bosch for automotive and industrial control.  

All OBD-II pinouts use the same connector, but different pins are used with the exception of pin 4 (battery ground) and pin 16 (battery positive).
***
