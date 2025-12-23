* If you have the extra cash, I recommend to have it partially assembled by JLCPCB, especially tiny parts like HDMI ESD chips.

* Take special care with the CM4 connectors, HDMI connector and the HDMI ESD protection chips.

* CM4 connectors (at least mine were) are made out of low temp plastic, so they melt easily. If you solder it by hand, keep that in mind.

* The big white triangle is a footprint for a pcb from cheap Chinese dualshock-to-usb adapters. Sadly these adapters are shit, they don’t hot plug, you can use only one connector at a time and overall, yeah they are just shit. So in the end I ended up using a Pro Micro (see images) with a custom sketch (included in the repo) which supports hot plug and works perfectly with Retropie.
