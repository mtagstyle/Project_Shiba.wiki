# Metrics:
- Feasibilty (5=Ezpz, 3=Moderate, 1=Literally Impossible)
- Cost (1=Expensive, 5=Cheapest)
- Coolness

## Single Color vs Multi Color

### Single Color Approaches
**Drive straight from MCU**
* Duh
* Drive from a transistor
* You probably dont have enough GPIOs
* Lose CPU processing power

**Shift Register Driven** 
* You can have shift registers directly drive the LEDs
* The image is stored in the MCU's memory
* The MCU supplies addresses at the right times to the shift register
* Shift register sends digital high or low to turn off/on LEDs

**Read straight from memory**
* Have a memory IC which contains value of the LED at a certain position
* Depending of the position of the LED strip, there will be some digital circuit which will read through the RAM at points in time
* This requires an FPGA or digital circuit in the center

### Multi-Color Approaches
**Use a dedicated PWM driver**
* These ICs accept an I2C/SPI input and output a PWM signal out GPIOs which can be used to drive LEDs
* I've already printed a board doing this
* I did some more math, and now I have concerns about processing bandwidth if we use RGB@15FPS
![PWM Driver Circuit](https://github.com/mtagstyle/Project_Shiba/blob/master/media/LED_Pwm.PNG)

### Single Color vs Multicolor Tally

| Metric        | Single-Color | Multi-Color |
| ------------- |:-------------:| :-----:    |
| Feasibility   |      4        |     3      |
| Cost          |      4        |     2      |
| Coolness      |      2        |     4      |
| **Total**     |      **10**   |    **9**   |

## 3D vs 2D

### 2D Approaches
**Spinning PCB**

A PCB containing a strip of LEDs is attached to a motor where a circular image is formed via persistence of vision. A sensor is attached to monitor the revolutions per minute. Given the revolutions per minute, we can get the period (How long it takes for a full cycle).

Then, over that 1 cycle, and with a predetermined image resolution, we will know how long to flash the LEDs for in order to show 1 segment of the image.

https://www.youtube.com/watch?v=p_9SHP0tumA

|Example (Still)           |  Example (In Motion) |
|:-------------------------:|:-------------------------:|
|![](https://github.com/mtagstyle/Project_Shiba/blob/master/media/2dStill.png) | ![](https://github.com/mtagstyle/Project_Shiba/blob/master/media/2dSpinninng.png)|

* Easy to show text/ascii
* Hard to show an image
* Easy to balance
* Small form factor/lightweight

### 3D Approaches
**Spinning PCB (Cylinder)**

Same concept as the 2D approach, but the LED strip is mounted upwards so that when it spins, it forms a cylinder instead of a circle. 

https://www.youtube.com/watch?v=EA_QExRYVTU

|Example (Still)           |  Example (In Motion) |
|:-------------------------:|:-------------------------:|
|![](https://github.com/mtagstyle/Project_Shiba/blob/master/media/cylinder_still.PNG) | ![](https://github.com/mtagstyle/Project_Shiba/blob/master/media/Cylinder_Moving.PNG)|

* Just as easy to show text/ascii
* Easy to show an image
* Probably hard to balance
* Probably heavier/larger

**Spinning PCB (Globe)**

Same concept as the cylinder, but the LED strip is curved to form an ARC instead of being straight.

https://www.youtube.com/watch?v=EA_QExRYVTU

|Example (Still)           |  Example (In Motion) |
|:-------------------------:|:-------------------------:|
|![](https://github.com/mtagstyle/Project_Shiba/blob/master/media/Globe_Still.PNG) | ![](https://github.com/mtagstyle/Project_Shiba/blob/master/media/Globe_Spinning.PNG)|

* All specs same as cylinder
* Potentially easier to balance than the cylinder (Center of mass is more towards the center)
* Except much harder to work around a curved LED strip (Implying curved PCB)

| Metric        | 2D            |         3D |
| ------------- |:-------------:| :-----:    |
| Feasibility   |3 (Easier Mechanical)   |     3 (Easier Software) |
| Cost          |      4        |     3      |
| Coolness      |      4        |     5      |
| **Total**     |      **11**   |    **11**   |
