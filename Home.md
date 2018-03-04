Using the BigBox 3D printers
============================

The recommended way of interfacing with the printers is by using their web interface, [OctoPrint](https://octoprint.org/):

 1. Connect to madebyus WLAN (`60088307`).

 2. Connect to printer: *(IPs change sometimes!)*
 
      * BlueBox:
  
          - http://bluebox.local
      
          - http://172.16.1.2/
      
      * WhiteCube:
  
          - http://whitecube.local

          - http://172.16.1.1/

 3. Wait. OctoPrint takes a while to load.

About printing:

  * Slicing with OctoPrint:

     1. Upload STL into OctoPrint. (may need scrolling down)

     2. Go to the Slicer tab and slice it. (may need scrolling up)

     3. Refresh the file list.

     4. Load the GCODE file from the file list.

     5. Check the layers in the GCODE preview in OctoPrint.

     6. Print.

  * Optionally apply some glue with the glue stick, so that the first layer sticks better.

  * *Don’t play randomly with the dials while printing! They change feed rate (should normally be at 100%)!*

  * As of February 2018, BlueBox squishes the first layer slightly, in comparison to WhiteCube. Both printers work fine, though.

To remove PLA filament using OctoPrint:
 
 1. Control / X/Y / Home 
  
 2. Temperature / Hotend / Target: Set PLA (180° C)
 
 3. Wait until temperature is reached.
 
 4. Control / Retract (ca. 100 mm)

 5. Pull back tube, and remove filament once it comes out.

 6. Temperature / Hotend / Target: Set Off

 7. Roll filament onto spool.
 
 8. Unscrew spool clamp, move it up and remove spool.
 
 9. Secure the end of the filament into the spool holes so that it doesn’t get
    entangled.

To load PLA filament using OctoPrint:

 1. Cut off the end of the filament which is not pristine (chatter marks, etc.). Ideally cut at an angle.

 2. Control / X/Y / Home 

 3. To load filament:

    https://wiki.e3d-online.com/wiki/Your_First_Print#Loading_Filament
    
 4. Temperature / Hotend / Target: Set PLA (180° C)
 
 5. Wait until temperature is reached.
 
 6. Control / Extrude (repeat until clean new filament comes out)

 7. Temperature / Hotend / Target: Set Off

Reading:

  * https://github.com/mangtronix/MadeByUs/tree/master/BigBox

  * https://docs.google.com/document/d/1zDQ0BwoV9A8AzTyE2yumsrB1PJIRz9EwKj8-3MgqlnA

  * What needs to be installed to access .local domains on Windows:
  
    https://learn.adafruit.com/bonjour-zeroconf-networking-for-windows-and-linux/overview
    
Technical details:

  * *madebyus* wifi router: http://172.16.0.1/

  * Credentials for Raspberry Pis running OctoPrint: pi / madebyus

  * Find hosts in Spektrum network: `nmap -sP 192.168.0.1/24`
  
  * Stopping print not possible at the moment without OctoPrint, unless pressing the reset button.

  * In the past there was a working bridge into the Spektrum WLAN.

  * Hidden little hardware reset button on printer: press it to reset printer in case of some emergency

  * M105 G-code: Get Extruder Temperature