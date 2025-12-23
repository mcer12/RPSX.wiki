### Case modifications
Head over to [Case Modifications](https://github.com/mcer12/RPSX/wiki/2.-Case-modifications) page for this part.

### DVD drive model
You want a SATA laptop DVD Drive, specifically **UJ8E1** model. Search for the model on ebay, there's plenty of them available.  
This drive is special in that the part that opens is plastic, not metal, so it can be "shortened" with wire cutters. It's a very hard plastic and it can shatter so I recommend to first engrave the desired cut with a box cutter and only after that do the snipping.

### SATA to USB adapter
You will also need SATA to USB adapter to connect the drive internally. Like this one:  
https://www.aliexpress.com/item/1005003562432254.html  
Doesn't matter the seller but needs to be this form factor.

### Preparing the drive
See the images below, it's a few steps:
1. Completely disassemble the drive
2. There's a motor/solenoid used for opening the drive with a button. We won't be using it so you should desolder it.
3. Find the open/close endstop and tap into it, you will need to connect it to the CN2 connector. This ensures that opening / closing the PSX lid gets properly detected. (red+black wire in the first figure)
4. The electronics is a mess so we need to bundle it and hide it. I'm not sure if this is the best way but I just taped the electronics into a little bundle. Careful not to press the original endstop with the tape.
5. Secure it to the 3D printed jig (it's attached in the repo), the jig will be attached to the main board with a 3M double sided tape. Use little bit of electrical tape to secure electronics bundle to the bottom of the jig (see second figure)

It takes alot of time and trying to position the DVD drive exactly in the center. If you position it wrong, you'll have it off center and it will look bad when opened. I recommend placing the jig with DVD drive attached on the pcb (with 3M tape still covered!), closing the top lid and carefully positioning it. Use a CD/DVD to see if the position is just right. Once you're happy with the position, mark it on the board, remove the 3M tape cover and attach it permanently to the board.

You can also optionally tap into the open button switch and use a big button to use it. I don't recommend this and I've removed it from my RPSX, I only use the open/closed endstop detection. (blue wire in the first figure)

![alt text](https://raw.githubusercontent.com/mcer12/RPSX/refs/heads/main/Images/dvd3.jpg)
![alt text](https://raw.githubusercontent.com/mcer12/RPSX/refs/heads/main/Images/dvd2.jpg)
![alt text](https://raw.githubusercontent.com/mcer12/RPSX/refs/heads/main/Images/dvd1.jpg)
![alt text](https://raw.githubusercontent.com/mcer12/RPSX/refs/heads/main/Images/pro_micro.jpg)
