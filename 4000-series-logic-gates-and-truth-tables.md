### Logic gate IC's:

Although it is possible to make your own logic gates using basic components such as transistors and resistors it is usually easier and cheaper to uses dedicated IC's ([integrated circuit](https://en.wikipedia.org/wiki/Integrated_circuit)). A integrated circuit is a semiconductor that is designed to perform a very specific function, for example a 555 timer IC is designed to generate a very stable oscillating signal with the help of some basic passive components like resistors and capacitors. 

During this workshop we will work with logic gate ic's. The logic gates we will use all belong to the same family: [the 4000 series](https://en.wikipedia.org/wiki/4000-series_integrated_circuits). All logic gates that belong to this family work together (they operate at the same voltage, and the in and outputs can be connected together without the need of other components[*](https://en.wikipedia.org/wiki/Fan-out)). The 4000 series logic gates can be split into 3 groups: 

* 4 channel 2 input gates
* 3 channel 3 input gates
* 2 channel 4 input gates

We will be using the 4 channel 2 input variants. Meaning that every IC holds 4 logic gates, each with 2 inputs and one output.

All IC's have the same pinout:

![DIP14 package](https://toshiba.semicon-storage.com/shared/pkgimage/Logic_Package_Dim_DIP14.gif)


* Pin 1: GATE 1, INPUT X
* Pin 2: GATE 1, INPUT Y
* Pin 3: GATE 1, OUTPUT Z
* Pin 4: GATE 2, OUTPUT Z
* Pin 5: GATE 2, INPUT Y
* Pin 6: GATE 2, INPUT X
* Pin 7: VSS (ground)

* Pin 8: GATE 3, INPUT X
* Pin 9: GATE 3, INPUT Y
* Pin 10: GATE 3, OUTPUT Z
* Pin 11: GATE 4, OUTPUT Z
* Pin 12: GATE 4, INPUT Y
* Pin 13: GATE 4, INPUT X
* Pin 14: VDD (+6v)




# **You can choose between the following IC's:**

## CD4070BE:

Exclusive-OR gate

![](https://www.circuitstoday.com/wp-content/uploads/2010/04/X-OR-Gate-Truth-Table.jpg)

[CD4070BE Datasheet](https://www.ti.com/lit/ds/symlink/cd4070b.pdf?HQS=dis-dk-null-digikeymode-dsf-pf-null-wwe&ts=1615659046184)

## CD4077BE:

Exclusive-NOR gate

![](https://www.circuitstoday.com/wp-content/uploads/2010/04/X-NOR-Gate-Truth-Table.jpg)

[CD4077BE Datasheet](https://www.ti.com/lit/ds/symlink/cd4070b.pdf?HQS=dis-dk-null-digikeymode-dsf-pf-null-wwe&ts=1615659046184)

## CD4071BE:

OR gate

![](https://www.circuitstoday.com/wp-content/uploads/2010/04/2-Input-OR-Gate-Truth-Table.jpg)

[CD4071BE datasheet](https://www.ti.com/lit/ds/symlink/cd4071b.pdf?HQS=dis-dk-null-digikeymode-dsf-pf-null-wwe&ts=1615659379053)

## CD4001BE:

NOR gate

![](https://www.circuitstoday.com/wp-content/uploads/2010/04/2-Input-NOR-Gate-Truth-Table.jpg)

[CD4001BE Datasheet](https://www.ti.com/lit/ds/symlink/cd4001b.pdf?HQS=dis-dk-null-digikeymode-dsf-pf-null-wwe&ts=1615659447169)

## CD4011BE

NAND gate

![](https://www.circuitstoday.com/wp-content/uploads/2010/04/2-Input-NAND-Gate-Truth-Table.jpg)

[CD4011BE Datasheet](https://www.ti.com/lit/ds/symlink/cd4011b.pdf?HQS=dis-dk-null-digikeymode-dsf-pf-null-wwe&ts=1615659503653)

## CD4081BE

AND gate

![](https://www.circuitstoday.com/wp-content/uploads/2010/04/2-Input-AND-Gate-Truth-Table.jpg)

[CD4081BE Datasheet](https://www.ti.com/lit/ds/symlink/cd4073b.pdf?HQS=dis-dk-null-digikeymode-dsf-pf-null-wwe&ts=1615659548499)

