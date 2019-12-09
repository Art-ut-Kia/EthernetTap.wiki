# Yet another low-cost Ethernet TAP ...

## Motivation

For the first time I did put my hands in an ethernet-based project. It is made of 5 nucleo boards connected together via an ethernet switch:
<img src="https://raw.githubusercontent.com/Art-ut-Kia/EthernetTap/master/WikiIllustrations/Cablage%20ethernet.jpg" width="600">

My first idea for tuning up this system was to spy its network with Wireshark.

I then realized that a switch is not a hub: when I connect my laptop running [Wireshark](https://www.wireshark.org/) to a free slot of the switch, it just receives nothing!

After some googling, I understood that the solution is to insert an [ethernet stub](https://www.amazon.com/s?k=Network+Tap&ref=nb_sb_noss_2), a.k.a. network tap, in the link to analyze.
As always, it is a shame to put a project on hold because of a missing tool.
Hence, I decided to take a look at my local DIY store. Good news: in the domestic Ethernet cabling department, they offer a [RJ45 female / female adapter](https://www.amazon.fr/Ogquaton-Connecteur-coupleur-g%C3%A9n%C3%A9rique-Pratique/dp/B07M9VD7PB/ref=sr_1_1?keywords=raccord+rj45+femelle+femelle&qid=1575913335&sr=8-1). The regular role of such device is to connect two cables together to get one longer. This thing costs less than 3 euros, I buy it.

## Interconnection

In order to hack my adapter and transform it into a tap, I first opened it in two identical parts and cut the interconnexion wires. I also identified the colors of said wires. Caution: the colors doesn't match [the standard](https://www.comms-express.com/infozone/article/t568a-and-t568b/).

I will also have to rip an ethernet cable for installing the stub on it.

The following diagram summarizes how to wire the tap. The colors of the RJ45/RJ45 adapter wires (black/yellow) are those of mine. They probably may differ on other brands.

<img src="https://raw.githubusercontent.com/Art-ut-Kia/EthernetTap/master/WikiIllustrations/ethernetSpy.png" width="600">

## Step by step construction

### Cut and strip the wires:

<img src="https://raw.githubusercontent.com/Art-ut-Kia/EthernetTap/master/WikiIllustrations/1-Cut%20and%20Strip.jpg" width="600">

### Reconnect the twisted pairs and isolate the solder joins with heat shrink tubes:

<img src="https://raw.githubusercontent.com/Art-ut-Kia/EthernetTap/master/WikiIllustrations/2-Reconnecting.jpg" width="600">

### Solder the tap wires

<img src="https://raw.githubusercontent.com/Art-ut-Kia/EthernetTap/master/WikiIllustrations/3-Soldering%20the%20Stub.jpg" width="600">

### Protect the overall cable with bigger heat shrink tubes

<img src="https://raw.githubusercontent.com/Art-ut-Kia/EthernetTap/master/WikiIllustrations/4-Heat%20Shrink%20Tubing.jpg" width="600">

### Gather the adapter and the cable with tape and add some markings to help the tool utilization:

<img src="https://raw.githubusercontent.com/Art-ut-Kia/EthernetTap/master/WikiIllustrations/5-Flow%20Out%20side.jpg" width="600">

<img src="https://raw.githubusercontent.com/Art-ut-Kia/EthernetTap/master/WikiIllustrations/6-Flow%20In%20side.jpg" width="600">

Note: I had found smart to indicate TX (resp. RX) on the tap port from (resp. to) which the data flows. Moreover, I did orient the tap in a mnemonic way (i.e. the TX port "goes away" from the cable end from which the data is TX'd). Unfortunately, it seems that an auto-negotiation take place of who is the RX and the TX pair. As a result, I get random result at each power on!!!