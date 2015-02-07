# Second generation
(as found in Tiptoi pen sold in December 2013 in Germany)

## Main controller
Chomptech ZC3202N (in version sold in 2010: ZC3201)  
64-pin LQFP, most probably an ASSP provided by Anyka  
(based on AK10XXL with ARM926EJ-S, 200 MHz, no JTAG)  
<http://www.anyka.com/mcu>  
_It should be possible (to be confirmed!) to start up the pen in a dedicated firmware programming mode by preventing it to read data from flash memory._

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
(in version sold in 2010:  
Hynix HY27UF084G2B  
NAND 4 Gbit (512 Mbit x 8))  
<http://www.farnell.com/datasheets/1641691.pdf>  
_The Chip Enable signal of the flash (pin 9) seems to be driven by general purpose I/O pin 13 (GPIO13 = pin 59) of the main controller. This control signal is accessible on a dedicated test pad on the back side of the PCB._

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
![LED flashing](https://cloud.githubusercontent.com/assets/6303021/5910182/ac68188a-a5b7-11e4-8090-0da07a4374b9.png)  
(measured at the via next to the green cable on the switch PCB)

##USB
The pen shows up with this data when plugged into a Linux PC:

    usb 2-1: new high-speed USB device number 12 using ehci-pci
    usb 2-1: New USB device found, idVendor=2546, idProduct=e301
    usb 2-1: New USB device strings: Mfr=1, Product=2, SerialNumber=3
    usb 2-1: Product: tiptoi
    usb 2-1: Manufacturer: tiptoi
    usb 2-1: SerialNumber: USB 2.0
    usb-storage 2-1:1.0: USB Mass Storage device detected
    scsi12 : usb-storage 2-1:1.0
    scsi 12:0:0:0: Direct-Access     Tiptoi   ZC3202N          V1.0 PQ: 0 ANSI: 2
    sd 12:0:0:0: Attached scsi generic sg3 type 0
    sd 12:0:0:0: [sdd] 3608576 512-byte logical blocks: (1.84 GB/1.72 GiB)
    sd 12:0:0:0: [sdd] Write Protect is off
    sd 12:0:0:0: [sdd] Mode Sense: 0b 00 00 08
    sd 12:0:0:0: [sdd] No Caching mode page found
    sd 12:0:0:0: [sdd] Assuming drive cache: write through
    sd 12:0:0:0: [sdd] No Caching mode page found
    sd 12:0:0:0: [sdd] Assuming drive cache: write through
    sdd:
    sd 12:0:0:0: [sdd] No Caching mode page found
    sd 12:0:0:0: [sdd] Assuming drive cache: write through
    sd 12:0:0:0: [sdd] Attached SCSI removable disk

***


![PCB overview](https://cloud.githubusercontent.com/assets/6303021/5909915/28065c3e-a5b5-11e4-84c3-bcb93c5d6bab.jpg)

![left part of PCB](https://cloud.githubusercontent.com/assets/6303021/5909955/8dec3a1e-a5b5-11e4-9ec2-7ce338ac11a9.jpg)

![right part of PCB](https://cloud.githubusercontent.com/assets/6303021/5909970/b113b6fc-a5b5-11e4-8fbd-47c433c06f64.jpg)

![back side of PCB](https://cloud.githubusercontent.com/assets/6303021/6091853/051aae6e-aec0-11e4-95d3-6fd14e4cb3ee.jpg)


***


# First generation
(as found in Tiptoi pen sold in 2010 in Germany)
That model is labeled "Tiptoi, 2010.3.26, 1391A4".
The PCB has a different layout ans partly other components.
DIC print is difficult to read because of glue. Most parts have been identifed:

* Main processor:
  64-pin LQFP, Chomptech ZC3201
  (instead of Chomptech ZC3202N)
* NAND Flash:
  4Gbit (512Mx8bit) NAND Flash HY27UF084G2B
  (instead of 16GBit)
* EEPROM:
  2 Kbit (256 x 8 bit) SERIAL EEPROM (FM24C02B)
  (same)
* a ZC90 (without B)
* a 8891UL audio amplifier
  (alldatasheet specifies two versions: 1.0W and 2.0 W;
  1.0 W seems more plausible
* bad speaker 8 Ohm, 0.3W
* Quartz: nothing to read on this
* Sonix, LQFP48, type not readable

Voltage could be 3.3V. The NAND falsh likes that, the audio amp takes from 2.5V to 5.5V. Two
LR03/AAA with 1.5V each fit into that theory. There seems to be now voltage converter as an IC, maybe that IC with the four pins (C33H; 33 = 3.3V?)?

There are obvious test pads but two big interlaxer connects.
