# Assembly guide

Exploded views of both assemblies are on [sheet 4](img/sheet-4.png). Part numbers match the [printing table](../README.md#printing).

**Tools:** calipers, 2 and 2.5 mm hex keys, small Phillips screwdriver, 10 mm open-ended spanner, needle-nose pliers, soldering iron with a tip for M3 inserts, utility knife and metal ruler, 1.6 and 3 mm drill bits, multimeter.

## Before you print

1. **Nozzle position.** With the printer cold and off, measure from the bottom face of the X beam to the nozzle tip (24.25 mm in the model), and from the front face of the beam to the nozzle centre (16.85 mm). The slots allow ±3 mm of height, and the tray can move ±4 mm along the arm. Beyond that, change the model.
2. **Extruder lever.** On the front block, the one that holds the pivot screw, check 24.0 mm from side to side, 9.0 mm thick, a 3 mm filament hole and its 5 mm mouth. If anything differs by more than 0.2 mm, change the model.
3. **End of the X axis.** Push the carriage to its right-hand stop by hand. The nozzle tip must reach the right edge of the bed, or go slightly past it.
4. **Room for the bin.** With Z all the way down, there must be nothing between 53 and 107 mm to the right of the bed, down to 64 mm below its surface. Look closely at the Z belts.

## Hub and sensor

1. **Clear the channels.** Turn a 3 mm drill bit by hand through each inlet and through the outlet at the bottom, then blow out the debris. Do the same with the bushing. Filament must drop through all four lanes on its own.
2. **Inserts.** Melt two M3 inserts into the top of the adapter, flush or slightly below, with the iron at about 230 °C.
3. **Fittings.** Start each PC4-M6 by hand, dead straight, because it cuts its own thread in the plastic. Finish with the spanner and stop as soon as it seats.
4. **Ball and microswitch.** With the multimeter, find the two pins that make contact when the button is pressed (COM and NO). Solder a wire to each and cover them with heat shrink. Pass the wires through the hole at the bottom. Drop the ball into its guide, then the microswitch with its button facing the ball.
5. **M2 screws.** Fit both from the front, with their nuts behind. Leave them loose enough for the microswitch to slide.
6. **Click point.** Push a 1.6 mm drill bit 25 mm in from below, smooth end first. Move the microswitch in until the multimeter beeps, then tighten both screws. Pull the bit out: the beep must stop. Run filament through each inlet ten times. It must beep every time and slide without effort.
7. **Cover.** Close it with two M3 × 6 without pinching the wires. They bite straight into the plastic, so go gently.
8. **Prepare the printer.** Unload the filament, raise Z about 100 mm and let the nozzle cool down. Switch off and unplug.
9. **Adapter.** Slide it onto the lever from the front, with its window over the pivot screw, until the plate touches the lever. It takes no screws of its own. The lever must still open and close fully.
10. **Bushing.** Drop it in from above, tip down. It must sit flush with the top plate or slightly below. If it sticks out, sand the tip.
11. **Hub.** Fit the two M3 × 10 without tightening. Push a straight piece of filament through the hub to the gears, and check that it moves freely through all four lanes. Then tighten with the short end of the hex key.

## Purge station

1. **Inserts.** Melt two M3 into the servo bracket and two under the tray, flush.
2. **Servo.** Feed the connector through the hole on the left, then push the servo in from below. The shaft ends up at the bottom, on the left. Fix it with the two long screws it comes with.
3. **Silicone.** Cut a 16 × 20 mm pad and a 20 × 12.8 mm lip. Glue the pad to the tray with a thin layer of RTV. Press the lip fully into its slot without glue, since it is the part you replace. Let it cure for 24 hours.
4. **Arm and tray.** Press the long servo horn into the arm and fix it with two small screws from its bag. Fit the tray with two M3 × 10 at the middle of the slots.
5. **Anchor.** Join it to the bracket with two M3 × 8 at the middle of the slots, not fully tightened.
6. **X beam.** Put the T-nut into the front slot. Bring the assembly in from the front, with the anchor's ledge under the beam. Slide it right until it is half a millimetre from the belt tensioner, and tighten the M4. Make sure the T-nut has turned inside the slot.

## Wiring

Do all of this with the power off.

- **Sensor:** one wire to GND, the other to a free endstop input with pull-up (`^` before the pin). Never to 5 V or 24 V. If Klipper reads it the wrong way round, add or remove `!` before the pin.
- **Servo:** set the converter to 5.0 V with the multimeter first. Red goes to 5 V, brown to GND, and orange to a free board pin that supports a servo. Do not use the Raspberry Pi's 5 V.
- Join the converter's GND to the board's GND, and place the capacitor next to the servo.
- Bend the servo cable backwards as it leaves the bracket and tie it to the beam. The carriage passes only a few millimetres away.

## Setup

1. **Centre the servo.** With [`purge_mmx.cfg`](../klipper/purge_mmx.cfg) loaded and the arm still off, send `SET_SERVO SERVO=purge ANGLE=90`.
2. **Fit the arm.** Push it onto the shaft pointing forward, about 28° to the right. Cut the power and fit the shaft screw from below.
3. **Find the angles.** Cold, with Z at 36 mm or more and the carriage out of the way, use `SET_SERVO` in 5° steps. Find the parked angle, over the bin, and the deployed angle, under the nozzle.
4. **Height and reach.** Slide the tray in its slots until it is centred on the nozzle. Move the bracket up or down until the lip sits 0.5 mm above the nozzle tip. Tighten all four M3 screws.
5. **Bin.** Slide it onto its guide from the front, up to the stop. Pull it towards you to empty it.
6. **Cold cycles.** Run `PURGE_COLD_TEST` ten times, with your hands clear and the emergency stop within reach. The scraper must not touch the silicone or any cable.
7. **First hot purges.** Stay in front of the printer. Check that each blob drops into the bin and does not stay stuck to the nozzle.

> [!CAUTION]
> Always park the arm with `PURGE_PARK` before a `G28` or any move that lowers Z.
