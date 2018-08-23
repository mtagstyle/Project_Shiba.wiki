**20180822 System Components Meeting**

Discussion
1) Single power source vs. multiple power sources
* Factors: Difficulty and cost
* Single power source
* * Powers both the motor and hardware components 
* * Pros: Slip ring: can buy off the shelf and easy to implement, compact, elegant, lots of coupling (physically attached)
* * Cons: Slip ring: Susceptible to wear and tear, less modular, possibly higher power consumption due to regulator
* * Pros: Wireless: Elegant, supports faster speeds than the slip ring, minimal coupling
* * Cons: Wireless: Complicated (way more than the slip ring), expensive
* * Conclusion: Rule out wireless
* Multiple power source
* * One source to power the motor, one to power the hardware
* * Pros: Easier to implement, easier to distribute power through system, modular and easier to troubleshoot, minimal interaction between mechanical and electrical (no coupling)
* * Cons: Weight / balance mechanical side of things, required to manage two sources, possibly dangerous if any battery of some sort is rotating fast
2) LEDs 
* LED strips - see action item
* Individual LEDs (through holes):
* * Pros: Easy to solder, resolution is customizable
* * Cons: Hard to get consistent spacing, requires a separate component to hold the LEDs, difficult to drive compared to an LED strip that has a controller already, > ~1.50 per LED
* Individual LEDs (SMD):
* * Pros: Resolution is customizable, ~50 cents per LED
* * Cons: Harder to solder, requires a separate component to hold the LEDs, difficult to drive compared to an LED strip with a controller already
3) Microcontroller
* Raspberry Pi
* * Pros: Can run many processes at once, supports "plug and play" peripherals
* * Cons: Might be overkill for what we do, might be too "high-level"
* Arduino
* * Pros: Easy to prototype with, scalable, customizable
* * Cons: Requires individual shield / chip for wireless protocol (or use the N5 as a shield), processing power risk
* N5 module
* * Pros: Has ANT/BLE stack, free for us, very small size
* * Cons: Possibly need to develop drivers from scratch, possibly takes a while to set-up tools

Action Items
1) Slip ring vs. battery / multiple power solution 
2) Largest density possible addressable RGB LED strips 
3) Look more into microcontrollers