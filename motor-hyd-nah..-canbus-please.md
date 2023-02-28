# Motor/hyd? Nah.. CANbus please!

CommonRail has written a superb guide on how to investigate the CANbus on your system - give it a good read!

https://discourse.agopengps.com/t/canbus-for-beginners-super-simple/3814/884

https://discourse.agopengps.com/c/hardware/canbus/33

The Teensy has 3 CANBUS receivers on it, but you still need transceivers. The AIO board has space for 2 transceivers. The part you're looking for is https://www.mouser.co.uk/ProductDetail/579-MCP2562T-E-SN

These are absolutely tiny and you'll be soldering them on here most likely:

![image](https://user-images.githubusercontent.com/9885921/221998161-455dac92-cecc-432e-b754-040b973bc415.png)

CommonRail has an [excellent resource](https://github.com/MechanicTony/AOG_CAN_Teensy4.1) including the code you need here on how to learn about CANBUS, and control your machine with it.
