## EDIT 2: Some scooters already come with a dashboard, which means you don’t have to follow this part, just make sure you flash the dashboard, there’s plenty of guides online, such as [this one](https://www.scooterhacking.org/forum/viewtopic.php?t=266)

## EDIT: You shouldn't rely on this part of the guide since it's been years since i converted a scoot and im not sure how i rewired it, you should use this wiring diagram to help you, just know that the dash needs 5v, and it doesn't use the UART connections that the scoot comes with: 
![Image](https://github.com/timeylies/How-to-convert-a-Ninebot-SNSC-2.2-or-2.3-Scooter/blob/main/images/wiring-diagram.png)

A better version of the wiring diagram above made by [Martin](https://github.com/GM3322):

![Image](https://github.com/timeylies/How-to-convert-a-Ninebot-SNSC-2.2-or-2.3-Scooter/blob/main/images/better-wiring-diagram.PNG)

Now we have to rewire to make everything work

# Rewiring the ESC

Since the ESC outputs 36v out the dashboard power wire by default and 1 of the communication pins is not being used, we'll have to rewire

First, grab ur ESC and Strip the dashboard wire coming from the ESC (it's a 7-pin Julet)

![Image](https://github.com/timeylies/How-to-convert-a-Ninebot-SNSC-2.2-or-2.3-Scooter/blob/main/images/escRewiringPart1.jpg)

![Image](https://github.com/timeylies/How-to-convert-a-Ninebot-SNSC-2.2-or-2.3-Scooter/blob/main/images/escRewiringPart2.jpg)

After that follow these steps:

1. Cut and strip the Red wire(36v) from the ESC <--connect and solder--> Cut and strip the Blue wire(5v) from the dashboard

![Image](https://github.com/timeylies/How-to-convert-a-Ninebot-SNSC-2.2-or-2.3-Scooter/blob/main/images/escRewiringPart3.jpg)

![Image](https://github.com/timeylies/How-to-convert-a-Ninebot-SNSC-2.2-or-2.3-Scooter/blob/main/images/escRewiringPart4.jpg)

![Image](https://github.com/timeylies/How-to-convert-a-Ninebot-SNSC-2.2-or-2.3-Scooter/blob/main/images/escRewiringPart5.jpg)

2. Cut and strip the Purple wire(BLE) from the Dashboard <--connect and solder--> Cut and strip the Yellow Wire(RX) from the ESC

![Image](https://github.com/timeylies/How-to-convert-a-Ninebot-SNSC-2.2-or-2.3-Scooter/blob/main/images/escRewiringPart6.jpg)
**^^MAKE SURE IT'S FROM THE DASHBOARD^^**

![Image](https://github.com/timeylies/How-to-convert-a-Ninebot-SNSC-2.2-or-2.3-Scooter/blob/main/images/escRewiringPart7.jpg)
**^^MAKE SURE IT'S FROM THE ESC^^**

![Image](https://github.com/timeylies/How-to-convert-a-Ninebot-SNSC-2.2-or-2.3-Scooter/blob/main/images/escRewiringPart8.jpg)

and tape it all together, making sure all of the cut, stripped and soldered wire has been taped up first

![Image](https://github.com/timeylies/How-to-convert-a-Ninebot-SNSC-2.2-or-2.3-Scooter/blob/main/images/escRewiringPart9.jpg)

and that should be it for the ESC, now to the next part

# Rewiring the dashboard connections

Get the 5-pin julet and the 4-pin julet and follow this text diagram:

1. Strip the Red Wire from the 4-pin  <--connect and solder--> Strip the Red Wire from the 5-pin

2. Strip the Black Wire from the 4-pin <--connect and solder--> Strip the Black Wire from the 5-pin

3. Strip the Green Wire from the 4-pin <--connect and solder--> Strip the Blue Wire from the 5-pin

4. Strip the Yellow Wire from the 4-pin <--connect and solder--> Strip the Green Wire from the 5-pin

and put any other wire to the side since they are not being used (make sure they don't touch)

and that's it, onto the [last part](https://github.com/timeylies/How-to-convert-a-Ninebot-SNSC-2.2-or-2.3-Scooter/wiki/5:-Fourth-and-Last-Part:-Adding-the-new-dashboard), Adding the new dashboard!



