I'm very happy with how the board turned out but there's some ideas on how to improve it.

### Front panel connectors
The footprint was designed for a chinese shit controller which ended up not working. I use Pro Micro (3.3V) instead, which doesn't look particularly great but it works. If I were to do another version of the PCB, I'd embed atmga32u4 directly, giving it a beautiful polished look.

### Buck converter
The board requires 5V power supply. There was enough that could go wrong already, so I ditched the idea and just decided to go with a 5V adapter. If I were to make a new version, I'd add a buck converter in order to support wide input voltage (5-12V). This would make using the original 7.5V adapter compatible.

### CM5?
CM5 could bring a power boost but it would certainly require a fan. As it stands, I'm happy with CM4 and it's way more than powerful enough for the main purpose - PSX emulation.