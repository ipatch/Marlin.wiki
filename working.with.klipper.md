## contents

<a name="contents"></a>

## useful links

<a name="useful-links"></a>

- my [printer.cfg](klipper/printer.cfg)
- a [great youtube][ul1] video about setting up klipper on an ender3, ender 3

[ul1]: <https://www.youtube.com/watch?v=MaUU8stsZPo>

## klipper / working with z offset

<a name="klipper.zoffset"></a>

recently i purchases i mic6 _mic 6_ piece of _Al_ aluminum cast plate with the dimensions of 305mm x 305mm. i got it installed on my cr10s prusa clone. however the mounting holes are severally not centered (thanks to me). i also attached a fystec spring steel bed plate on top of the mic6 _tooling plate_. my bed mesh went from ~ 2.0mm of deviation to ~ 0.4mm 🥳

also with mic6 and spring steel plate installed my probe can now be offset further from the nozzle where as before the probe could only have distance of ~ a business card for it to trigger. now i have offset ~ 2x credit cards. so hopefully the probe won't interfere while printing (something that has happened to me in the past).

i was able to use the `probe_calibrate` to set a z offset within the printer firmware of the `printer.cfg` using the interactive commands via the fluid web ui.

after all the above i ran the `probe_accurary` command with the 4 pin pinda probe and these are the results.

```
16:41:56 
// probe accuracy results: maximum 0.285000, minimum 0.272500, range 0.012500, average 0.278250, median 0.277500, standard deviation 0.00371
```

### new pinda probe

```
14:56:43
// probe accuracy results: maximum 0.250000, minimum 0.220000, range 0.030000, average 0.236500, median 0.237500, standard deviation 0.009165
```

i have a new PINDA probe that i have yet install, and is newer pinda probe that has the built temp adjust feature built in to the probe itself.
## klipper / raspbian / editor

i update various documents on this system ie. my rpi running raspbian using neovim. unfortunately with my latest `init.lua` neovim requires being build from source using `v0.8.0` tag (circa jan 2023).

see the below link for compiling neovim

https://github.com/neovim/neovim/wiki/Building-Neovim#debian-10-buster-example

make sure to remove previous build deps before attempting to build a new version of neovim.

## TODOs

<a id="todos"></a>

- [ ] reprint x-axis idler _thingy_ with updated dimensions.
- [ ] reprint x-axis idler side mount as the spacing from smooth rod on the left and right are visibly different
  - the gap between the two smooth rods rides on the x-axis left (motor side) (looking at the front of the printer) is = 35.90mm
  - the gap on the right side (idler) is 35.01 mm

## klipper / troubleshooting / misc

<a name="klipper.tshoot.misc"></a>

**fun fact** when using a tmc stp drv be it a 2208 or 2209 in UART mode for my skr board, i need to add a jumper to make the UART mode, ie. the issue that arrised with the below err message

```
Unable to read tmc uart 'extruder' register IFCNT
```

klipper was giving me that err msg, ☝️ because i did not have a physical jumper connected on my skr board.

**fun fact** when tuning my printer, using the `test_speed` macro i was able to determine that my x-axis belt that moves my extruder asm back forth was too loose, thus causing the x-axis to skip steps. tightening the the idler asm on the right side of the gantry and rerunning the `test_speed` did not yield any lost steps. 👍

**update** i think the below is a false positive because i unplugged a stepper motor and restarted the printer and it still booted up. 👍

⚠️ when troubleshooting my recent tmc 2209 stepper driver installation if the printer is setup with 5 stepper drivers and one of the cables is unplugged then the fluidd will not connect to the host klipper service. 🤨

### klipper / troubleshooting / hotend, extruder

recently (circa mid october 2022) i was getting clicking noises coming from my extruder motor 👎. long story short, the tensioner screw with spring that tightens the idler (bondtech gear) to the filament was too tight thus the audible click sound especially at higher speeds. 

#### useful links

- https://support.sliceengineering.com/portal/en/kb/articles/what-are-the-max-flow-rates-for-the-mosquito-mosquito-magnum
- https://help.prusa3d.com/article/extruder-noises_2013
- https://help.prusa3d.com/article/idler-screw-tension_177367

## klipper / updating klipper itself

**feb 13, 2024** ran into some issues updating klipper, below are some useful links and reminders

updating klipper is a 2 step process,

1. the firmware running on the logic board (in my case, the skr v1.3 aka mcu)
2. update the linux process running on the raspberry pi

---

1. cd in the ~/klipper dir
2. make the klipper.bin for the skr board, and make the klipper linux process for rpi using `make menuconfig`

- the klipper.bin should be renamed firmware.bin on the sd card

- https://docs.vorondesign.com/build/software/skr13_klipper.html
- https://www.youtube.com/watch?v=cnthbR3tS9M
- https://www.klipper3d.org/FAQ.html#how-do-i-upgrade-to-the-latest-software

### klipper / updating klipper / get current version

i know of two different ways to get the current version of the firmware running on the mcu

1. use the `dump_variables` cmd via the console in the web UI.
2. open the `klippy.log` and look for `mcu`

in the previous example one will see a line like the below when running the `dump_variables` cmd

```
// printer['mcu rpi'].mcu_version = v0.12.0-103-g6ce6fbbc
```

## klipper / input shaping, measuring resonances

https://github.com/Klipper3d/klipper/blob/master/docs/Measuring_Resonances.md

### klipper / input shaping, measuring resonances / my notes 🙋‍♂️

i purchased a generic ADXL345 accelerometer via amz, link below

https://www.amazon.com/gp/product/B01DLG4OU6/

per the reviews on the amazon site, i used a cat5e cable to connect the accelerometer from the rpi to the breakout pins.

_for future me 👴🏼_ on my custom loom (cable) for my accelerometer the brown wire connects to the SDA pin on the accelerometer and per the klipper documentation connecto pin 19 on my rpi 4

## klipper / tuning / calculating esteps

ref: https://www.youtube.com/watch?v=T-knWbh1Gg8&list=PL7zrGeKp_8CRmVTuBaUQcHKlS9bJRU6vT

as the author of the above video suggests when calculating the esteps for a direct drive printer remove the nozzle first because pushing the filament through the nozzle will vary the results of the estpes calculation.

klipper uses the `rotation_distance` value to set the esteps for a stepper motor

## klipper / tuning / hotend / mosquito

i kindof have a frakenstein mosquito hotend at this point. i bought a replacement heatbreak (magnum) via amz 🤭 for a fraction of the price. and according to the official sliceenginnering help portal, they recommend using a retraction distance of the nozzle dia. for direct drive setups.

https://support.sliceengineering.com/portal/en/kb/articles/does-the-mosquito-require-special-slicer-settings-what-about-retraction-settings

## klipper / tuning / fluid

running the command `SAVE_CONFIG` from within the fluid web ui will require recopying the printer.cfg and relinking the file to this respected repo.

## klipper / tuning / misc

for my current use case i have a raspberry pi connected to an skr v1.3 board via a USB cable, and currently the pi is powered independently of the printer. so when i turn off the printer for the day the pi stays powered on. when i begin a new day, and power on the printer, i have to restart the klipper service on the pi. this is somewhat of a minor annoyance, thankfully this issue has been brought up in the past and a simple udev rule on the pi should resolve the issue. 🤞 see the following [github issue][ul2] for more information

[ul2]: <https://github.com/Klipper3d/klipper/issues/835#issuecomment-441186301>

### klipper / tuning / acceleration (speed test 🚤)

found a pretty cool github repo for tunning printers (mostly voron related) but applies to most if not alll printers running klipper.

https://github.com/AndrewEllis93/Print-Tuning-Guide/

for my reference my printer uses two z-axis stepper motors from the stock cr10s pro, ie. the creality 42-34 (sort of a pancake stepper motor)

## klipper / tuning / experimenting with tmc 2130 v3 stepper drivers

i plan on using the z0 and e0 to control the z axis (ie the rasie lower of gantry with two indepenet stepper drivers)

i will use the e1 stepper driver port on my skr v1.3 board to drive the extruder motor

my existing stepper drivers are 2208, whereas i plan on using two tmc 2209 v3.1 stepper drivers for z-axis.
## repair / hotend asm / mosquito

recently when loading in a new fialment (solid blue petg) my heat break decided to clog on me. (yay me). took the whole extruder / hotend asm apart and discovered the heatbreak was decently jammed. used a 1/16th drill bit carefully to remove debris followed by a 5/64th drill bit.

the heat break can easily be bent any direction (be careful).

the sliceengineering website recommends 4 Nm torque for the of the heatbreak into the hotblock

mosquito hotblock recommends tightening e3d style nozzles to 1.5 Nm which i belive is ~= 9 lbs or torque (don't quote me)
## randos / unsorted

<a name="randos"></a>

apparently there is a device that works with klipper that will measure the filament width in realtime to update the flow of the filament through the hotend based on the actual width of the filament. seems like it would be useful when printing with diy filament. 🤔

https://www.youtube.com/watch?v=Cj5bzoDzowE


