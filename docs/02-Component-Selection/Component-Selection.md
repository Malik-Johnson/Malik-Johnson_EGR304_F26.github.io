---
title: Component Selection 
---


**Temperature Display**

| **Solution**                                                                                                                                                                                      | **Pros**                                                                                                                                    | **Cons**                                                                                            |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| ![](https://github.com/Malik-Johnson/Malik-Johnson_EGR304_F26.github.io/blob/4f361ddb375bfe533aa342fa749cd71daeca9f48/docs/02-Component-Selection/Screenshot%202026-10-16%20201300.png)<br>\* Option 1. <br>\* MDOB064048AV-WI Midas OLED Screen <br>$8.08/each<br>[link to product](https://www.digikey.com/en/products/detail/newhaven-display-intl/NHD-C160100DIZ-FSW-FBW/1885694)                 | \* Inexpensive<br>\* Uses a simple 2-Pin I2C Interface <br>\* High Contrast                                               | \* Low Resolution Screen<br>\* Undersized. |
| ![](https://github.com/Malik-Johnson/Malik-Johnson_EGR304_F26.github.io/blob/4f361ddb375bfe533aa342fa749cd71daeca9f48/docs/02-Component-Selection/Screenshot%202026-10-16%20201219.png)<br>\* Option 2. <br>\* NHD-C160100DIZ-FSW-FBW Newhaven LCD Screen <br>\* $23.53/each <br>\* [link to product](https://www.digikey.com/en/products/detail/newhaven-display-intl/NHD-C160100DIZ-FSW-FBW/1885694) | \* Color Display <br>  | * More expensive <br>\* Complex Interface <br>  \* Low Contrast <br>                                                       |
| ![](https://github.com/Malik-Johnson/Malik-Johnson_EGR304_F26.github.io/blob/9669d95a7cbe4a25266fef32f7eef1af62ab8985/docs/02-Component-Selection/Screenshot%202026-10-16%20201146.png)<br>\* Option 3. <br>\* AES152296A00-2.66ENRS Orient E-Paper Screen <br>\* $10.22/each <br>\* [link to product](https://www.digikey.com/en/products/detail/orient-display/AES152296A00-2-66ENRS/15198689) | \* Low Power <br> \* Perfect Size <br>  | * Complex Interface <br>                                                       |

**Choice:** Option 1: MDOB064048AV-WI Midas OLED Screen

**Rationale:** The choice is really between the first and last options; the LCD screen is simply overkill for the project's needs. And between those two options, while the E-paper display has its appeal especially with its on-component ram, perfect size for the envisioned project, and low power consumption, the OLED screen's simpler control setup and high-contrast screen make for a better tradeoff, especially as its max power draw is lower than the E-paper's (20 mA vs 25 mA, though the E-paper's power draw is intermittent, hence the lower overall consumption). 

**Power**

| **Solution**                                                                                                                                                                                      | **Pros**                                                                                                                                    | **Cons**                                                                                            |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| ![](https://github.com/Malik-Johnson/Malik-Johnson_EGR304_F26.github.io/blob/068ad33b2fadea41c83c6d2015ecc3be340b076b/docs/02-Component-Selection/296~T03B~NDE~3_sml.webp )<br>\* Option 1. <br>\* LM7912CT/NOPB Texas Instruments <br>\* $1.61/each <br>\* [link to product](https://www.digikey.com/en/products/detail/texas-instruments/LM7912CT-NOPB/6355) | \* Low Quiescent Current <br>  | \* More expensive <br> \* Inverting Output                                                       |
| ![](https://github.com/Malik-Johnson/Malik-Johnson_EGR304_F26.github.io/blob/98f03fb2129f2c43e5555453af140a9edb874e14/docs/02-Component-Selection/296~Z03A~~3_sml(200x200).webp)<br>\* Option 2. <br>\* LM78L12ACZ/NOPB Texas Instruments <br>$0.6/each<br> [link to product](https://www.digikey.com/en/products/detail/texas-instruments/LM78L12ACZ-NOPB/6341) | \* Inexpensive<br> \* Small | \*. High Dropout Voltage  |
| ![](https://github.com/Malik-Johnson/Malik-Johnson_EGR304_F26.github.io/blob/068ad33b2fadea41c83c6d2015ecc3be340b076b/docs/02-Component-Selection/497~TO220-3TO220AB~~3_sml.webp)<br>\* Option 2. <br>\* L7812CV SMTMicroelectronics <br>\* $1.21/each <br>\* [link to product](https://www.digikey.com/en/products/detail/stmicroelectronics/L7812CV/585973) | \* High Current Capabilities <br>  | \* More expensive <br> \* High Quiescent Current                                                       |


**Choice:** Option 1: L7812CV SMTMicroelectronics

**Rationale:** The second option is out of the running since it lacks the output current to support the screen, leaving it between the first and last options. However, since the first option is slightly more expensive than the third and the difference in performance between the two is pretty negligible (Quiescent current is essentially a non-factor for our purposes), the third is the best choice.


**Microcontroller MCC Configuration**

The microcontroller will interface with my system through the use of the GPIO (general-purpose-input/output, used to control the debug LED) ports, in particular RE0 (Output, LED control), RB1 (Output, H-bridge control), RB2 (Output, H-bridge control), RF6 (Input, push-button),RF5 (Input, push-button),RF4 (Input, push-button), and RF0 (Input, communication with partner boards).

**H-Bridge**

<img src="https://raw.githubusercontent.com/Malik-Johnson/Malik-Johnson_EGR304_F26.github.io/refs/heads/main/docs/02-Component-Selection/Screenshot%202026-12-07%20194014.png"></img>

After the pivot to a fan/DC motor as the actuator, an H-bridge became necessary to control and regulate the power and direction of the motor. Below is pictured the chosen H-bridge device, the FN8100N (12-DIPH-300). It was selected for its wide voltage range (1.8-9V) that fit perfectly within the preexisting board setup and for its availability as a component that did not require untimely shipping delays. Above is an image of the FN8100N, taken directly from its datasheet. 

**Fan Motor**

Unfortunately, due to time constraints, it was not possible to find a select choice of motor that fits our needs precisely; nor is it possible to describe the advanced characteristics of the motor device used as the selected motor came from salvage from a previous (3+ years) project and has no visible trademark, product number, or name. 

**Component Summary Table**

| Major Non-Passive Component | Role | Product Name/Link |
|-----------------------------|----------------------------|-------------------------|
| Linear Voltage Regulator | Provide consistent 5V power to components | [L7812CV](https://www.st.com/content/ccc/resource/technical/document/datasheet/41/4f/b3/b0/12/d4/47/88/CD00000444.pdf/files/CD00000444.pdf/jcr:content/translations/en.CD00000444.pdf) |
| H-Bridge | Provide control mechanisms for the DC motor |[FAN8100N](https://rocelec.widen.net/view/pdf/1pizbjqffm/FAIRS23777-1.pdf?t.download=true&u=5oefqw) |
| DC Motor| Primary actuator and fan| N/A, scrap found on the floor |

