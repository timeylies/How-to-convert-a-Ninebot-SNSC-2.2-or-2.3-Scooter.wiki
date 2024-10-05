# Flashing the ESC

First, we have to take out the ESC.

To take out the esc we have to Take out the battery.

## 1. Take out the battery
* First, we have to open the latch
![Image](https://github.com/timeylies/How-to-convert-a-Ninebot-SNSC-2.2-or-2.3-Scooter/blob/main/images/Key1.jpg)

![Image](https://github.com/timeylies/How-to-convert-a-Ninebot-SNSC-2.2-or-2.3-Scooter/blob/main/images/Key2.jpg)

![Image](https://github.com/timeylies/How-to-convert-a-Ninebot-SNSC-2.2-or-2.3-Scooter/blob/main/images/Key3.jpg)

## For the key, You can DIY it or 3D print it:

### DIY It:

Make yourself something like this from 3mm thick metal, the 50 mm bits can be longer if you want.

![Image](https://github.com/timeylies/How-to-convert-a-Ninebot-SNSC-2.2-or-2.3-Scooter/blob/main/images/Key4.jpg)


### 3D Print

Just 3d print one of these links

[Link 1](https://mega.nz/file/zEZzASia#9gi6lgCYiU_iqhefyeA7ioGSI_8gdbAGIams_4r0jb8)

[Link 2](https://github.com/timeylies/How-to-convert-a-Ninebot-SNSC-2.2-or-2.3-Scooter/blob/main/Ninebot_SNSC_2.3_Battery_Key.zip)

![Image](https://github.com/timeylies/How-to-convert-a-Ninebot-SNSC-2.2-or-2.3-Scooter/blob/main/images/3d%20Printed%20key.png)

![Image](https://github.com/timeylies/How-to-convert-a-Ninebot-SNSC-2.2-or-2.3-Scooter/blob/main/images/3d%20printed%20key%20shown%20in%20use.jpg)

After that, you have to take this out

![Image](https://github.com/timeylies/How-to-convert-a-Ninebot-SNSC-2.2-or-2.3-Scooter/blob/main/images/blackPlasticPart.jpg)

And then disconnect any wires you see
## 2. Take out the esc
![Image](https://github.com/timeylies/How-to-convert-a-Ninebot-SNSC-2.2-or-2.3-Scooter/blob/main/images/How%20to%20Remove%20ESC%20Part%201.jpg)

After taking it out, it should look like this
![Image](https://github.com/timeylies/How-to-convert-a-Ninebot-SNSC-2.2-or-2.3-Scooter/blob/main/images/theESC.jpg)

## 3. The Connections
Now we're getting close to the fun part

**There's 2 ways to get to the connections**

* First Way:

First off you have to take out the plastic cover out of the esc.

After that you'll have to use a knife to cut out this part of the esc

![Image](https://github.com/timeylies/How-to-convert-a-Ninebot-SNSC-2.2-or-2.3-Scooter/blob/main/images/escConnections.jpg)

* Second Way:

Use a soldering iron to get thru the rubber and plastic

![Image](https://github.com/timeylies/How-to-convert-a-Ninebot-SNSC-2.2-or-2.3-Scooter/blob/main/images/anotherWayForSTLinking.png)

We're done with accessing the pins, now how to connect them?

### Connecting the pins with ST-Link V2

We'll use a ST-Link V2 for this one

This is which pin goes to the st-link

![Image](https://github.com/timeylies/How-to-convert-a-Ninebot-SNSC-2.2-or-2.3-Scooter/blob/main/images/escPinout.jpg)

To connect to them, we'll just use 3 male breadboard pins

![Image](https://github.com/timeylies/How-to-convert-a-Ninebot-SNSC-2.2-or-2.3-Scooter/blob/main/images/insertingThePins.png)

And for power, you wouldn't need to solder anything, just:

![Image](https://github.com/timeylies/How-to-convert-a-Ninebot-SNSC-2.2-or-2.3-Scooter/blob/main/images/powerToESCFromSTLink.jpg)

(this is not really necessary but if it doesn't work, try this)

## 4. Flashing the esc
EDIT: First check if the serial number of your ESC, if it starts with AT, try using OpenOCD or [ReFlasher](https://www.scooterhacking.org/forum/viewtopic.php?t=676), thanks to [steven](https://github.com/stevenperich) for [the help](https://github.com/timeylies/How-to-convert-a-Ninebot-SNSC-2.2-or-2.3-Scooter/discussions/4#discussioncomment-10855151)

We're onto the fun part

First You'll need to download the [STM32 ST-Link Utility](https://www.st.com/en/development-tools/stsw-link004.html) on your PC

Then download the [esc126_fulldump](https://files.scooterhacking.org/firmware/max/DRV/esc126_fulldump.bin) from scooterhacking

After thats done, run the utility and connect your ST-Link

Press target->connect on the top menu

If there's errors, try turn on readout protection in target->option bytes->enable readout protection

If there's still errors, check your wiring again

If there's no errors, great!

Click on "Open File" or the button that looks like a blue printer

Open the [esc126_fulldump](https://files.scooterhacking.org/firmware/max/DRV/esc126_fulldump.bin) u downloaded

After that, press CTRL+P or Target->Program & Verify and then click Start

And that's it!

Now to the [second part](https://github.com/timeylies/How-to-convert-a-Ninebot-SNSC-2.2-or-2.3-Scooter/wiki/3:-Second-Part:-Flashing-The-Battery)!