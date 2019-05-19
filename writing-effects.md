* effects can be found in led.c
* please make a comment to indicate which effects you have written so that people can ask if they have qs 
# a note about brightness
* The methods that set the LEDs all contain a int8 parameter called 'shift' that is used to dim the brightness of the LEDs - it does so by doing a right bitshift >> (x >> n is like doing x/(2^n)) on the LED color values.
* shift is set to 2 by default, which means the brightness is set to 25% of full brightness. 
* **do not hardcode the shift value** when setting LED colors in your effects - brightness needs to be modified globally during times like charging, change in ambient lighting, etc.  
# accessing sensor data
## accelerometer
### current accel values in x, y, and z directions
* these values are provided by the IMU (does gyro and accel)
* to get accelerometer values:
  * ``#include "gyro.h"`` at the top of your file if it isn't there already.
  * use the struct ``accel_data`` as the variable type you'll populate with accel data: ``struct accel_data data;``
  * then call this function to populate the xyz accel values: ``gyro_Get_X_Axes(&data);``
    * X in this case stands for accelerometer!
  * data.x, data.y, and data.z contain values in G * 1000.  
### freefall detection
* this is also detected by the IMU, so you must ``#include "gyro.h"``
* this is already included in led.h, there is an int variable called 'bumped' that gets set to 1 whenever freefall is detected.
  * after doing ``if(bumped)`` don't forget to reset bumped = 0 at some point.

## temperature
* can be read using the command analogReadTemperature()
  * returns an int32 which = current temp in milli dec C
* is updated every 0.5s according to the timer event in app-dummy.c
* temperature sensor is inside the CPU chip itself
  * self-heating of the CPU will offset temp, please consider this re min values for any effects.

## microphone
## barometer
* barometer readings are done by a thread in main.c (reading this on your own will cause undue work on the processor!)
  * ``baro_avg`` is obtained by averaging ``BARO_HISTORY`` number of readings
    * if you are using ``baro_avg`` you must also check that ``baro_avg_valid == 1``.  This means that the full number of readings have been taken (this will take a little bit after startup).
  * when the next reading is ``BARO_CHANGE_SENSITIVITY`` (in mPa) outside of ``baro_avg``, ``pressureChanged()`` is called in the led file.
* the static variable ``pressure_changed`` in led.c will be set to 1.  This is what you use to determine if pressure changed abruptly!
  * you must reset this value to 0 yourself.

## gyro
### single tap detection
* single tap (or smack?) of the cube will trigger an event that calls the method ``singletap()`` in led.c.  
  * This will then set the static variable ``singletapped`` in led.c to 1.  This is what you use to determine if someone smacked the cube once.
    * you must reset this value to 0 yourself.
* tap (both single and double tap) has a sensitivity setting, it is LSM6DS3_TAP_THRESHOLD_MID_LOW by default.

# paging from badges
There is a command line option to let you simulate a page - type 'page'

When you page, it raises a radio_page event, which is handled by method handle_radio_page in orchard-app.c

handle_radio_page:
* sets the effect to be used during paging (it uses the name of the effect, not the method name)
* calls radioPagePopup in paging.c
  * this used to do some UI stuff but it doesn't any more now that the UI is gone
  * it sleeps for PAGE_DISPLAY_MS, which is currently set to 3500ms.  During this time the page effect will be running.
* sets everything back to the previous lighting effect.

# troubleshooting tips
If you want to print to the console, you do it like this:
* chprintf(stream, "%f\n\r", floating_point_number);
* chprintf(stream, "%d\n\r", decimal_number);
* chprintf(stream, "%s\n\r", string_thing);