# keyboard

I dont know what to call it so lets call it "keeb" because thats the name  of  the guide

This was my first keyboard , apart from my macropad ,the keyboard took 3 times , more on that on my Journal

## Features
- Us keyboard
- Del key with fn + Backspace
- 75 %
- Made with lots of hate and Caffeine
- Rotary Encoder
## How to assemble
First you go to jlcpcb and uplood the gerber files, i recommend black pcb colors
Then you go to Aliexpress and order all the parts from the BOM

In the meantime while it ships you start printing the Case,if your Printer is too small , half it or you can order it off print legion

Once everything is ready , you grab some solder and an iron , i recommend leaded solder makes it easier,firstly take your pi pico and add the  male pins,then put it trough and solder everything and snap off its legs outside

Then take your diodes,and turn the board around ,make sure the diodes are pointing  down in orientation and solder them,snap off its legs 

Then take your switchs,turn the board around and pit them all in and solder them one by one 

Last but not least ,add the rotary encoder and solder it

Also add the Stabalizers , watch a tiktok to put them togehter

put the ready board in the case add heated inserts and screw it together

add the key caps and youre done with assembly:D

## How to Software 
Set the Pi Pico to its Bootloader and connect it to your pc  take the uf2 zip and unzip , 

move the file to the pi labelled usb driver

thats it have fun! 


## Picture Gallary
![3 Folders](Images/projectsfolder.jpeg)
![Schematic in the first folder](Images/schem1.jpeg)
![Schematic in the second folder](Images/schem2.jpeg)
![Schematic in the third folder](Images/schem3.jpeg)
![pcb](Images/pcb.jpeg)
![Cad software showing a keyboard](Images/IMG_1937.PNG)


![Assembled CAD](https://cdn.hackclub.com/01a18887-d47a-75a1-879c-eb23f7ed05d4/img_2142.png)


## Bill of Materials

| Item | QNT | Price | Link | Details |
| --- | --- | --- | --- | --- |
| Switches | 162 | 20.41 * 2 = 40.82 EUR + 5 EUR Duties = 51.57 USD | [AliExpress](https://a.aliexpress.com/_EJTCEpM) | AKKO v3 pro cream blue |
| Keycaps | 1 set | 17.69 EUR + 5 EUR Duty = 22.96 EUR = 25.86 USD | [AliExpress](https://a.aliexpress.com/_Eyr32DU) | Cuul MC keycaps |
| Diodes | 200 | €7.14 incl. 19% VAT + €6.88 shipping allocation = €14.02 = $15.80 | [TME](https://www.tme.eu/de/details/1n4148-dio/universaldioden-tht/diotec-semiconductor/1n4148) | Diotec Semiconductor 1N4148 |
| Rotary Encoder | 2 | €2.62 incl. 19% VAT + €2.52 shipping allocation = €5.14 = $5.79 | [TME](https://www.tme.eu/de/details/ec11e20-20p20c-sw/inkrementale-encoder/sr-passives/) | SR Passives EC11E20-20P20C-SW |
| Orpheus Pico | 2 | 3.05 * 2 + duties 5 EUR = 9.10 | [AliExpress](https://a.aliexpress.com/_ExrMmQe) | In reality, it is a knockoff Pi Pico |
| PCB | | $37.39 USD = €33.19 | | |
| MX Stab | | €4.29 + €5.00 EU duties = €9.29 = $10.47 USD | [AliExpress](https://a.aliexpress.com/_EvFZN90) | |
| **AliExpress Total** | | **€78.39 = $88.30 USD** | | |
| **TME Total** | | **€16.43 = $18.51 USD** | | |
| **JLCPCB Total** | | **$37.39 USD = €33.19** | | |
| **Grand Total** | | **€128.01 = $144.20 USD** | | |
