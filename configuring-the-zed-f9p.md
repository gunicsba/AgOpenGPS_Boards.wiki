# Configuring the ZED-F9P

## So, you've a selection of expensive hardware in front of you - what next?

Well, before you plug them in, you did do those board checks first, as mentioned [here](https://discourse.agopengps.com/t/all-in-one-pcb/10444/233) ?

First, get the firmware and configuration files [here](https://github.com/farmerbriantee/AgOpenGPS_Boards/tree/master/Support/Ublox%20F9P%20Configurations), so go grab them.

Unzip them, the 4 text files are the configuration you upload to the F9Ps, and the .bin file is the firmware.

Follow this [ArduSimple Guide](https://www.ardusimple.com/zed-f9p-firmware-update-with-simplertk2b/) (except step 1, you already have the firmware) on how to perform a firmware upgrade, for which you'll need [U-Center](https://content.u-blox.com/sites/default/files/2022-09/u-centersetup_v22.07.zip) installed on your PC.

## OK, but which files do I choose, and which file goes where?

### Dual-antenna

If you're using the Micro F9Ps, the board will need 12V to power it up, and use the micro USB jacks to connect to your PC _one at a time!_ If you're using the standard F9Ps that have the USB jack on, use the jack at the FRONT next to the antenna connector, not the one at the rear. You can flash the standard ones direct with your PC, you do not need them plugged into the board.

On the board, and looking at them from the point of "antenna jack at the front", you'll have a LEFT and a RIGHT socket. Plug one of the Micro F9Ps in and And PLUG an antenna in, don't power up the F9P without one. Remember, Micros are powered by the board. It doesn't matter which port you use to flash the firmware/config, but don't get them mixed up afterwards. Note which is which.

Open U-Center, and connect to your F9P (there should only be one):

Open Tools, Receiver Configuration, and pick 1.32 DualAntennaHeading_RelPos.txt - and then click "Transfer File -> GNSS". Once that's done, go to View, Messages View, and SAVE IT! This will be the F9P that will end up in your left-hand socket.

![image](https://user-images.githubusercontent.com/9885921/214702923-55c29366-3e19-4cdb-981a-40948fa9ed16.png)

Then, power the board down, disconnect USB and put the other one in, reconnect USB, power up the board.

Follow the same procedure and this time pick 1.32 DualAntennaPosition_GGA VTG RTCM.txt. This will be the F9P going in the right-hand socket.

As above, save. And that's about that for Duals.

### Single Antenna

Same process as above, update the firmware first but there's only one configuration file to send, and that's [1.32 SingleAntennaRover.txt](https://github.com/farmerbriantee/AgOpenGPS_Boards/blob/master/Support/Ublox%20F9P%20Configurations/1.32%20SingleAntennaRover.txt)
