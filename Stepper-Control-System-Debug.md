## Rules
* **Turn the power off before the robot hits anything or unplugs itself!**
* Turn the power off before unplugging or plugging wires in, especially between motors and motor controllers as this could break the controller.

## Debug Hints
* If the stepper is noisy (electrically or sound)
   * Ensure grounds are connected, all ground should be the same, but specifically check the Arduino and motor controller
   * Ensure none of the 4 stepper wires are touching

## Safe procedures
### Turning steppers
Contrary to what some may say, turning an unpowered stepper will not break it. The magnetic field between the coils and motor core will merely create a current and power the motor controllers, but unsurprisingly they were designed with this in mind.
### Plugging in wires
When plugging a stepper in there are 4 wires. Should everyone follow standard practice the two on the left are connected, and the two on the right are connected (please follow this practice). You can check this with a multimeter by testing for conductivity. The wires that are connected are a coil and are both plugged into either "A" or "B" pins on the Big Easy Motor Controller. It doesn't matter if the coil wires are backwards on A as they are repeatedly cycled between positive and negative. The other coil's wires plug into the other "A" or "B" pins. If the coils plugged into "A" and "B" are swapped it will simply run the motor in reverse. **Turn the power off before adjusting wiring as failing to do so could damage controllers.**
### Voltage
Steppers do not require an exact voltage, the process of choosing a voltage can be more of an estimation. Higher voltages will increase the motors maximum speed. You can safely ignore the voltage rating listed for the stepper as the purpose of the stepper driver is to lower the voltage as the current in the motor reaches its limit. It is therefore important to adjust the current potentiometer on the driver, but this does not need to be super exact either, just start low and turn it up, there will be a sweet spot where the motor sounds healthy. Note the voltage is limited by the stepper driver voltage rating (8v - 35v for Big Easy Motor Controller). 

Note: The diablo motor controller is not a stepper driver, its not really meant to drive steppers, but that is what we are using it for so it does not have this ability. When plugged into the Nema 23 stepper it has shown to only work at 12v.

### Heat
The steppers and controllers will get hot. They are designed with this in mind. A stepper that is too hot will not ruin it, unless it gets so hot it melts the outer casing which is very unlikely as that would need to be ~ 100 degrees Celsius.

### Torque
Keep in mind the torque curve of a stepper. [Here is the Nema 23 Curve.](https://www.omc-stepperonline.com/download/23HS22-2804S-HG50_Torque_Curve.pdf) Slower speeds provide more torque, so if it is struggling to lift use a slower speed. If you are working on the steppers at a low level, the speed is adjusted by adjusting the step delay (higher delays result in slower speeds).

### Rosserial Errors
**Error opening serial: [Errno 16] could not open port /dev/ttyACM0: [Errno 16] Device or resource busy: '/dev/ttyACM0'**

The Jetson is setting up the Arduino, just wait a bit.

**Unable to sync with device; possible link problem or link software version mismatch such as hydro rosserial_python with groovy Arduino**

I believe this has something to do with a subscriber or publisher buffer size. I have not figured out the exact cause, but I have found shutting down the roscore node and starting it again may fix the issue.