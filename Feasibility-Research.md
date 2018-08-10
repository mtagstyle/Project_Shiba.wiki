# Metrics:
- Feasibilty (1=Ezpz, 5=Moderate, 10=Literally Impossible)
- Cost
- Coolness

## Color vs Single Color

### Single Color Approaches
** Shift Register Driven **
- You can have shift registers directly drive the LEDs
- The MCU supplies addresses at the right times

** Read straight from memory **
- Have a memory IC which contains data about the image
- Have some digital circuit in the middle/FPGA which converts that image a 

| Type        | Pros           | Cons  |
| ------------- |:-------------:| :-----:|
| Single Color | right-aligned |  |
| Multi Color | centered      |    |
