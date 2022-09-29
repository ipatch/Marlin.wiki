## useful links

- my [printer.cfg](klipper/printer.cfg)
- a [great youtube][ul1] video about setting up klipper on an ender3, ender 3

[ul1]: <https://www.youtube.com/watch?v=MaUU8stsZPo>

## klipper / updating klipper itself

https://www.klipper3d.org/FAQ.html#how-do-i-upgrade-to-the-latest-software

## klipper / input shaping, measuring resonances

https://github.com/Klipper3d/klipper/blob/master/docs/Measuring_Resonances.md

### klipper / input shaping, measuring resonances / my notes 🙋‍♂️

i purchased a generic ADXL345 accelerometer via amz, link below

https://www.amazon.com/gp/product/B01DLG4OU6/

per the reviews on the amazon site, i used a cat5e cable to connect the accelerometer from the rpi to the breakout pins.

## klipper / tuning / calculating esteps

ref: https://www.youtube.com/watch?v=T-knWbh1Gg8&list=PL7zrGeKp_8CRmVTuBaUQcHKlS9bJRU6vT

as the author of the above video suggests when calculating the esteps for a direct drive printer remove the nozzle first because pushing the filament through the nozzle will vary the results of the estpes calculation.

klipper uses the `rotation_distance` value to set the esteps for a stepper motor

## klipper / tuning / fluid

running the command `SAVE_CONFIG` from within the fluid web ui will require recopying the printer.cfg and relinking the file to this respected repo.

## klipper / tuning / misc

for my current use case i have a raspberry pi connected to an skr v1.3 board via a USB cable, and currently the pi is powered independently of the printer. so when i turn off the printer for the day the pi stay powered on. when i begin a new day and power on the printer, i have to restart the klipper service on the printer. this is somewhat of a minor annoyance, thankfully this issue has been brought up in the past and a simple udev rule on the pi should resolve the issue. 🤞 see the following [github issue][ul2] for more information

[ul2]: <https://github.com/Klipper3d/klipper/issues/835#issuecomment-441186301>
