Real world conditions may vary and cause effects to either be triggered too easily, not easily enough, or have a non-beautiful result.

Therefore, there are constants we can modify from the master badge in order to adjust all the cubes at once to have more pleasing settings.  

Currently modifiable from the master badge:
* cfg_dBbkgd
  * amount in dB used as the low threshold for dB effects
  * userconfig files
  * 50 is default
  * UI: 'Tune Cubes', app-tune.c
* cfg_dBmax
  * amount in dB used as the high threshold for dB effects
  * userconfig files
  * 90 is default
  * UI: 'Tune Cubes', app-tune.c
* cfg_pressuretrig
  * amount in mPa use to trigger an indication that pressure has changed suddenly
  * userconfig files 
  * 60 mPa is default
  * UI: 'Tune Cubes', app-tune.c
* cfg_bright_thresh
  * first battery level brightness threshold after which dimming will be forced by 1 shift
  * 3750 is default
  * userconfig files
  * UI: 'settings', app-rad.c
* cfg_bright_thresh2
  * second battery level brightness threshold after which dimming will be forced by 2 shift
  * 3650 is default
  * UI: 'settings', app-rad.c
* cfg_bright_thresh3
  * third battery level brightness threshold after which dimming will be forced by 3 shift
  * 3550 is default
  * userconfig files
  * UI: 'settings', app-rad.c
* cfg_autoadv
  * time in minutes after which the pattern will be advanced to the next persistent pattern (as per master badge duration settings on each )
  * 0 = do not auto advance, manual mode
  * 0 is default
  * userconfig files (ONLY ON MASTER BADGE)
  * UI: 'settings', app-rad.c

Other modifiable constants:
* EFFECT_SEND_DUP
  * led.h (master badge ONLY)
  * number of times to resend effect for effect auto advance
* EFFECT_SEND_DUP_DELAY
  * led.h (master cube ONLY)
  * delay between sending effect retries for effect auto advance
* cube_layout
  * led.c
  * determines cube layout for the layout offset (used in a few patterns like dropbounce and rainbowblast)
  * 3 is default (donut/semicircle pattern) (1 = rows of 5 cubes, 2 = rows of 10 cubes)
* cube_count 
  * led.c
  * number of cubes when determining layout (used in a few patterns like dropbounce and rainbowblast)
  * 50 is default
  * TODO: update this to use whatever the cube count is and not hard code it
* numOfBaseHsvColors
  * led.c
  * number of colors to use when generating colors for confetti pulse (wanted it to limit to a set number of colors)
  * 8 is default
* TIME_PING_MAX_WAIT
  * led.h
  * ms that a cube will wait before forcing safety mode (theft deterrent)
  * 180000 is default
* EFFECTS_REDRAW_MS
  * led.h
  * wait between running the effects thread
  * 35 ms is default
* MAX_ASSIGNABLE_ADDRESS
  * address.h
  * max number of addresses (ids) for cubes
  * default is 253 
  * 254 and 255 are reserved
* baton related constants in baton.h:
  * MAX_ACTUAL_CUBES 
    * 50 (will be) default  
  * BATON_PASS_WAIT 200  // how long to wait in ms during a baton pass to sample responses
  * BATON_HOLDER_INTERVAL 2000  // time between baton holder broadcast pings
  * BATON_RADIO_ACK_DUP 3   // define how many times packets are resent by default
  * BATON_RADIO_ACK_DUP_DELAY 27 // time in milliseconds to wait between resending dups

* BARO_HISTORY (number of readings use to determine the current avg barometric pressure)
  * 32 is default
* tap and double-tap sensitivity (gyro)
  * LSM6DS3_TAP_THRESHOLD_MID_LOW is default