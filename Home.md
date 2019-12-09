# yet another low-cost Ethernet TAP ...

## Motivation

For the first time I did put my hands in an ethernet-based project. It is made of 5 nucleo boards connected together via an ethernet switch. My first idea for setting up this system was to spy its network with Wireshark.

I then realised that a switch is not a hub: when I connect my laptop running Wireshark to a free slot of the switch, it just receive nothing !

After some googling, I understood that the solution is to insert an [ethernet tap](https://www.amazon.com/s?k=Network+Tap&ref=nb_sb_noss_2) in the link to analyse.  

<img src="https://raw.githubusercontent.com/Art-ut-Kia/EthernetTap/master/WikiIllustrations/ethernetSpy.png" width="600">

<img src="https://raw.githubusercontent.com/Art-ut-Kia/EthernetTap/master/WikiIllustrations/1-Cut%20and%20Strip.jpg" width="600">

<img src="https://raw.githubusercontent.com/Art-ut-Kia/EthernetTap/master/WikiIllustrations/2-Reconnecting.jpg" width="600">

<img src="https://raw.githubusercontent.com/Art-ut-Kia/EthernetTap/master/WikiIllustrations/3-Soldering%20the%20Stub.jpg" width="600">

<img src="https://raw.githubusercontent.com/Art-ut-Kia/EthernetTap/master/WikiIllustrations/4-Heat%20Shrink%20Tubing.jpg" width="600">

<img src="https://raw.githubusercontent.com/Art-ut-Kia/EthernetTap/master/WikiIllustrations/5-Flow%20Out%20side.jpg" width="600">

<img src="https://raw.githubusercontent.com/Art-ut-Kia/EthernetTap/master/WikiIllustrations/6-Flow%20In%20side.jpg" width="600">