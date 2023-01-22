# Electrical testing and validation

TODO more info on this, but here is a great guide on how to test your PCB before blowing anything expensive up:

https://discourse.agopengps.com/t/all-in-one-pcb/10444/233

NOTE: you should NEVER have your board connected over USB and powered up over 12V at the same time! There is risk of damage to your USB port if you do.

You have two options - one is to cut the trace on the underside of the Teensy, so that way you have the ability to diagnose any Teensy issues over USB safely while the board is powered over 12V:

![image](https://user-images.githubusercontent.com/9885921/213941911-b79ef7bb-3d83-43d6-b9ac-8480f8cb53ca.png)

The downside of that is you'll need to remake the joint if you want to power the Teensy _only_ over USB again.

The other option is to unplug the Teensy from the board whenever you send new code to it, but that means you can't safely live-diagnose the board over USB while it's powered up.