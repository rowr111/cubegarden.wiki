## general architecture notes
The cubes are running code that's based on the BM17 heart badges, although we've added/changed a decent amount of the functionality. There is always a thread that's running the current lighting effect - it's continually calling the effect's method, which then updates the LEDs based on the current state of various variables. There are also other threads that are doing things like continually monitoring the barometric pressure and getting values from the gyro, so that the effect methods do not need to do these things and can just read static variable values.

Lighting effects can be persistent, or temporary - the length of the effect is defined within the effect.

The cubes can run independently but can also be sent radio commands via a 'master badge' - a BM17 heart badge that has been modified to work with the cubegarden.

The master badge sends out a timing message regularly that the cubes all use to sync the 'loop' variable, which is one of the main variables used to determine stuff in effects. The master badge can also change the pattern of all the cubes at once (this is currently not completely effective due to the nature of the communication - the command may need to be sent multiple times to get all the cubes to change).

The master badge can also change the brightness setting of all the cubes - you can of course change the brightness within a pattern, but there is global brightness setting we use as well, to help with battery life. Your own brightness setting operates within the range set by the global brightness limit (called 'shift', bc it does a bit shift on the brightness setting).

The master badge also does a few more things - it can change some parameters used by the effects - for example, we have a min dB and max dB threshold setting - if you are doing an effect that relies on dB, if you are near an art car or just hanging out in playa somewhere you might want these settings to be different.  

Lastly, the master badge is in charge of controlling something we're calling a trigger - for example, if you want a particular effect to occur when a certain number of cubes are currently being drummed on by people, the master badge will receive messages from each cube and when enough messages have been received within a specified time frame, it will trigger a special temporary effect.

The way the master badge sends its requests out is to forward a shell command via radio that the cubes will pick up and execute.

## physical layout
cubegarden consists of 50 translucent cubes set out loosely radiating around a focal point (we are planning to use the seating area known as the library).  Cubes can also be taken ad hoc to other locations.

Currently there are three possible layout configurations.
* doughnut (radiating out from the library) (this is the default/assumed)
* 5 cube row grid
* 10 cube row grid

## cube lighting effects
### base effects
The cubes will have a pleasing gentle base lighting effect.
* more than one base effect option seems good, more than five seems like overkill
* one of the base effects will be a dB reactive effect
* the base effect can also be changed by the button on the bottom of the cube

### interactions that can trigger an effect
Interactions with the cubes can either alter the base effect (light intensity, effect speed, change of color) or trigger a temporary effect in the cube.
#### Existing interactions include (but are not limited to):
* tilting the cube
* tapping on the cube
* raising/lowering the cube
* sitting on the cube
* sound near the cube

### one-off cubes
There could also be one off cubes or cube lens modules with additional sensors that can trigger their own special effects.
#### Ideas include:
* PIR sensor to detect motion (lens module only)
* heart rate sensor causing a cube or all cubes to beat along with the wearer's heartbeat.

## master badge/controlling all the cubes
The library will not only be a vantage point from which to enjoy the cubes, but be the location of a master badge (the 2017 interactive lighting badges designed by bunnie) modified to enable us to send specific controls to all the cubes.

### master badge features
* silently send a sync ping to ensure all cubes' effects are synced
* allow you to change the cubes' effects
* allow you to change the cubes' global brightness setting
* allow you to change constants that affect range/responsiveness of effects to sensors
* accumulate trigger requests that will then trigger a temporary feature.