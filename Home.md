Welcome to the BBots-System wiki!

#  Start up

**1 REQUIREMENTS**

- **Hardware:**
    + Atmel-Ice debugger
    + BBots_System PCB

- **Software:**
    + Atmel Studio
    + Ardunio IDE

- **Firmware Resources:**
    + Atmega16U2 Firmware
    + Atmega328p Bootloader:    optiboot_atmega328.hex

**2 PROGRAMMING MCU´s**
+ **Programming Atmega16U2 Firmware**

*"Arduino-usbserial-atmega16u2-Uno-Rev3.hex"*
  [[(/Arduino\hardware\arduino\avr\firmwares\atmegaxxu2\arduino-usbserial)]]

    FUSES VALUES: 

    LFuse = 0xEF 
    HFuse = 0xD9 
    EFuse = 0xF4 
    Lock byte = 0xCF 

+ **Programming Atmega328p Bootloader:** 

*"optiboot_atmega328.hex"*
[[(/Arduino\hardware\arduino\avr\bootloaders\optiboot)]]
    
    FUSES VALUES: 

    EFuse = 0x05
    HFuse = 0xDE
    LFuse = 0xFF




**3 FIRST STEPS**


#  Features
