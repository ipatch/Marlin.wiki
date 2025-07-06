build volume

x 300 mm
y 300 mm
z 280 mm

printer size

w 460 mm
d 460 mm
h 480 mm

## parts

### buildplate

- https://www.reddit.com/r/voroncorexy/comments/dmasik/atp_5_vs_mic_6_plate/f50g9ue/

- https://www.reddit.com/r/voroncorexy/comments/dmasik/atp_5_vs_mic_6_plate/

- Spring Steel Flexible Print Surface - 12"x12"	1
- MIC6 5/16" Plate - 12"x12"	1
- Keenovo Silicone AC Heater w/ thermistor - 250x250mm (450W)	1
- Adhesive Magnetic Sheet - 12"x12"	1

#### build plate / buildplate copypasta

Howard Precision Metals Inc., 8058 North 87th Street,
Milwaukee, WI 53224

It's not going to be flat but for a fee most machine shops will lap it to within 5/1000 of an inch for you.

8mm MIC6

https://fermio.xyz/en/voron-design/voron2/build-plates/

## randos

<a name="randos"></a>

as of jun 29 2025, i'm still using my cr10spursa clone that i've frankenstein'd from my gen 1 crs10 pro. i have purchased a mic 6 aluminum build surface, and have attached a fysetc spring still build plate with a textured and smooth PEI surfaces.

### randos / tuning / orca slicer / retraction test

**update** apparently orca slicer introduces 2 new types of z hop. ie. spiral and slope over the traditional z hop which was causing stringing. i just experimented with spiral and the results look as good, as if i disabled z hop previously.

working my way through the retraction test on the orca slicer i noticed some faint stringing when printing the retraction tower test. (took a photo of the tower). then i read the ellis 3d printer tuning guide, and sure enough having z hop enabled can emit a fair amount of stringing even with filament such as PLA. so i disabled zhop for my printer config, and saved a new printer config in orca slicer and reprinted the new tower with no zhop and noticed no stringing.

## todos

<a name="todo"></a>

when i drilled the holes in the mic 6 plate, they were not center to underlying aluminum plate that mounts the y axis motion system (originally form the cr10s pro) to the y belt and y belt tensioner assembly

- [ ] i need to design and print a jig to properly that i can align at each corner of the build plate (mic 6) and have good m4 or m4.5 guided hole to drill a better aligned hole.

as of right now the mic 6 plate is noticably off center (from a naked eye) when mounted in the printer.

- [ ] need to design and print a jig that will allow perfect centering for using my forsner drill bit to drill the recessed holes in the mic 6 plate to allow for mounting the magnets, thus removing the need for the 4 binder clips at the corners of the build surface.

the magnets i received measure at ~= 17.09mm or ~= 3/4".

i use m4 screws to mount the mic 6 plate to the stock underplate from the cr10s pro. currently the hole diameter was drilled with a m4.5 drill bit on a drill press. the hole seems noticably wide. update the new holes using the m4 drill bit.

note: if a m4 drill is not accessible chatgpt recommned a #17 or #19 (us standard) drill bit sizes. the #19 will have a tigther tolerance for the m4 screw whereas the #17 drill bit will have a looser tolerance.

note: these also need to be counter sunk with a 90 degree counter sunk bit, whereas the us standard bits do not counter sink at 90 degrees but rather ~= 80 degress 🤨
