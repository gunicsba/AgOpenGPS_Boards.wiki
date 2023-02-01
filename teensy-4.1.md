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

Before you go any further, don't plug the Teensy in just yet!

Then, [retrieve the code](https://codeload.github.com/farmerbriantee/AgOpenGPS_Boards/zip/refs/heads/master) and unzip it.

You will need:
* [Arduino IDE 1.8.x](https://www.arduino.cc/en/software) (legacy version). Version 2 has some issues occasionally, so don't use that
* [TeensyDuino](https://www.pjrc.com/teensy/td_157/TeensyduinoInstall.exe)

![image](https://user-images.githubusercontent.com/9885921/216172824-659656f8-98a5-4787-af6d-0a78490c9e66.png)

Your downloads folder will likely look something like this:

![image](https://user-images.githubusercontent.com/9885921/216174697-5c04ad06-48ba-43cd-885e-e700ce1d32c8.png)

And while you're at it, right-click on the ZIP file with the code from Github, and do Extract All. Accept the default locations.

Grab the Arduino IDE from the link above and install it. Accept all the default during the installation. If you get asked to install device software or other drivers, agree:

![image](https://user-images.githubusercontent.com/9885921/216173636-5272cfb9-e1f5-4959-b0aa-bee617273416.png)
![image](https://user-images.githubusercontent.com/9885921/216173682-8651977f-3d7d-46f1-a0d9-1c54fc15d727.png)
![image](https://user-images.githubusercontent.com/9885921/216173704-ea576fad-9962-4bac-9abf-23b7acfd26ac.png)

Once that's done, install TeensyDuino.

![image](https://user-images.githubusercontent.com/9885921/216173803-87783e4f-ac19-4b37-a158-868e785b7409.png)
![image](https://user-images.githubusercontent.com/9885921/216173835-72869f02-2b0a-4c0b-bb9d-9ac3ca31f7c3.png)

It should find your Arduino IDE (you did accept the defaults, didn't you?) so accept that:

![image](https://user-images.githubusercontent.com/9885921/216173889-ca410772-f7d7-48b6-8e85-ada911d02773.png)

Who likes a good library? You do! Install them!

![image](https://user-images.githubusercontent.com/9885921/216173928-b645507a-02d8-45bf-b094-e18ae52b42f5.png)

And when it's done, you'll see something like this:

![image](https://user-images.githubusercontent.com/9885921/216174232-7b4cea0f-6e5c-40c9-8dee-37fe82cb488f.png)

You can plug your Teensy in now, and now would be a great time to make sure the drivers are OK. Right-click on your Start menu (or long-press the start menu if you're on a touch-screen), and pick Device Manager.

![image](https://user-images.githubusercontent.com/9885921/216175022-4eac666d-10ef-4a66-9379-b755cda0673b.png)

Find the Ports (COM & LPT) section, and open it. Your Teensy should be there, without any red crosses or exclamation marks beside it. Note that your port number, in this case COM3, will likely be different. Remember that number, it's important. Also, to aid in identification, make sure you don't have any other devices plugged in that might be assigning COM ports (eg, your ZED-F9P modules):

![image](https://user-images.githubusercontent.com/9885921/216175257-76ce2502-3ca5-4616-b5be-52aadaa44ccb.png)

Then, you're going to load the software to your Teensy. Start the Arduino IDE. If you see any messages like this, select "Allow Access":

![image](https://user-images.githubusercontent.com/9885921/216175469-a7ef9eda-8273-444e-bd3e-423f787d13a2.png)

It'll come up with an empty "sketch", but we don't care about that. File, Open:



If you get a message about Serial7 being undefined or somesuch, you need to ensure Teensy4.1 is the selected model in the Arduino IDE.
