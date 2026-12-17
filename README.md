# SCSI Jackhammer

This is a recreation of the SCSI Jackhammer Nubus card.
The schematics have been reverse engineered and new PCBs were created based on the schematics.
  
![fully populated board](/Jackhammers_populated.jpg)

There are two board versions available. Both variants are identical except for the main SCSI controller chip.
The JackhammerSE has been modified to use the 53C720SE while the other variant uses the 53C720 like the original card.
Functionally both cards are identical. The main difference between the 53C720 and 53C720SE is the lack of differential SCSI interface pins on the 53C720SE.
Differential SCSI is not used on the original Jackhammer so the lack of differential interface on the 53C720SE doesn't matter.

The provided PCB files are licensed under CC-BY-NC-SA - they are not intended for commercial use.  
  
  
  
# Notes on GALs
  
The original GALs have been reverse engineered. The provided JEDEC files have been tested with GAL16V8B-15/GAL20V8B-15 as well as PALCE16V8H-15/PALCEV8H-15.
  
# Notes on Board Files/variants
  
The provided gerber files have been generated using the JLCPCB EAGLE cam job files.
Choose the board variant based on availability of the SCSI controller. 53C720 and 53C720SE are not pin compatible.

The original board has a few unpopulated parts in the termination section as well as in the Vpp supply section for the flash chips.
It looks like the original intention was to be able to switch active termination (DS2105) on and off through a GPIO on the SCSI controller.
The same is true for the Vpp supply to the flash chips. Instead the DS2105 have been left out completely and Vpp was hardwired to 12V on the original card.
On the recreation there is a jumper for Vpp in place that supplies 12V to the flash ROM. Only install that jumper when using 28F-series flash chips.
Leave Vpp jumper open for 29F/39SF-series chips, otherwise the chips will get damaged.
The Jackhammer control panel has the option to flash new ROMs to the card. This has only been confirmed to work with 28F-series chips (I have successfully tested AM28F512 and Intel N28F512)

# Partlist

| Part | Value | Package |
|---|---|---|
| 8BITINTERNAL |  | 50pin IDC male header |
| 16BITSCSICNTRL | 53C720/53C720SE | PQFP208/PQFP160 |
| 40MOSC | 40MHz | DIL14S |
| ADDR/DATAMUX1 | SN74BCT2420 | PLCC-68 |
| ADDR/DATAMUX2 | SN74BCT2420 | PLCC-68 |
| BUSARB | 16V8-15 | PLCC20 |
| BYTESELECT | 16V8-15 | PLCC20 |
| C1 | 47uF/16 tantalum | C/6032-28W |
| C2 | 10uF/16 tantalum | C/6032-28W |
| C3 | 10uF/16 tantalum | C/6032-28W |
| C4 | 100nF ceramic | C1206 |
| C5 | 22uF/25 tantalum | C/6032-28W |
| C6 | 22uF/25 tantalum | C/6032-28W |
| C7 | 100nF ceramic | C1206 |
| C8 | 100nF ceramic | C1206 |
| C9 | 100nF ceramic | C1206 |
| C10 | 47uF/16 tantalum | C/6032-28W |
| C11 | 10uF/10V tantalum | B/3528-21W |
| C12 | 10uF/10V tantalum | B/3528-21W |
| C13 | 10uF/10V tantalum | B/3528-21W |
| C14 | 10uF/10V tantalum | B/3528-21W |
| C15 | 10uF/10V tantalum | B/3528-21W |
| C16 | 10uF/10V tantalum | B/3528-21W |
| C17 | 10uF/10V tantalum | B/3528-21W |
| C18 | 10uF/10V tantalum | B/3528-21W |
| C19 | 10uF/10V tantalum | B/3528-21W |
| C20 | 10uF/10V tantalum | B/3528-21W |
| C21 | 10uF/10V tantalum | B/3528-21W |
| C22 | 10uF/10V tantalum | B/3528-21W |
| C23 | 100nF ceramic | C1206 |
| C24 | 100nF ceramic | C1206 |
| C25 | 100nF ceramic | C1206 |
| C26 | 100nF ceramic | C1206 |
| C27 | 100nF ceramic | C1206 |
| C28 | 100nF ceramic | C1206 |
| C29 | 100nF ceramic | C1206 |
| C30 | 100nF ceramic | C1206 |
| C31 | 100nF ceramic | C1206 |
| C32 | 100nF ceramic | C1206 |
| C33 | 100nF ceramic | C1206 |
| C34 | 100nF ceramic | C1206 |
| C35 | 100nF ceramic | C1206 |
| C36 | 100nF ceramic | C1206 |
| C37 | 10nF ceramic | C1206 |
| C38 | 10nF ceramic | C1206 |
| C39 | 10nF ceramic | C1206 |
| C40 | 10nF ceramic | C1206 |
| C41 | 10nF ceramic | C1206 |
| C42 | 10nF ceramic | C1206 |
| C43 | 10nF ceramic | C1206 |
| C44 | 10nF ceramic | C1206 |
| C45 | 10nF ceramic | C1206 |
| C46 | 10nF ceramic | C1206 |
| C47 | 10nF ceramic | C1206 |
| C48 | 10nF ceramic | C1206 |
| C49 | 10nF ceramic | C1206 |
| D1 | 1N5817 | DIODE_SMB |
| D2 | 1N5817 | DIODE_SMB |
| DECODEADDR | 16V8-15 | PLCC20 |
| DTERM1 | DS2105 | SO16W |
| DTERM2 | DS2105 | SO16W |
| DTERM3 | DS2105 | SO16W |
| EXT | 68pin D-type RCPT | |
| F1 | 1A | 6032-28W |
| FLASH1 | 28F512/39SF010 | PLCC32 |
| FLASH2 | 28F512/39SF010 | PLCC32 |
| INT | 68pin D-type RCPT | |
| INVRT | 74F04 | SO14 |
| L1 | 100uH | 0207/10 |
| L2 | 100uH | 0207/10 |
| L3 | ferrite | 0207/10 |
| L4 | ferrite | 0207/10 |
| LOCALDECODE | 74F521 | SO20 |
| MASTERADDR | 16V8-15 | PLCC20 |
| MEMADDR | 16V8-15 | PLCC20 |
| NUBUSCONNECTOR | DIN41612 96pin ABC male connector |  |
| NUBUSINTERFACECTL | SN74ACT2440 | PLCC-68 |
| Q1 | (unpop) | SOT23-BEC |
| Q2 | (unpop) | TO252 |
| R1 | 121 | R1206 |
| R2 | 154 | R1206 |
| R3 | 1k | R1206 |
| R4 | 1k | R1206 |
| R5 | 1k | R1206 |
| R6 | 1k | R1206 |
| R7 | 1k | R1206 |
| R8 | 1k | R1206 |
| R9 | 1k | R1206 |
| R10 | 1k | R1206 |
| R11 | 1k | R1206 |
| R12 | 1k | R1206 |
| R13 | 1k | R1206 |
| R14 | 1k | R1206 |
| SLAVEADDR | 16V8-15 | PLCC20 |
| SRAM1 | 32Kx8 | SOJ28/3 |
| SRAM2 | 32Kx8 | SOJ28/3 |
| SRAM3 | 32Kx8 | SOJ28/3 |
| SRAM4 | 32Kx8 | SOJ28/3 |
| STERM/ACK | 20V8-15 | PLCC-28 |
| TERM8.1 | 110 | RN-10 |
| TERM8.2 | 110 | RN-10 |
| TERM16 | 110 | RN-10 |
| VREG | LM317MABDT | DPACK |

