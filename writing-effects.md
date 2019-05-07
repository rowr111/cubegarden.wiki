* effects can be found in led.c
* please make a comment to indicate which effects you have written so that people can ask if they have qs 
# a note about brightness
* The methods that set the LEDs all contain a int8 parameter called 'shift' that is used to dim the brightness of the LEDs - it does so by doing a right bitshift >> (x >> n is like doing x/(2^n)) on the LED color values.
* shift is set to 2 by default, which means the brightness is set to 25% of full brightness. 
* **do not hardcode the shift value** when setting LED colors in your effects - brightness needs to be modified globally during times like charging, change in ambient lighting, etc.  
# accessing sensor data
## accelerometer
## temperature
* can be read using the command analogReadTemperature()
  * returns an int32 which = current temp in milli dec C
* is updated every 0.5s according to the timer event in app-dummy.c
* temperature sensor is inside the CPU chip itself
  * self-heating of the CPU will offset temp, please consider this re min values for any effects.

## microphone
## barometer
## IMU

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