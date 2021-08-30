# BattleBitsWorkshop wiki! 

- [BattleBitsWorkshop wiki!](#battlebitsworkshop-wiki)
    - [Contents of the package & tools needed](#contents-of-the-package--tools-needed)
  - [Step-by-step guide:](#step-by-step-guide)
    - [Soldering the Light Dependant Resistors (LDRs / Photoresistors)](#soldering-the-light-dependant-resistors-ldrs--photoresistors)
    - [Soldering the eight warm white Light Emitting Diodes (LEDs)](#soldering-the-eight-warm-white-light-emitting-diodes-leds)
    - [Soldering DIP-14 sockets](#soldering-dip-14-sockets)
    - [Soldering the pin headers](#soldering-the-pin-headers)
    - [Soldering On/Off switch](#soldering-onoff-switch)
    - [9v battery connector](#9v-battery-connector)
    - [Placing the logic gates](#placing-the-logic-gates)
    - [First time powering the circuit](#first-time-powering-the-circuit)

### Contents of the package & tools needed

**Your kit should contain the following items:** 

1. 2 x Wheels 
2. 1 x Wheel base 
3. 1 x White wire
4.  2 x 50mm o-ring
5.  1 x Battle Bit PCB 
6.  1 x 9V battery
7.  3 x Logic gates (AND, OR, NOT)
8.  2 x Dip-14 socket
9.  8 x 5mm warm white LED 
10. 8 x LDR ( Light Dependent Resistor) 
11. 4 x m3 30 mm bolts
12. 4 x m3 10 mm bolts
13. 1 x m3 18 mm bolt
14. 9 x m3 hex nuts 
15. 15 x 6 pin female Headers
16. [ 2 x Yellow Gear Motors](https://media.digikey.com/pdf/Data%20Sheets/Seeed%20Technology/114090050_Web.pdf)
17. 1 x On/Off switch
18. 1 x 9v battery connector

<!-- Afbeelding van de onderdelen -->
<!-- IMG_0024 -->

![image](http://iboibelings.nl/BattleBitsWorkshop/second_workshop/selected/kitje.jpg?v8)

**Tools Needed:**

* Soldering iron and a damp sponge to clean soldering iron
* Soldering tin
* Set of small screwdrivers
* Couple of pliers
* Stanley knife/utility knife


**Tools you can get from Jelle and Ibo**
* IC extractor 
* 9V battery
* Jumper wires
* Different logic gates (see "Advanced logic gates" )

<!-- Afbeelding van de tools -->
<!-- IMG_0029 -->

![image](http://iboibelings.nl/BattleBitsWorkshop/second_workshop/selected/IMG_0029.JPG?v8)


***

##  Step-by-step guide: 

This is a detailed manual for assembling the Battle Bit. If something is unclear, feel free to ask Ibo or Jelle!

### Soldering the Light Dependant Resistors (LDRs / Photoresistors)
A Light Depentent Resistor is a kind of variable resistor. The resistance of this device changes with the amount of light that hits it. The LDR that is supplied in the kit is the 5528 LDR. It has a negative resistance coëfficiënt meaning the resistance **decreases** when the amount of light **increases**

**Materials:**
  * Battle Bit PCB
  * 8 x LDR
<!-- IMG_0031 -->

![image](http://iboibelings.nl/BattleBitsWorkshop/second_workshop/selected/ldrandboard.jpg?v8)

**Steps:**
* 1: Bend the legs of four of the LDRs. LDRs don't have a polarity so it doesn't matter which way you bend them.

![image](http://iboibelings.nl/BattleBitsWorkshop/second_workshop/selected/ldr.jpg?v8)
* 2:  Place the LDRs in de following way:
<!-- ![image](http://iboibelings.nl/BattleBitsWorkshop/second_workshop/selected/20210824_113542.jpg?v8) -->
<!-- deze foto bewerken -->
![image](http://iboibelings.nl/BattleBitsWorkshop/second_workshop/selected/20210824_113131.jpg?v8)
![image](http://iboibelings.nl/BattleBitsWorkshop/second_workshop/selected/20210830_114524.jpg?v8)
* 3: Solder one of the legs of each LDR

![image](http://iboibelings.nl/BattleBitsWorkshop/second_workshop/selected/20210824_112047.jpg?v8)
* 4: Flip the PCB over and check if the LDRs are flat on the pcb (if there is a gab you can reheat the solder joint and push the LDR through the holes a bit more
* 5: Solder the other legs

![image](http://iboibelings.nl/BattleBitsWorkshop/second_workshop/selected/20210824_112128.jpg?v8) 
![image](http://iboibelings.nl/BattleBitsWorkshop/second_workshop/selected/20210824_112518.jpg?v8)
* 6: Trim the legs of the LDRs

![image](http://iboibelings.nl/BattleBitsWorkshop/second_workshop/selected/20210824_112303.jpg?v8)

---

### Soldering the eight warm white Light Emitting Diodes (LEDs)

Light Emitting Diodes are a type of diode that emit light when a current is passed through the device. In contrast to incandescent light sources the resistance of a LED **decreased** when the temperature **increases**. To use a LED we either need to use a constant current source or we need to place a resistor in series with the LED. We also need to consider that a LED has a **polarity**. The longest leg of the LED is the **anode**, meaning that it should be connected to the **positive** side of the circuit. The shortest leg of the LED is the **cathode** and needs to be connected to the **negative** side of the circuit. 

**Materials:**
  * Battle Bit PCB
  * 8 x LED

![image](http://iboibelings.nl/BattleBitsWorkshop/second_workshop/selected/20210824_114100.jpg?v8)

**Steps:**
  * 1: Bend the legs of the LEDs, 4 with the **cathode** and 4 with the **anode** on the right

![image](http://iboibelings.nl/BattleBitsWorkshop/second_workshop/selected/20210824_114356.jpg?v8)
  * 2: Place the LEDs on the PCB as shown on the picture. **Make sure the polarity is correct!** 

<!-- ![image](http://iboibelings.nl/BattleBitsWorkshop/second_workshop/selected/20210824_114742.jpg?v8) -->
![image](http://iboibelings.nl/BattleBitsWorkshop/second_workshop/selected/20210824_114826.jpg?v8)
<!-- ![image](http://iboibelings.nl/BattleBitsWorkshop/second_workshop/selected/20210824_114829.jpg?v8) -->
  * 3: Solder one pin of each LED

![image](http://iboibelings.nl/BattleBitsWorkshop/second_workshop/selected/20210824_114958.jpg?v8)
  * 4: Check if the LEDs are laying flat on the PCB and solder the rest of the pins

![image](http://iboibelings.nl/BattleBitsWorkshop/second_workshop/selected/20210824_115007.jpg?v8)
  * 5: Trim the legs of the soldered LEDs

![image](http://iboibelings.nl/BattleBitsWorkshop/second_workshop/selected/20210824_115208.jpg?v8) 
  * 6: Now make sure your board looks like this:

![image](http://iboibelings.nl/BattleBitsWorkshop/second_workshop/selected/20210824_115257.jpg?v8)

---

### Soldering DIP-14 sockets
In order the place the logic gates we need to install the ic sockets first. Different types of devices come in different types of physical appearances e.g. **packages**. The logic gates that we use have a are of the DIP (Dual-inline package) kind and have 14 pins. That's why we have to install a DIP-14 socket.

**Materials:**
  * Battle Bit PCB
  * 2 x DIP-14 socket

![image](http://iboibelings.nl/BattleBitsWorkshop/second_workshop/selected/20210824_115433.jpg?v8)

**Steps:**

  * 1: Place the sockets on the PCB. **Make sure the notch of the socket is facing forwards**

![image](http://iboibelings.nl/BattleBitsWorkshop/second_workshop/selected/20210824_1154522.jpg?v8)
  * 2: Solder two diagonal pins of the sockets (e.g. pin 1 and 8)

![image](http://iboibelings.nl/BattleBitsWorkshop/second_workshop/selected/20210824_115726.jpg?v8)
![image](http://iboibelings.nl/BattleBitsWorkshop/second_workshop/selected/20210824_115730.jpg?v8)
  * 3: Check if the socket is laying flat on the PCB

![image](http://iboibelings.nl/BattleBitsWorkshop/second_workshop/selected/20210824_115911.jpg?v8)
  * 4: Solder all other pins

![image](http://iboibelings.nl/BattleBitsWorkshop/second_workshop/selected/20210824_115951.jpg?v8)

---
### Soldering the pin headers
**Pinheaders** are often used to make connections between different PCBs or between different parts of a circuit. The pinheaders of the Battle Bit PCB allow you to make connections between the in- and outputs of the logic gates and thus allow you to program the PCB. 

**Materials:**
  * Battle Bit PCB
  * 15 x 6 pin female headers

![image](http://iboibelings.nl/BattleBitsWorkshop/second_workshop/selected/20210824_120317.jpg?v8)

**Steps:**
  * 1: Place all 15 headers

![image](http://iboibelings.nl/BattleBitsWorkshop/second_workshop/selected/boardwitharrows.jpg?v)
  * 2: Flip the PCB upside down. If you place something flat on top of the PCB and press it down while you flip the PCB upside down the headers won't fall out

![image](http://iboibelings.nl/BattleBitsWorkshop/second_workshop/selected/20210824_121017.jpg?v8)
  * 3: Solder one pin of each header

![image](http://iboibelings.nl/BattleBitsWorkshop/second_workshop/selected/20210824_121101.jpg?v8)
  * 4: Check if all headers are perpendicular to the PCB

![image](http://iboibelings.nl/BattleBitsWorkshop/second_workshop/selected/20210824_121300.jpg?v8)
  * 5: Solder all other pins

![image](http://iboibelings.nl/BattleBitsWorkshop/second_workshop/selected/20210824_121324.jpg?v8)
  * 6: Now the board should look like this:

![image](http://iboibelings.nl/BattleBitsWorkshop/second_workshop/selected/20210824_121708.jpg?v8)

---

###  Soldering On/Off switch

**Materials:**
  * Battle Bit PCB
  * 1 x On/Off switch

![image](http://iboibelings.nl/BattleBitsWorkshop/second_workshop/selected/20210824_121807.jpg?v8)

**Steps:**
  * 1: Place the switch: 

![image](http://iboibelings.nl/BattleBitsWorkshop/second_workshop/selected/20210824_121823.jpg?v8)
![image](http://iboibelings.nl/BattleBitsWorkshop/second_workshop/selected/20210824_121835.jpg?v8)
  * 2: Solder the pins on the board

![image](http://iboibelings.nl/BattleBitsWorkshop/second_workshop/selected/20210824_121900.jpg?v8)

---

### 9v battery connector

**Materials:**
  * Battle Bit PCB
  * 1 x 9v battery connector

![image](http://iboibelings.nl/BattleBitsWorkshop/second_workshop/selected/20210824_121935.jpg?v8)

**Steps:**
  * 1: Bend the cable of the connector as shown on the image

![image](http://iboibelings.nl/BattleBitsWorkshop/second_workshop/selected/20210824_122218.jpg?v8)
  * 2: Cut the wires as shown on the image

![image](http://iboibelings.nl/BattleBitsWorkshop/second_workshop/selected/20210824_122232.jpg?v8)
  * 3: Strip the ends of the wires

![image](http://iboibelings.nl/BattleBitsWorkshop/second_workshop/selected/20210824_122300.jpg?v8)
  * 4: Apply a little bit of soldering tin on the exposed ends (this process is called tinning)

![image](http://iboibelings.nl/BattleBitsWorkshop/second_workshop/selected/20210824_122321.jpg?v8)
  * 5: Push the exposed ends through the holes on the PCB (indicated by 'red wire' and 'black wire' label)

![image](http://iboibelings.nl/BattleBitsWorkshop/second_workshop/selected/20210824_122421.jpg?v8)
  * 6: Solder the wires to the PCB

![image](http://iboibelings.nl/BattleBitsWorkshop/second_workshop/selected/20210824_122443.jpg?v8)

  * 7: Your board should now look like this:

![image](http://iboibelings.nl/BattleBitsWorkshop/second_workshop/selected/20210824_122459.jpg?v8)

---

### Placing the logic gates

The logic gates are the brains of the Battle Bit. In the kit you will find three different logic gates. All the logic gates have their own name e.g. SN74HCT08N. To find out what kind of logic gate you have you can refer to the **7400 series logic gate and truth tables** page. On that page you can also find out more about the logic gates and check out the **datasheets**.

![image](http://iboibelings.nl/BattleBitsWorkshop/second_workshop/selected/20210824_122619.jpg?v8)

**Materials:**
* Battle Bit PCB
* 3 x Logic gates (AND, OR, NOT)

![image](http://iboibelings.nl/BattleBitsWorkshop/second_workshop/selected/20210824_123236.jpg?v8)

**Steps:**
  * 1: Use a flat surface to bend the legs of the logic gates in a 90 degree angle

![image](http://iboibelings.nl/BattleBitsWorkshop/second_workshop/selected/20210824_122653.jpg?v8)
![image](http://iboibelings.nl/BattleBitsWorkshop/second_workshop/selected/20210824_123103.jpg?v8)

  * 2: Carefully push the logic gate into the socket. **Make sure the notch of the IC is facing forwards, also make sure all legs are in the correct holes!**

![image](http://iboibelings.nl/BattleBitsWorkshop/second_workshop/selected/20210824_123413.jpg?v8)
![image](http://iboibelings.nl/BattleBitsWorkshop/second_workshop/selected/IC-gif.gif?v8)

---

### First time powering the circuit

**Materials:**
* Battle Bit PCB
* 1 x 9v battery

![image](http://iboibelings.nl/BattleBitsWorkshop/second_workshop/selected/20210824_123449.jpg?v8)

**Steps:**
  * 1: **Make sure that the on/off switch is set to "0"**
  * 2: Connect the 9v battery

![image](http://iboibelings.nl/BattleBitsWorkshop/second_workshop/selected/20210824_123536.jpg?v8)
  * 3: You can now flick the on/off switch to "1"

![image](http://iboibelings.nl/BattleBitsWorkshop/second_workshop/selected/20210824_123621.jpg?v8)
![image](http://iboibelings.nl/BattleBitsWorkshop/second_workshop/selected/20210824_123642.jpg?v8)
  * 4: If everything is working properly, depending on your logic gates either all or half of the small LEDS should light up: **If nothing happens or if the magic blue smoke is escaping from the components something went horribly wrong** 

  * 5: If the PCB is working properly you can call yourself an expert and maybe help some of your fellow students that have difficulty

---



