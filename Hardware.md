# Overview

Here's a list of the hardware revision that have been seen so far. See below for further details.

<sub>Feature/Model</sub> | <sub>A4         | <sub>B5           | <sub>B6 (2GB)     | <sub>B6 (4GB)   |
-----------------------|-------------------|-------------------|-------------------|-----------------|
<sub>**Date**          | <sub>2010.3.26    | <sub>2010.11.29   | <sub>2012.2.14    | <sub>2012.2.14  |
<sub>**Revision**      | <sub>1391A4       | <sub>1391B5       | <sub>1391B6       | <sub>1391B6     | <sub>**Controller**  | <sub>ZC3201       | <sub>ZC3202N      | <sub>ZC3202N      | <sub>ZC3202N      |
<sub>**Flash size**    | <sub>512MB        | <sub>512MB        | <sub>2GB          | <sub>4GB        |
<sub>**Flash type**  | <sub>HY27UF084G2B | <sub>HY27UF084G2B | <sub>H27UAG8T2BTR | <sub>MT29F32G08CBACA |
<sub>**EEPROM**        | <sub>FM24C02B     | <sub>FM24C02B     | <sub>FM24C02B     | <sub>FM24C02B   |
<sub>**Encryption IC** | <sub>ZC90         | <sub>ZC90         | <sub>ZC90B        | <sub>ZC90B      |
<sub>**Amplifier**     | <sub>8891UL       |                   | <sub>8891UL       | <sub>8891UL     |
<sub>**Speaker**       | <sub>8 Ohm, 0.3 W |                   |                   |                 |
<sub>**OID Decoder**   |         | <sub>SN9P601FG-301     |<sub>SN9P601FG-301 | <sub>SN9P601FG-301   |
<sub>**S/N**           | <sub>AB......<br> G0......     | <sub>AD......          | <sub>CA......?<br> CC......     | <sub>DD......?|


# Revision B6 (4GB)
This model features 3.64 GB usable memory and is the currently sold model.  
If possible, please provide further hardware details.  

Serial numbers of Revision C start with ???  

There seem to be no changes from Revision B except the two times larger flash memory.

## Flash Memory
Micron 29F32G08CBACA  
NAND 32 Gbit (32 Gbit x 8)  
<http://www.micron.com/parts/nand-flash/mass-storage/mt29f32g08cbacawp>  

![front side of PCB](https://cloud.githubusercontent.com/assets/6303021/6306394/88476610-b933-11e4-946e-32baa63ea3ab.jpg)  
![back side of PCB](https://cloud.githubusercontent.com/assets/6303021/6306397/94943b5a-b933-11e4-9d2a-180674618de8.jpg)  

***


# Revision B6 (2GB)
(as found in Tiptoi pen sold in December 2013 in Germany)  
This model features 1.71 GB usable memory and is labeled "Tiptoi, 2012.2.14, 1391B6".

Serial numbers of Revision B start with "CD".

## Main controller
Chomptech ZC3202N (in version sold in 2010: ZC3201)  
64-pin LQFP, most probably an SoC provided by Anyka based on AK11XX with ARM926EJ-S core    
<http://www.anyka.com/en/productInfo.aspx?id=77>  

## OID 1.5 image decoder
Sonix SN9P601FG-301  
LQFP48, crystal/RC, LVD & LDO built in, 2-wire interface V2 data output  
<http://www.sonix.com.tw/sonix/oid15.jsp>  
(documentation about the OID2.0 version, SN9P701FG, can be found easily on the Internet)  

7 test vias next to Sonix SN9P601FG-301:  
(via 1 = located next to the tip of the pen)  
Via 1: 3.4 V when powered on; very slowly discharging from about 300 mV after power-off  
Via 2: 3.4 V spikes of 7.6 ms in 1.0 s period; 900 ms high after power-on  
Via 3: I²C data to EEPROM (SDA)  
Via 4: I²C clock to EEPROM (SCL)   
Via 5: GND  
Via 6: 2.0 V when powered on  
Via 7: 3.4 V when powered on  

![I2C data transmission to EEPROM](https://cloud.githubusercontent.com/assets/6303021/5927382/6a7fdeec-a672-11e4-83b9-9b2712ca2bf4.png)  
yellow: via 4 (SCL), blue: via 3 (SDA)  

## OID 1.5 sensor module
Sonix SNM9S102C2000B (not yet confirmed by IC marking)  
0 - 35° reading angle, 8-bit ADC, 7000 Lux  
<http://www.sonix.com.tw/sonix/oid15.jsp>

## Encryption IC
Chomptech ZC90B (in version sold in 2010: ZC90)  
unknown spec  
Pin 1: VDD (3.2 V)  
Pin 2: constant low  
Pin 3: constant low  
Pin 4: data transmission after power-on and when LED is flashing  
Pin 5: analog spike after power-on  
Pin 6: constant low  
Pin 7: data transmission after power-on and when LED is flashing  
Pin 8: constant low, probably GND  

![ZC90B - Pin 4](https://cloud.githubusercontent.com/assets/6303021/5910076/cbf5a0a6-a5b6-11e4-9ee6-3108a1c4f2c1.png)
![ZC90B - Pin 7](https://cloud.githubusercontent.com/assets/6303021/5910108/204bb050-a5b7-11e4-86dd-d9112a0e1b91.png)  
first: pin 4, second: pin 7

## Flash Memory
Hynix H27UAG8T2BTR  
NAND 16 Gbit (2 Gbit x 8)  
<http://www.farnell.com/datasheets/1641691.pdf>  
The Chip Enable signal of the flash (pin 9) seems to be driven by general purpose I/O pin 13 (GPIO13 = pin 59) of the main controller. This control signal is accessible on a dedicated test pad on the back side of the PCB. Pinning to "high" prevents that the flash is read.

## EEPROM
Shanghai Fudan Microelectronics FM24C02B  
2 Kbit (256 x 8 bit)  
<http://www.fmsh.com/xqitadmin/uploadFiles/20120306113321.pdf>  
The first 48 bytes of the EEPROM content are read once about 2 s after power-on (probably for reading of OID configuration data).  

## Audio Amplifier
8891UL  
1.0 Watt

## Quartz
12.000 MHz

## Power button LED
36-ms flashes with a period of 10.34 s  
(measured at the via next to the green cable on the switch PCB)

***


![PCB overview](https://cloud.githubusercontent.com/assets/6303021/5909915/28065c3e-a5b5-11e4-84c3-bcb93c5d6bab.jpg)

![left part of PCB](https://cloud.githubusercontent.com/assets/6303021/5909955/8dec3a1e-a5b5-11e4-9ec2-7ce338ac11a9.jpg)

![right part of PCB](https://cloud.githubusercontent.com/assets/6303021/5909970/b113b6fc-a5b5-11e4-8fbd-47c433c06f64.jpg)

![back side of PCB](https://cloud.githubusercontent.com/assets/6303021/6091853/051aae6e-aec0-11e4-95d3-6fd14e4cb3ee.jpg)

***

# Revision B5
* "1391B5", "2010.11.29"
*
* Flash: HY27UF084G2B (like Revision A4)
* Controller: ZC3202N (like Revision B6)
* ZC90 (like Revision A4)
* EEPROM 24C02
* OID 1.5 Decoder SN9P601FG-301
* S/N: AD......
* FW-Version: N0038



# Revision A4
(as found in Tiptoi pen sold in 2010 in Germany)  
This model features 464 MB usable memory and is labeled "Tiptoi, 2010.3.26, 1391A4".

Serial numbers of Revision A start with "AB" or "G0".

The PCB has a different layout and partly different components.
Most parts have been identifed:

* Main processor Chomptech ZC3201  
  64-pin LQFP
* NAND Flash HY27UF084G2B  
  512 MB (512 Mbit x 8)
* E2PROM FM24C02B  
  2 Kbit (256 bit x 8)  
* Encryption IC ZC90 (without B)
* Audio amplifier 8891UL
* Speaker 8 Ohm, 0.3 W
* Quartz (no marking visible)
* Sonix OID 1.5 image decoder  
  LQFP48 (marking not readable)

There are obvious test pads and two big vias.