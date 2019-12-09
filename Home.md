# Yet another low-cost Ethernet TAP ...

## Motivation

For the first time I did put my hands in an ethernet-based project. It is made of 5 nucleo boards connected together via an ethernet switch:
<img src="https://raw.githubusercontent.com/Art-ut-Kia/EthernetTap/master/WikiIllustrations/Cablage%20ethernet.jpg" width="600">

My first idea for setting up this system was to spy its network with Wireshark.

I then realised that a switch is not a hub: when I connect my laptop running Wireshark to a free slot of the switch, it just receive nothing !

After some googling, I understood that the solution is to insert an [ethernet stub](https://www.amazon.com/s?k=Network+Tap&ref=nb_sb_noss_2), a.k.a. network tap, in the link to analyse.
As always, it is a shame to put a project on hold because of a missing tool.
Hence I decided to take a look at my local DIY store. Good news: in the domestic Ethernet cabling department, they offer a [RJ45 female / female adapter](https://www.amazon.fr/Ogquaton-Connecteur-coupleur-g%C3%A9n%C3%A9rique-Pratique/dp/B07M9VD7PB/ref=sr_1_1?keywords=raccord+rj45+femelle+femelle&qid=1575913335&sr=8-1) to connect two cables and get one longer. This thing costs less than 3 euros, I buy it.

<img src="https://raw.githubusercontent.com/Art-ut-Kia/EthernetTap/master/WikiIllustrations/ethernetSpy.png" width="600">

<img src="https://raw.githubusercontent.com/Art-ut-Kia/EthernetTap/master/WikiIllustrations/1-Cut%20and%20Strip.jpg" width="600">

<img src="https://raw.githubusercontent.com/Art-ut-Kia/EthernetTap/master/WikiIllustrations/2-Reconnecting.jpg" width="600">

<img src="https://raw.githubusercontent.com/Art-ut-Kia/EthernetTap/master/WikiIllustrations/3-Soldering%20the%20Stub.jpg" width="600">

<img src="https://raw.githubusercontent.com/Art-ut-Kia/EthernetTap/master/WikiIllustrations/4-Heat%20Shrink%20Tubing.jpg" width="600">

<img src="https://raw.githubusercontent.com/Art-ut-Kia/EthernetTap/master/WikiIllustrations/5-Flow%20Out%20side.jpg" width="600">

<img src="https://raw.githubusercontent.com/Art-ut-Kia/EthernetTap/master/WikiIllustrations/6-Flow%20In%20side.jpg" width="600">