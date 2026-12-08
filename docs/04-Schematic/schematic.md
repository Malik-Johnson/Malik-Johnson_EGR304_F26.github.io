---
title: Schematic
---

## Overview

The schematic shown below (available as a pdf [*here*](https://github.com/Malik-Johnson/Malik-Johnson_EGR304_F26.github.io/blob/f050ba1e122a580a4748bf8db7af8ea2e5a9b434/docs/04-Schematic/HS-Subsystem-MJ-Schematic2.pdf) and archived [*here*](https://github.com/Malik-Johnson/Malik-Johnson_EGR304_F26.github.io/blob/f050ba1e122a580a4748bf8db7af8ea2e5a9b434/docs/06-PCB-Design/HS-Subsystem-MJ-Archive.zip) is designed to support the user-interaction features of the HeatSmith device, featuring the digital user interface and the heat alarm speaker. The buttons are attached to pull-up resistors to support software on the Curiosity Nano device, while the DC Motor's FWD and REV lines are attached to the SDA and SCL lines, respectively. The H-Bridge's (and therefore the motor's) power is tied to 5V in series with a 0.1 uF capacitor. These changes from the schematic were needed to actualize the modified fan design. The buttons are also usable as debugging features, alongside the debug LED and the internal Curiosity Nano LED (tied to RE0). The design's power comes from two linear voltage regulators attached to a coaxial power connection (presumably connected through a DC adapted to an outlet) and the design connects to the sensors by means of an 8-pin ribbon connection (though only the digital pins, 1 and 2, are in use).

<img src="https://raw.githubusercontent.com/Malik-Johnson/Malik-Johnson_EGR304_F26.github.io/f050ba1e122a580a4748bf8db7af8ea2e5a9b434/docs/04-Schematic/HS-Subsystem-MJ.svg"></img>
**Figure above:** Showing the schematic in question.
