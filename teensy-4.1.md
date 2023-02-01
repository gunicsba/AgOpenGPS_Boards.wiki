# Teensy 4.1

The brains of the AOG board is the Teensy 4.1, and these are a little hard to find. You want to make sure you get one that DOES have ethernet tho, as it is also available without. Do not buy a Teensy 3.2, or a 4.0.. you want 4.1.

A good place to start your hunt is here: [https://www.pjrc.com/store/teensy41.html](https://www.pjrc.com/store/teensy41.html)

Make sure the one you order has the chip highlighted in red - that's ethernet.

![image (8) (1)](https://user-images.githubusercontent.com/9885921/213874241-7e705b2b-beba-4a42-b141-fc867dfd1aea.png)

Also, you'll need some long 2mm pitch headers to solder to the board for it to reach to connector on your PCB. Get the board itself with pins if you want to skip the soldering, but the soldering is pretty easy.

Potential suppliers:

* [https://www.hobbytronics.co.uk/teensy-v41](https://www.hobbytronics.co.uk/teensy-v41)
* [https://www.sparkfun.com/products/16771](https://www.sparkfun.com/products/16771)

# Uploading the code

First, [retrieve the code](https://codeload.github.com/farmerbriantee/AgOpenGPS_Boards/zip/refs/heads/master) and unzip it.

You will need:
* [Arduino IDE 1.8.x](https://www.arduino.cc/en/software) (legacy version). Version 2 has some issues occasionally, so don't use that
* [TeensyDuino](https://www.pjrc.com/teensy/td_157/TeensyduinoInstall.exe)

Download them first and install the Arduino IDE. Then, and only then, install TeensyDuino.



TODO: how to upload the required sketches

If you get a message about Serial7 being undefined or somesuch, you need to ensure Teensy4.1 is the selected model in the Arduino IDE.
