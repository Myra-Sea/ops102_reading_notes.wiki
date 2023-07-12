# **Startup Sequences and BIOS**

***

Familiarity with BIOS is important to computer industry professionals, especially within IT support roles, because of the low-level, basic information it can provide about how a computer is functioning.  The important role it plays in a computer's configuration makes it a building block subject matter for any professional education about manipulating computers, including when hacking them.  Access to the BIOS allows major changes to fundamental processes within the computer.  For example, within BIOS, motherboard features can be disables or changes can be made to the firmware software that control the hardware. Familiarity with the booting process allows for manipulations such as erasing passwords via resetting the CMOS memory (removing the battery or using the jumper).  Additionally, the need for a password to access certain features can be set up within BIOS, and a secure boot can be accessed thru BIOS to avoid any malware and other unauthorized software that might have infected a computer.  Virtualization can also be enabled within the BIOS, allowing for remote control of a virtual copy of that computer.

<br><Br>

### Abbreviations

**_BIOS_** = Basic Input Output System
* BIOS is software stored on a tiny chip on the motherboard.  It initializes the computer's hardware, checks to make sure all components are connected correctly, and loads the computer's operating system in RAM.  It is Firmware (see below).

<br>

**_POST_** = Power On Self Test
* The Power On Self Test is the computer's self diagnostic that the BIOS automatically runs when the computer boots up in order to check that all of the hardware components are connected and functioning properly before the operating system loads.  The POST then locates the operating system, runs a series of tests on it, and (if everything checks out as functioning correctly) loads the operating system.

<br>

_**CMOS**_ = Complementary Metal-Oxide-Semiconductor
* It is a type of fabrication process technology used when designing and manufacturing integrated circuits so that they have low power consumption, high integration density (i.e lots of transistors can be packed into a very small area), and a high level of noise immunity.  The CMOS can also be referred to as a Real-Time Clock.

<br><br>

### Related Terminology
**_Firmware_** = Low-level language (example: C) software stored in non-volatile memory chips.  It serves as the permanent, fundamental level operating system to provide lowest level control and function specific to the hardware platform being used.  It is the essential set of instructions the computer uses when booting up and controlling device drivers and prioritizing power management.  Since it is specific to the device's hardware, it is supplied by the device manufacturer.

**_CMOS memory chip_** = A chip on the motherboard that stores the tiny amount of memory needed for the BIOS.  That content consists of the current time/date, the types of disc drives installed and other basic hardware components/settings (for example, the processing power or the amount of RAM memory installed), and the booting up sequence.  The CMOS memory would be volatile without the CMOS battery.  Therefore, the CMOS memory can be wiped clean and reset simply by removing/reinserting (i.e. replacing) the CMOS battery.

**_CMOS battery_** = A flat, coin-shaped battery that enables the CMOS memory chip to store the BIOS settings as non-volatile memory because it (this battery) provides power to the CMOS chip even when the computer is switched off. The computer can not function, can't turn on, without a CMOS battery.

**_CMOS jumper_** = A small, 3 pin switch-like device on the motherboard near the CMOS battery.  It has a plastic cap labelled "Clear" or "Reset" or an equivalent word. The CMOS jumper can be used to reset the CMOS memory without removing the CMOS battery.  Doing so involves moving the jumper from one set of pins to another.  The process is usually outlined in detail within a motherboard's instruction manual.

<br><br>

### What Happens During a Computer's Booting Up Process
The electricity from the wall flows to the CPU, which converts it and redistributes it to everything else attached to the motherboard, including the CMOS battery.  The CMOS battery powers the BIOS, which performs all of the fundamental system checks and processes.  Those include checking the status of the power supply to the computer, checking the status/presence of essential internal components, checking the status/presence of external peripheral devices (for example, a keyboard or mouse), loading the device drivers, locating the operating system, and storing the operating system in RAM.  If everything checks out fine, then the BIOS starts the computer's operating system.  The booting process ends once the operating system is fully operating on its own.  It is the operating system that provides the log in screen and desktop GUI to the user.

There are two possible boot modes:

1. Legacy

1. UEFI

The type of motherboard being used will determine which mode to use, but it is oftentimes the UEFI mode, since that is the newest, most modern mode.  Toggling between the two modes within BIOS can sometimes fix compatibility problems.

<Br><Br>

### Things I want to know more about

What was the information about the start up sequence of a computer that the Future Learn link was supposed to teach us?  The webpage linked to within the assignment comes up as empty other than a message saying "There has been a critical error on this website."

The Boot Prowler lemming sprite (and the simple words) seen in the assigned video are adorable as a harmless seeming example of how a virus can be spread.  The mechanics appear as if it might be a very simple virus for the creator to have made.  The video makes me curious to learn more about how that virus was written.


<br><Br>

### Links to Related Webpages & Videos
* [Learn Computer Science - BIOS and CMOS](https://www.learncomputerscienceonline.com/bios/)

* [GeeksforGeeks - What happens when we turn on a computer?](https://www.geeksforgeeks.org/what-happens-when-we-turn-on-computer/)

* [Video - Prowler Boot Sector Virus](https://www.youtube.com/watch?v=fSL4J0zhMcY)


