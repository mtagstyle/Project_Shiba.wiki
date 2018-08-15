# Metrics:
- Feasibilty (1=Ezpz, 5=Moderate, 10=Literally Impossible)
- Cost
- Coolness

## Color vs Single Color

### Single Color Approaches
**Drive straight from MCU**
- Duh
- Drive from a transistor
- You probably dont have enough GPIOs

**Shift Register Driven** 
- You can have shift registers directly drive the LEDs
- The image is stored in the MCU's memory
- The MCU supplies addresses at the right times to the shift register
- Shift register sends digital high or low to turn off/on LEDs

**Read straight from memory**
- Have a memory IC which contains value of the LED at a certain position
- Depending of the position of the LED strip, there will be some digital circuit which will read through the RAM at points in time
- This requires an FPGA or digital circuit in the center

### Multi-Color Approaches
**Use a dedicated PWM driver**
- These ICs accept an I2C/SPI input and output a PWM signal out GPIOs which can be used to drive LEDs
- I've already printed a board doing this
![PWM Driver Circuit](https://github.com/mtagstyle/Project_Shiba/blob/master/media/LED_Pwm.PNG)

| Type        | Pros           | Cons  |
| ------------- |:-------------:| :-----:|
| Single Color | right-aligned |  |
| Multi Color | centered      |    |
