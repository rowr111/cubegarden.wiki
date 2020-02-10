# Intro

This page serves as a starting point for topics of discussion for cubegarden 2.0

# Goals / User journeys
* **(KY)** We want to be able to bring cubes on our bikes and build a disco dance floor wherever we go
* **(KY)** We want to encourage staggering towers of cube
* **(KY)** We don't to eliminate the job of daily charging for cubes
* **(KY)** Sonic runway. But with cubes. And 2D instead of 1D. (aka sound reactivity + see the sound move + somewhat evenly spaced cubes)
* **(JC)** We want the cubes to invite play even when we aren't around or here isn't music playing 
* **(JC)** We want to build off the feature design of 1.0 to create more beautiful effects
* **(JC)** I want the cubes to have a space across from camp in the future (can we delineate with a white picket fence?)

# Battery

For sure, we need a custom, properly-sized battery pack. This will be an ongoing item of investigation to try and find an optimal pack that fits in the current mold.

# Maintenance UX

One major challenge of Cubegarden 1.0 is it's impossible to know if the cube is plugged in and charging in bright sunlight. Possible remedies to this situation include:

* A clear base lens module featuring colored LEDs firing through the base to indicate charge and charger state
* A clear base lens module featuring a full OLED with text-based UI readout to indicate charge and charger state
* Charger cables that indicate if sufficient current is flowing (e.g. an LED that only turns on if > 1A is present)
* IR-modulated readout of charge state upon pressing a button (so put an IR transmitter beacon on the PCB, press the button on the back side, and data is blasted out; this would be received by a companion PCB of some type and turned into a display readout)

# Cubemaster

Many people have expressed a desire to get rid of the "master badge". Options include:

* Self-nominated and discovered master among a herd of cubes -- bunnie thinks this would be a terrible idea because if the nomination breaks it'll be impossible to find the rogue master and reset the situation (you'd have to go to all 50 cubes and individually shut them off and turn them on again)
* "Master badge" emulated using android/iOS device + Feather -- bunnie thinks this could be challenging because now we add maintaining a range of android/iOS apps as part of the project scope. e.g. this might work as a one-off but if this scales up to cubeco then cubeco now has to carry the burden of a very expensive mobile developer & QC team as part of the organization.
* Standard cube board design, but with slots for additional components to easily create a "master cube" out of a standard cube. Parts to include would be an OLED screen plus an IR receiver + remote control to function as a keypad to configure things. bunnie prefers this solution
  * since the cube vendor allows for a ton of different options with the same lens module we could make a mini cube or even pick something different (they had a bunny, lol..) as the easily-identifiable master.
  * (JC) I think this is also the best idea bc it eliminates any specialty hardware going forward, reducing both cost and maintenance.  The heart badges will not work in the future anyway bc of space issues. This is a good next step.

# CPU

The CPU definitely needs a RAM and FLASH upgrade. The upgrade should be sufficient to enable "OTA" updateable effects (e.g. possibly 1k-8k code blocks sent by radio and written to FLASH slots that render new effects onto the cubes).

Current option:
* $4.18 @ 100 [MK22FN128VLH10](https://www.digikey.com/product-detail/en/nxp-usa-inc/MK22FN128VLH10/MK22FN128VLH10-ND/4800173) - 100 MHz, 24k RAM, 128k FLASH LQFP

Some options:

* $6.09 @100 [MK10DX256VLH7R](https://www.digikey.com/product-detail/en/nxp-usa-inc/MK10DX256VLH7R/MK10DX256VLH7RCT-ND/4800192) - 72 MHz, 64k RAM, 256K FLASH LQFP
* $8.33 @ 100 [MK20DN512VLK10R](https://www.digikey.com/product-detail/en/nxp-usa-inc/MK20DN512VLK10R/568-15065-1-ND/9825570) - 100 MHz, 128k RAM, 512k FLASH LQFP
* $3.814 @ 100 [STM32F411CCU6TR](https://www.digikey.com/product-detail/en/stmicroelectronics/STM32F411CCU6TR/497-17440-1-ND/8024099) - 100 MHz, 128k RAM, 256k FLASH QFN
* $4.43 @ 100 [STM32F411CEU6TR](https://www.digikey.com/product-detail/en/stmicroelectronics/STM32F411CEU6TR/497-19009-1-ND/9974341) - 100 MHz, 128k RAM, 512k FLASH QFN
* $5.04 @ 100 [STM32F412RET6TR](https://www.digikey.com/product-detail/en/stmicroelectronics/STM32F412RET6TR/497-19350-1-ND/10063375) - 100 MHz, 256k RAM, 512K FLASH LQFP
* $5.43 @ 100 [STM32F446RCT7TR](https://www.digikey.com/product-detail/en/stmicroelectronics/STM32F446RCT7TR/497-19358-1-ND/10063383) - 180 MHz, 128k RAM, 256k FLASH, LQFP

The STM32-series of CPUs definitely look the most attractive from the bang/buck perspective, but the downside is that this will require significant tooling at the HAL level to port the code base over. However, this might be warranted seeing as how the Kinetis series looks to have been abandoned by NXP after the acquisition of Freescale.

bunnie's current nomination is the STM32F411CCU6TR, at $3.814 it's a cost-down while greatly improving RAM and FLASH.

# Sensors

Propose dropping the barometer -- very little use of it in practice, and it's an expensive sensor. Keep the rest.
* agreed, get rid of it. (JC)

Propose adding a "risk R&D" long-range IR proximity sensor. The idea is to add an IR receiver module to every cube, plus an IR blaster. Cubes will transmit IR in sequence using a baton-passing method, and measure their ambient IR environment. Changes in IR level could indicate the presence of a person near the cube, which could toggle the effect mode from e.g. a "screensaver" effect to something more interactive or battery-intensive. The IR receiver could also be dual-purposed with a remote control to assist with setup and programming of the cube.

# Physical ideas

* Companion cube stickers
* Fluffy cube
* PANIERS
* We want a way to transport cubes more easily, ideally on bikes

# Real World Usage

How did people use the cubes?
* dance floor
* built a pyramid for sitting/standing on
* people REALLY loved stacking them
  * super tower (zomg, so high..) - would it be possible to add some effect when they're stacked? Like a light traveling up through the tower? [@karay] - no, unfortunately, the cubes can't do this in any kind of dynamic fashion. [@rowr111]
  * archway for the ultra-marathoners
* put them on top of the speakers
* spinning on a corner (thought this is mainly priceless)

Notes about usage:
* bass of the speakers triggered the single tap, changing the colors
* people really liked sakura effect
  * maybe more simple nature themed or complimentary color palettes with basic tap interactions would be nice
* people liked playing whackamole

Didn't use:
* people didn't really seem to get the tilting changing the colors too much
* simple interactions seemed to work best (color changing on tap or up turning) 
* collaborative effect ended up only being an annoyance and constantly triggered rainbowblast when speakers were high
* no one walked off with a cube (I think..).  Different from priceless, I think cubes as a set are less likely to walk off than one cube (Greg) on its lonesome. prob should remove no fun mode.

# Changes made for Cubegarden 2.0
* CPU switched to MK20DN512VLK10
  * flash from 128kB -> 512kb
  * RAM from 24k->128kb
  * Radio SPI & GPIO pins remapped to accommodate the new device
  * Most other pins should be "as-is" but note that NVIC mappings are different
* Barometer marked as DNP (so not populated but option to add it later)
* Si1153 footprint entirely removed
* PIR header removed
* MMA8452 stuff option removed
* VL53L1CXV0FY/1 laser-based TOF sensor added (experiment to see if we can use to trigger a cube with proximity)
  * Prox interrupt and power control signals remapped
* I2C map check: 0x16 (GG), 0x6A (charger), 0x29 (prox), 0x77 (baro/DNP), 0x6B (gyro) - no conflicts
* Telemetry reporting
  * receiver should be Vishay TSOP58436 36kHz IR receiver connected to UART Rx (modify one heart badge to have this)
  * transmitter is IR diode gated at 36kHz by UART signal on each board, triggered by button press. 
  * IR peak is 940nm. Use IR1503 transmitter, tune for 100mA current. 
  * leaded package allows for bending LED at right angle in case that is desired.
  * Primary use case is for quick check of charge level of cube. A heart badge (maybe the master heart badge) is modified with an IR receiver. Points receiver at target cube, and presses the button on the back. Cube will loop a telemetry package via IR to the modified badge, and status info is displayed. Status info will be e.g. primarily charge percentage level and rate, so there is less guesswork in figuring out which cubes actually got charged, or if they are in fact charging.
