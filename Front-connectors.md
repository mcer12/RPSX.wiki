Front connectors are to be sourced from the original PCB. Recommended way to archieve this is to use hot air station. Optionally you can also desolder each pin by hand but this is tedious and can result in damage. Remember, you have only one shot at this :) Also, if using hot air, you should cover the parts exposed to hot air with kapton tape.

## Pro Micro
If you want to actually make the connectors work, I suggest to use Pro Micro (3.3V version) and flash it with the included sketch. The sketch enables both dualshock ports and also has (crude and ugly but) working hotplug functionality.  

Since the footprint is different, you will need to meticulously solder wires according to sketch mapping. You can remap it to your desire, just make sure to wire it accordingly. You will also have to wire the USB D+ and D- lines, see image below on example how I've tapped into those. As for attaching the Pro Micro, I just used M3 double sided tape.

![alt text](https://raw.githubusercontent.com/mcer12/RPSX/refs/heads/main/Images/pro_micro.jpg)

If you really wanted to flex and earn some street cred, you can design a custom Atmega32u4 board with the triangular shape. Or just add Atmega32u4 circuit directly to the main board and issue a pull request.