# Parts list

**1. N64 controller** (Part NUS-005)  
You can pick these up on ebay pretty cheaply, and repair a loose joystick very easily. There are various methods but I cut a sliver from a wall plug and use that to lift the joystick to its original position.

**2. N64 Rumble Pak/Jolt Pack** (Part NUS-013)  
We're going to use the pack to house the components, but also to use the PCB to route data and power from the controller to the Arduino.

**3. 3.3v/16mhz Arduino**  
Voltage and speed is important. 3.3v means we can run the controller from the 2xAAA batteries inserted into the Rumble Pak. The software written to interface with the N64 controller is very low level, and written to run on a 16mhz board.

**4. RN42-I/RM Bluetooth module**  
There are methods to flash a cheaper HC05 bluetooth module with the RN42 firmware, giving access to a HID profile. I found this incredibly problematic and very sensitive to board versions, FTDI chipset revisions, fake boards... Using a true RN42 will save a lot of headaches.

**5. Soldering iron/solder/wire**  
You'll need a strong solder game. Specifically due to the RN42 pads being 0.5mm wide. 0.8mm wire is easier to bend and route than 1mm.