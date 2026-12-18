---
title: "ESPGand "
github: "https://github.com/Darbyshire64/ESPGand"
description: "An Fail Safe Custom Wiegand single door/hub lock designed to work with Home Assistant via ESP Home. Aswell as this its designed to work with the HID MultiClass RPK40 Access Control Reader. "
created_at: "2026-12-17"
total_time: "5h"
---

# December 18, 2026: Started and Finished the Schematic
<!-- fabricate:entry 6817 -->

![](https://fabricate.hackclub-assets.com/e39f091db13d4bc2152af937a34d7811b78f76ffa99ad04a9e22fd0bbf78471c/image-png/image.png)
I had already planned most of this project out in my head before i decided to do it for fabricate so i when it came to starting i already knew most of how it worked. I spent 5 Hours making the schematic for  the PCB and setting up the Ki Cad project with the Libraries i needed. 

Here's a screenshot of each part of the schematic and and what it dose.

![](https://fabricate.hackclub-assets.com/fe79e4a26379bc35282bd773aa1a9bca616889a939441169d4d2bac159d1d489/image-png/image.png)
_This takes the 12V 2A in from a wall power supply and protects the PCB. with a fuse to prevent a small trace damaging the wires from over current. The MOSFET Works as Reverse Polarity protection witch is especially as important given the use of screw terminals and uncoloured input wires._

![](https://fabricate.hackclub-assets.com/42a723aac4a437a9795edafcddb6d4fecaa6def9c4534e719b380635bcf7dd6c/image-png/image.png)
_This is the 5V Buck converter and its related components. This takes the 12V Power from the power supply and steps it down to the correct voltage for the XIAO Module. This means the board can be powered from one singular cable making the final install neater. Whilst still giving the Components like the Lock and HID Reader the higher voltage they need._

![](https://fabricate.hackclub-assets.com/0dc09a7814a75dcf6344b5e35391abf2cf306824170e707c2af0bac810e665c7/image-png/image.png)
_Next I made the Lock Power System and Control. This takes the 12V from the powersuply and first runs it through the emergency exit button  this means no matter what the ESP has decided for the MOSFET i can always get out by cutting power to the lock witch fails safe instead of secure. This is worst for security because it means if there was a power cut someone could enter the room. However its only my bedroom and its not high security so this makes it more reliable and this allows me to get out incase of emergency._

![](https://fabricate.hackclub-assets.com/c2fd176e6c5af481a382f264749adbc1a61767349aa54794b2adaa373f7583c8/image-png/image.png)
_Next i designed the control circuit for what i call the reader extras. This is things like the Red and Green LED's on the reader and the beeper. The Readers Output runs at 5v witch is way to high for the XIAOs GPIO Pins so instead i use MOSFETS that pull the Pin to ground this triggers the corresponding action on the reader._

![](https://fabricate.hackclub-assets.com/27d53c419996e7bb5d116094a0179c22783c20574b83c5699aaea2d5ad4c0da4/image-png/image.png)
_Then, i did what is probably the most complex part of this PCB is the Wiegand PINs these are on directional data pins that when a card is taped on the reader or a code entered into the keypad that gets hashed into an 8bit signal sent to the ESP32. Here for a simple and easy way to step down the voltage safely from the 5V Data signal down to 3.3V for the ESP32 i use optical isolators. But after the optical isolators the signal was inverted and rather than wasting time making this change in software i decided to to use SCHMITT HEX inverters Witch logically are NOT Gates witch convert the signal back into the correct format for the ESP32._

![](https://fabricate.hackclub-assets.com/c98a23cffcc749e2ad01e7e17b3d86bed37077f848c1c6595212028d4d5fe2e7/image-png/image.png)
_The final section is of course the ESP32-S3 witch has a quite simple set of connections so not much to talk about here._

Overall this was a lengthy but quite simple phase of the process but it also gave me time to look into the specific models of products i wanted. Witch helped me put together a rough BOM in my notes.

**Total time spent: 5h**
