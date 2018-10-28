To configure the XBee devices involved in the project, I have used *XCTU* software that enables to do it. The most important XBee settings are PAN ID, MY address and destination address.


![](https://cdn.sparkfun.com/r/600-600/assets/learn_tutorials/2/2/3/xctu-4.png)

Anyway, a first mention needs the **channel**. This controls the frequency band that your XBee communicates over. Most XBee’s operate on the 2.4GHz 802.15.4 band, and the channel further calibrates the operating frequency within that band. You can usually leave the channel setting alone, or at least make sure every XBee you want to have on the same network operates on the same channel.

The **personal area network ID (PAN ID)** is some hexadecimal value between 0 and 0xFFFF. XBees can only communicate with each other if they have the same network ID. There being 65536 possible ID’s, there’s a very small chance that your neighbor will be operating on the same network (as long as you change it from the default!).

Each XBee in a network should be assigned a 16-bit address (again between 0 and 0xFFFF), which is referred to as **MY address**, or the “source” address. Another setting, the **destination address**, determines which source address an XBee can send data to. For one XBee to be able to send data to another, it must have the same destination address as the other XBee’s source.

For example, if XBee 1 has a MY address of 0x1234, and XBee 2 has an equivalent destination address of 0x1234, then XBee 2 can send data to XBee 1. But if XBee 2 has a MY address of 0x5201, and XBee 1 has a destination address of 0x5200, then XBee 1 cannot send data to XBee 2. In this case, only one-way communication is enabled between the two XBee’s (only XBee 2 can send data to XBee 1).

![](https://cdn.sparkfun.com/assets/learn_tutorials/2/2/3/xbee-networks.png)