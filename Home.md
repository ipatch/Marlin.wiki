## my 3d printing hardware & software Notes

<a name="beginning"></a>

## contents

<a name="contents"></a>

- [github wikis](#github-wikis)
- [diy closed loop belt](#build-closed-loop-gt2-belt)
- [diy 2020 Al extrusions](#building-working-with-2020-al-extrusions)
- [mosquito notes](#build-upgrade-extruder-asm-mosquito-hotend)

### notes / github wikis

<a name="github-wikis"></a>

> ⚠️ this document is a datadump of my notes regarding 3d printers and friends 🤖🐈🥃, not sure if i'm going to keep this document in this **wiki** sub git repo of my marlin fork or if it will find another home 🌈🥔(whatever)

- _fun fact_ it seems github wikis only render pages/documents from the _master_ branch.
  > ie. if a github wiki only contains a _main_ branch the documents in the branch are not rendered when viewing the wiki with a web browser, **boo** 👻

i previously had a **media** directory within my marlin fork that i used to contain some pictures and a _readme_ that could be read via the github web UI. [**README**][lnk1]

unfortunately github wikis don't render content the same way github code repos do. 🤷‍♂️ 

[lnk1]: <https://github.com/ipatch/Marlin/wiki/README>

## building / a custom _closed loop **gatesⓇ** GT2 timing belt_

<a name="build-closed-loop-gt2-belt"></a>

for my particular use case i measured ~ 80cm length of 2GT belt (yeah i'm cheap). and after joining the two open ends to make a closed loop belt to keep my two distinct z stepper motors in sync (it was too short 🤬).

went back to the drawing board and with my current cr10sprusa build the outer edge of the left and right lead rods with the two gt2 16 tooth pully's attached to the lead rods measure ~ 39.5cm / ~ 395mm.

the little [z sync bracket][thinglnk1] i printed a while back appears to have a travel/adjustment/tension range of 4.6cm / 46mm.

[thinglnk1]: <https://www.thingiverse.com/thing:4131038>

using the [gt2 belt joiner template][thinglnk2] to join an opened GT2 belt i lost ~ 1.1cm or 11mm from the overal lenght of the belt.

[thinglnk2]: <https://www.thingiverse.com/thing:1827260>

with my current setup i should be able to have a **max belt** size of 84.2cm. with **minimum** size of 39.5, as to why my belt that i made (today jan 20, 2022) of ~780mm was too short 🤬

> ⚠️ after cutting the belt to connect the two open ends to make a closed loop GT2 belt, keep in mind the angle cuts using the 3d printed template remove ~ 11mm to 14mm from the overall length of the belt.

## building / working with 2020 Aluminum extrusions

<a name="building-working-with-2020-al-extrusions"></a>

- i purchased some [angled, corner brackets][amzlnk1] TODO: [insert picture] to make cr10sprusa more structural sturdy.
  > the dimensonal accuracy of these corner / triangle brackers ~= 0.25mm of variation <br />
  > the brackets are cast Aluminum with little notches to securely fit within the Aluminum extrusion. <br />
  > using M5 x 8mm button head bolts seem to work the best, as the cap head bolts do not provide much if any clearance for mounting.

[amzlnk1]: <https://www.amazon.com/dp/B07GGLYX9V>

## building / upgrading / inductive probe

<a name="build-upgrade-to-inductive-probe"></a>

the existing inductive probe that i purchased from [amz][amzlnk2]  had the below wiring scheme, and further sensing distance of 8mm

- 🔵 blue wire - gnd VDC-
- 🟤 brwn wire - 5   VDC+
- ⚫️ blk  wire - signal

[amzlnk2]: <https://www.amazon.com/gp/product/B01M1777XK/>

the new inductive probe, the one i purchased from caribou3d.com [click me][cariboulnk1] is a 4 wire inductive probe

[cariboulnk1]: <https://caribou3d.com/en/sensors/98-pinda-2-probe-sensor-for-3d-printers.html>

[**great** youtube vid, settuping pinda 2 proble with marlin][lnk.yt.1]

### notes, takeaways from watching above video.

- using an skr based board the white ⚪️ wire can be hooked up to the third *th** connector on the board by its self as the other 3 wires are already wired up to the z endstop using the 5V logic from board. just make sure to wire up the white wire from the probe to the _data_ pin of the **th** connector of the board.

For my use case, the spare pin available on my skr v1.3 board is `0.25` and that digital pin is the pin closer to the **aux** port when looking at the board from the orientation of the following [image📸][lnk.media.1]

[lnk.yt.1]: <https://www.youtube.com/watch?v=AjB0ZucPf9s>
[lnk.media.1]: <https://raw.githubusercontent.com/wiki/ipatch/marlin/media/skr-v1.3-pin-diagram.png>

> the new smaller inductive probe has a smaller sensing distance ie. the probe needs to be mounted closer to the bed due to the fact that it probably requires less voltage. it however uses the same wiring scheme as above but has an additional ⚪️ white wire that is connected to a thermistor inside the probe

after installing the PINDA probe i purchased from caribou3d i ran a `m48` test and got the below results

```
Mean: -0.055000 Min: -0.063 Max: -0.047 Range: 0.015
Standard Deviation: 0.005590
```

using the stock prusa extruder asm i have the following nozzle to probe offsets with my mosquito hotend

the center of the probe is **24mm** to the right of the nozzle and **9.6** behind the nozzle, ie. **24mm X+, 9.6mm Y+** for configuring marlin

### .. / .. / .. / useful links

- stackexchange / 3dprinting, great explanation of prusa PINDA probe v2
  - https://3dprinting.stackexchange.com/questions/11283/how-to-wire-p-i-n-d-a-v2-to-an-skr-v1-3-board

## building / upgrading / extruder assembly / mosquito hotend

<a id="build-upgrade-extruder-asm-mosquito-hotend"></a>

- [x] **Q** what is a good torque setting for fastening the heatbreak to the hotblock?
  - according to the sliceengineering website the heat break should be torqued to **4 Nm**

- purchased some replacement bolts for the hotblock ie. m1.4 x 10mm alloy steel instead of the stainless/zinc vairants that slice ships.

- when torquing down the generic amz biqu heat break a 7, 8mm long socket will not fit over the fins thus requring a low profile wrench.

---

> **notes** circa jan 2023

recently i experimented printing with tpu, unfortunately a clear line of sight without any "grabs" going from the bondtech gears to the top of the heatbreak is required or else the filament will bunch up and not enter the hotblock. spent the afternoon rebuilding / retooling my hotend.

- bored out the little `U` (upside down part of the heatbreak asm) with a 9/64" drillbit. (i have spare).
- bored out a PTFE tube that cut to 31.40mm, and sanded the outside of the PTFE tube.


### .. / .. / .. / .. / generic magnum heat break

the length of the top bar is ~= 17mm ie. the copper fins

the length of the melt zone ~= 14mm including threads

with my generic magnum heatbreak i had some clearance to squeeze the PTFE tube into `U` and fit ontop of the heatbreak, for a clear line of sight for my filament. used the the left over loctite red  🔴 from the little screws that hold the hotblock to the `U` asm.

**fun fact** i have best results using a long and skinny **T6** screwdriver to fasten the hotblock to the heatbreak asm.<br />
**fun fact** when cutting the PTFE tube stick a piece of rigid filament (had some PETG) on hand through the PTFE tube to prevent it from collapsing in on itself.

---

it turns out my extrusion issues were related to the grub/set screw coming loose on the bondtech gear attached to the stepper motor.

i'm going to experiment with using loctite bule 🔵🗜 to see if that will help the set screw from slipping out and loosing grip on the stepper motor shaft.

when removing and inserting a new nozzle (e3d style) into the mosquito hotend torque the nozzle to **1.5 Nm**

the slice engineering website has a list of adapters for their hotends

  - https://www.sliceengineering.com/pages/shop-by-printer#adapters
  - https://www.thingiverse.com/thing:3515782/files (the adapter the slice site links to for prusa style extruder assemblies)

use 35mm bolts to mount the front part labeled **HOT** to the extruder assembly body.

use 20mm bolts to mount the back cover top (caribou3d) to the extruder assembly body

bondtech has a decent writeup for upgrading a prusa i3 with a mosquito hotend
  - https://support.bondtech.se/Guide/02.+Prusa+i3+MK2.5S+-+MK3S+-+Mosquito+Upgrade+Kit+-+Installation/49

## building / upgrading / 10mm smooth rod

<a name="build-upgrade-10mm-smooth-rods"></a>

it appears the caribou3d mk3 _clone_ uses 370mm smooth rods for the **x axis** whereas the ones i purchased via amz following the crearibo are ~ 420mm

i updated the STL file for the caribou3d x motor mount to hopefully 🤞 accept a creality based limit switch.

the creality limit, endstop uses coarse thread M3 screws x 8mm

> before using purchased linear bearings from amz, remove the oil that is present on the bearing using an ultrasonic cleaner or some other soaking method. the oil does not act a a lubricant but rather as an anti corrosive agent to prevent the bearing from rusting 🦀

for a good example on how to pack a linear bearing with grease [see][see.lnk1]

[see.lnk1]: <https://youtu.be/UYvhYjkBFTY?t=330>

when installing the linear bearings in the x axis mounts see the following picture [📸][see.lnk2]

[see.lnk2]: <https://help.prusa3d.com/en/guide/3-x-axis-assembly_27464#27576>

### .. / .. / .. / questions

- [ ] what size bolts did i use for the bottom back cover **caribou**
  - i believe i used a 35mm bolt for the top mount as that has to go through cable holder to mount the bottom back cover
  - i used **20mm** bolts for the bottom two holes of the **caribou** back bottom cover
  - i used **20mm** bolts for the top two holes of the **caribou** back top cover
- [x] ~~update the XY idler so the screw hole does not go all the way through, using a longer screw can cause it bind on the belt thus preventing the extruder asm from moving along the x axis~~
  - i ended up designing my own xy idler using freecad [TODO insert img link showing both versions]
- [x] ~~update the XY idler to use/fit the prusa style square nuts [INSERT_LINK_NAME] the current **caribou** XY idler has a larger size hole to hold the nuts, thus they slip out, and did not fit well.~~ 👎
- [ ] what size of bolt goes through x idler mount to screw into the XY idler?
  - [INSERT_SIZE_OF_BOLT] **caribou**
- [ ] update **mosquito** fan shroud so an allen key can go through for easier disassembly

### .. / .. / .. / xy idler assembly

i cut a shaft from a m3 bolt with an ~= length of 14.8mm to hold in the idler bearing

## building / working with the stock power supply

there's a decent writeup about possible power supply issues with the cr10s pro in the following [instructable][instructablelnk1]

i also asked a [question][redditlnk1] in the cr10 subreddit

there's a reddit post about a user using 3 different power supplies, https://www.reddit.com/r/CR10/comments/bi5evp/32bit_cr10spro/

[instructablelnk1]: <https://www.instructables.com/Creality-CR10S-Pro-Y-Axis-Stepper-and-Power-Upgrad/>
[redditlnk1]: <https://www.reddit.com/r/CR10/comments/tky5by/pulling_more_watts_than_power_supply_has/>

## tuning printer

<a name="tuning-printer"></a>

### tuning / retraction

<a name="tuning-retraction"></a>

using the teaching tech retraction tower test it appears a 0.4mm distance with a speed of 50mm is giving me the smallest blobs on the retraction tower.

### tuning / calculating flowrate/flow rate

<a name="tuning-feedrate"></a>

a good guide for calculating flowrate / acceleration for extruder motor, https://teachingtechyt.github.io/calibration.html#accel

after running through several example gcode commands i settled with the below flowrate

```
g1 e50 f500
```

noticed an audible clicking sound when using settings about `f500`. i'm using a stock prusa extruder assembly with a mosquito hotend

> NOTE: specific to my hardware

- i have mosquito hotend and according to the mosquito website, it supports a maximum reliable flow rate/feed rate of **20-25 mm^3/sec**

https://support.sliceengineering.com/portal/en/kb/articles/what-are-the-max-flow-rates-for-the-mosquito-mosquito-magnum

so a **reliable feedrate** as mentioned when calculating accleration using the _teaching tech_ site, a **reliable feedrate** of **500** is the equivalent of 20.04 mm^3 per second

### tuning / teaching tech / acceleration

<a name="tuning-acceleration"></a>

This section relates to tuning the acceleration settings for my cr10sprusa 3d printer using the below guide.

https://teachingtechyt.github.io/calibration.html#accel

- the part cooling fan was ruining the print. ie. when the part cooling fan turned on the layers were no longer adhering to each other.
- also the generated gcode had some weird movements along the y axis where it was causing the print to fail.

ended up importing the STL into super slicer and adding custom gcode commands at specific layer heights to adjust the acceleration settings. still not entirely satisfied with the gcode movements, as visualizing the print, i don't understand why the printer would make certain moves traveling across the print (they seem to make sense. as the print is only two walls.

### tuning / teaching tech / linear advance

- 📝 note the first two times i experimented with linear advance when the printer sped up, it seemed the extruder could not keep up and the filament was **not** coming out of the nozzle.

### tuning / marlin / calculating esteps

- a great yt video explains how to calculate esteps for the marlin firmware

https://www.youtube.com/watch?v=Gz8lieo0Nx8

#### formula for calculating esteps

```
new esteps value = current esteps value / (actual extruded length / target extruded length)
```

after calculating a new esteps value use the `m92` cmd provided by marlin to set the new esteps value.

```
m92 e[XXX]
```

after *extensive** estep testing 😵 using the stocker prusa i3 mk3s setup with the bondtech gears with my mosquito hotend it appears the default esteps value is **153**

```
m92 e153
```

## useful links

<a name="useful-links"></a>

https://www.simplify3d.com/resources/print-quality-troubleshooting/

https://help.prusa3d.com/article/the-benchy-hull-line_124745

- https://forum.prusaprinters.org/forum/original-prusa-i3-mk3s-mk3-user-mods-octoprint-enclosures-nozzles/comparison-of-original-bearings-misumi-lmu8-and-vesconite-polymer-bushings/
  - ☝️ prusa forum thread comparing different bearings, ie. stock, misumi, and polymer (videos included) 👍
- https://www.youtube.com/watch?v=KmacCkV7jG8 **upgrading prusa style extruder assembly with a mosquito hotend**
- https://teachingtechyt.github.io/calibration.html **a great guide for setting up a new printer**
- https://www.youtube.com/watch?v=BkqkGk_-dgo **great explanation of comparing 0.9º to 1.8º stepper motors**

> thingiverse retraction test
https://www.thingiverse.com/thing:2753088

> thingiverse extrusion test
https://www.thingiverse.com/thing:1622868

- how to wire a stepper motor
https://user-images.githubusercontent.com/3305254/89886731-6a837480-dbcd-11ea-95ac-2c248015055f.png

- prusa reprap filament calculator
https://blog.prusa3d.com/calculator_3416/

- printables.com new bear upgrade for mk4(s)
https://www.printables.com/model/502515-bear-upgrade-for-prusa-i3-mk4s-mk35s-mk39s/files

### useful links / notes

<a name="useful-links-notes"></a>

**aug 13, 2025**, https://www.gcodeanalyser.com/

**jul 12, 2025**, https://www.prusa3d.com/page/open-source-at-prusa-research_236812/

**feb 17, 2022**, i needed to figure out how much orange 🟠 prusament PETG i had left on my spool. after removing the remaining filament from the spool it appears an empty prusament spool weighs ~= 200 grams give or take a gram. my postal scale picked a weight of 7.0 ounces. and superslicer confirmed this in the slicing settings that the weight with _just_ the spool is ~ **200 grams**

## todos

<a name="todos"></a>

> reverse order thingy, newer **todo** items are added to the top of this list

- [ ] i should probably spend some time to determine the max cooling fan speed especially when printing with the inland blue PETG

- [ ] see if i can tune the retraction during **long/er** travel moves
    "so after the first sparse infill layer finishes the nozzle moves diagnolly across the print thus creating ooze/blob in the back right corner of the print" -- printing with the inland solid blue PETG

- [ ] build little ckt to reduce PWM noise of 5015 fan
  - https://www.instructables.com/3D-Printer-FAN-PWM-Noise-FIX/

- [ ] review the below part/upgrade for the prusa mk3s, ie. r4 extruder mod filament path alignment and indirect filament sensor
  - https://www.myminifactory.com/object/3d-print-86329
  - https://www.myminifactory.com/object/3d-print-81846

- [x] ❓ #superGlue how long does it take for super glue to fully cure/set?
  - loctite super glue will fully cure within 24 hours
- [x] ❓ #marlin, what what is the stock gear ratio for the prusa i3 extruder asm with the bondtech gears
  - so asking in the prusa discord there was a response where a user stated that stock gear ration using bondtech gears attached to the extruder motor and using the stock prusa i3 parts that the extruder setup with the bondtech gears has a **1:1** gear ratio.
- [x] ❓ #marlin, how to configure marlin for a 0.9º stepper motor
  - so the easy solution for using a 0.9º degree stepper motor may be to just double the current steps/mm value
    - haven't fully tested that though.
- [ ] #print mosquito fan shroud in a filament other than PETG
  - using the metal duct taping along with kapton tape seemed to have done a good job at preventing warping on my existing fan shroud.
  - https://www.thingiverse.com/thing:3515782/files
  - https://www.prusaprinters.org/en/prints/57217-i3-mk3s-printable-parts
  - [ ] purchase some ASA or get somebody who can print ASA to print the fan shroud for me.
  - [ ] print the fan shroud in PETG, just see how it will fit with new prusa/mosquito extruder asm
- [x] #print little pirate wheel for extruder motor 🤡🏴‍☠️ _extruder motor spinner_
  - https://thangs.com/ZackFreedman/Extruder-Rotation-Pirate-Wheel-11870
  - ordered some 8mm x 3mm magnets that should attach to the extruder motor
  - original youtube video with meta 3d prints https://www.youtube.com/watch?v=o6N7IJfzT8Q
- [x] #build install new idler spring and bolt after switching out filaments.
- [ ] #print https://www.prusaprinters.org/prints/129024-reprack-system-by-repkord filament spool holders
  - it'd be nice to get some things up off the ground ☹️
- [x] #cr10sprusa #build need to build make new harness for new hotend fan setup PWM and buck converters
- [ ] #marlin create a custom command to clean the nozzle (petg) raise z 100mm, then set temp of hotend to ~ 190ºC
- [x] finish reviewing/comparing different **super slicer** settings.
- [x] **need to** print new prusa style extruder body that can hold the smaller style inductive proble while also work with a mosquito hotend.
  - https://www.thingiverse.com/thing:3515782/files
  - hopefully those ☝️ parts will be compatible with 10mm x carriage rods 🤞.
- [x] skr v1.3 brd, use the second hotend block/port to possibly control 🤔 my part cooling fan, by maybe varying the voltage if at all possible.
    > my part cooling fan is a 12V two wire fan (non PWM).
    - apparently doing a _double take_ on my skr v1.3 board there appears to be a mosfet for the part cooling fan port ie. pin `2.3`
    - also, marlin has a configuration setting for enabling PWM via software, however an annoying noise 🔉 can be heard from the PSU when the part cooling fan is on.
    - but apparently to get the best (PWM) results from the part cooling fan with only 2 wires, is to tie/connect the GND ⏚ wire of the part cooling fan directly to the board bypassing the buck converter (stepping down 24V from PSU to 12V for noctua fans). then run the 12V 🔴 from the buck converter output to the fan.
    - > the buck converter requires both a ⏚⚫️🔴 wires to receive power, but only the 12V out from the converter is required to power the fans. the PWM singal comes across the ⏚ wire directly from the SKR v1.3 board. this wiring requires **no** software PWM in the marlin config, and hopefully prevents the PSU from making anonying noise when the part cooling fan is on.
- [x] first thing to print, support structures (feet) thingy that holds squish balls.
    > the squish balls i purchased amz are ~ 40mm in diameter
    > https://www.thingiverse.com/thing:2772861
- [ ] setup some post gcode after a print finishes
- [x] **physical** order some m5 pan hold bolts for corner brackets. probably 5mm or 6mm in length
  > ordered a box of m5 x 8mm button head screws for 2020 Al extrusion corner brackets.
- [x] #marlin scroll bottom status line on my 12864 display
- [ ] #marlin #lcd 12864 toggle between print time & time remaining
- [ ] do some searching for filament dry boxes (cnc kitchen has a decent video about drying filament, search youtube history)
- [ ] update **crearibo** SVG graphic for facebook group (it's the least i could probably do, for such an awesome group).
- [ ] what are the physical limitations of my **4240/42-40** y axis stepper motor?
  - ...run through some gcode tests to find when the motor will start skipping steps.
- [x] move my personal documents from the main marlin repo into this github wiki repo.
  > **why?** i think it will be easeir to access & maintain notes as it won't clutter the main marlin repo 🤞 

