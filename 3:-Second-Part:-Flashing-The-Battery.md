
### Taking it apart
_This is the hardest step of this entire wiki_

Since you may have already taken out the battery from the first part, you should have the battery already

This is the battery we'll be focusing on:

![Image](https://github.com/timeylies/How-to-convert-a-Ninebot-SNSC-2.2-or-2.3-Scooter/blob/main/images/theBattery.jpeg)

You have to remove every screw you see, you push out of the metal case, and you should get this

![Image](https://github.com/timeylies/How-to-convert-a-Ninebot-SNSC-2.2-or-2.3-Scooter/blob/main/images/theBatteryOutOfTheCase.jpg)

Take out the screws you see circled on ^this^ image

After taking the top out, you should get this

![Image](https://github.com/timeylies/How-to-convert-a-Ninebot-SNSC-2.2-or-2.3-Scooter/blob/main/images/insideTheBattery.jpg)

Take out the screws labeled in circles

_Here comes the hard part_

Pry out the battery from the plastic case

Be careful not to break any of the BMS wires

After taking the actual battery out, flip it up to the side where you see a lot of wires and if there is silicon, remove it

You should have this:

![Image](https://github.com/timeylies/How-to-convert-a-Ninebot-SNSC-2.2-or-2.3-Scooter/blob/main/images/theBmsOfTheBattery.jpg)

After making sure you see the BMS, disconnect the BMS wires and connect the pins from the BMS to the ST-Link shown in the diagram:

![Image](https://github.com/timeylies/How-to-convert-a-Ninebot-SNSC-2.2-or-2.3-Scooter/blob/main/images/connectionsToTheBMS.jpg)

After that, now we have to flash it

### Flashing it

On Your PC, Download and run [STVP](https://www.st.com/en/development-tools/stvp-stm32.html)

After that, Connect Your ST-Link

Click this button and select the options below:

![Image](https://github.com/timeylies/How-to-convert-a-Ninebot-SNSC-2.2-or-2.3-Scooter/blob/main/images/stvpFirstPart.jpg)

![Image](https://github.com/timeylies/How-to-convert-a-Ninebot-SNSC-2.2-or-2.3-Scooter/blob/main/images/stvpSecondPart.png)

Click the Read All button and change the tab to Data Memory

![Image](https://github.com/timeylies/How-to-convert-a-Ninebot-SNSC-2.2-or-2.3-Scooter/blob/main/images/stvpThirdPart.jpg)

![Image](https://github.com/timeylies/How-to-convert-a-Ninebot-SNSC-2.2-or-2.3-Scooter/blob/main/images/stvpFourthPart.jpg)

![Image](https://github.com/timeylies/How-to-convert-a-Ninebot-SNSC-2.2-or-2.3-Scooter/blob/main/images/stvpFifthPart.jpg)

Save it somewhere SAFE:

![Image](https://github.com/timeylies/How-to-convert-a-Ninebot-SNSC-2.2-or-2.3-Scooter/blob/main/images/stvpSixthPart.png)

Make sure it says this in the log:

![Image](https://github.com/timeylies/How-to-convert-a-Ninebot-SNSC-2.2-or-2.3-Scooter/blob/main/images/stvpSeventhPart.jpg)

## **Go to The Program Tab and Click File->Open and open [bms134_fulldump.hex](https://files.scooterhacking.org/firmware/max/BMS/bms134_fulldump.hex)**

After Opening, Click "Program", Make sure You're in the Program Tab before clicking this button:

![Image](https://github.com/timeylies/How-to-convert-a-Ninebot-SNSC-2.2-or-2.3-Scooter/blob/main/images/stvpEighthPart.jpg)

Make sure it says this in the log after clicking "Program" :

![Image](https://github.com/timeylies/How-to-convert-a-Ninebot-SNSC-2.2-or-2.3-Scooter/blob/main/images/stvpNinthPart.png)

And there you go, the battery's flashed!

Just put everything back in the same way it was taken out.

Now onto [Rewiring](https://github.com/timeylies/How-to-convert-a-Ninebot-SNSC-2.2-or-2.3-Scooter/wiki/4:-Third-Part:-Rewiring)












