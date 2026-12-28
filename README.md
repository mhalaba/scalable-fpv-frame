# Scalable FPV Drone Frame from 10 to 15 Inches

[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/) [![Flight-Tested](https://img.shields.io/badge/Flight--tested-10%22%20%26%2013%22-2ea44f.svg)](#which-version-to-choose) [![Website](https://img.shields.io/badge/Docs-halaba.online-f4a623.svg)](https://halaba.online/en/projects/fpv-frame/) [![Buy Me a Coffee](https://img.shields.io/badge/Buy%20me%20a%20coffee-buycoffee.to%2Fmaha-ff813f.svg)](https://buycoffee.to/maha)

> **Author:** [Matthew Halaba](https://halaba.online/en/) · **Full web documentation (PL / EN / UK / AR):** [halaba.online/en/projects/fpv-frame](https://halaba.online/en/projects/fpv-frame/)

A parametric X-layout frame with four separate, replaceable arms where a single master dimension - propeller diameter - recalculates motor wheelbase, arm thickness, plates, fasteners and landing feet.

Designed for DIY building, flying and aerial filming. The download package covers carbon-fibre laminate, basalt-fibre laminate and a hobby-only 10-inch 3D-printed version.

> [!TIP]
> **Flight-test status: 10" and 13" versions flown and verified**  
> The frame has been built and flight-tested in both 10-inch and 13-inch configurations - it flies cleanly and performs very well in practice. The remaining sizes (11", 12" and 15") are derived from the same parametric model and their structural margins are calculation-based; verify hardware fit and structural assumptions before building a new size, and consult a qualified engineer if in doubt.

> [!WARNING]
> **3D-printed version (PA12-CF) is NOT suitable for professional use**  
> The 10-inch PA12-CF 3D-printed variant is strictly for hobby, educational, prototyping and gentle recreational flying. It does not provide the stiffness, impact resistance or manufacturing repeatability required for commercial, inspection or operational missions. For serious or professional use, cut the frame from carbon or basalt laminate.

☕ **Found this project useful?** All CAD, DXF, STL, 3MF, STEP files and build documentation are shared free of charge. If this helped you, you can buy me a coffee at **[buycoffee.to/maha](https://buycoffee.to/maha)**.

![10-inch carbon FPV frame - overview render](zdjecia/calosc.png)

## Table of Contents

1. [Which version to choose](#which-version-to-choose)
2. [Dimensions and mass](#dimensions-and-mass)
3. [Calculated strength](#calculated-strength)
4. [What is in the package](#what-is-in-the-package)
5. [Bill of materials](#bill-of-materials)
6. [Before you cut](#before-you-cut)
7. [Cutting the laminate frame](#cutting-the-laminate-frame)
8. [Printing TPU and PETG parts](#printing-tpu-and-petg-parts)
9. [3D printing the 10" frame](#3d-printing-the-10-frame)
10. [Assembly (17 steps)](#assembly-17-steps)
11. [Battery safety](#battery-safety)
12. [First flight and inspections](#first-flight-and-inspections)
13. [Aviation regulations](#aviation-regulations)
14. [Scaling the design](#scaling-the-design)
15. [License and disclaimer](#license-and-disclaimer)

## Which version to choose

Carbon is the lightest and stiffest option with the slimmest arms - the default recommendation for both the flight-tested 10" and 13" builds. Basalt flexes more at the same thickness, so its arms and plates are thicker and the finished aircraft is heavier; however, basalt laminate and its machining dust are electrically non-conductive, whereas carbon dust is conductive.

In real-world flight testing, both the 10" and 13" laminate builds handle very well, offering solid structural stiffness under load, predictable flight characteristics and straightforward field repair thanks to the four separate arms.

> [!WARNING]
> **Limitations of the 3D-printed version (PA12-CF, 10")**  
> The PA12-CF printed version exists only in 10 inches and is not suitable for professional applications. It is intended solely for gentle hobby flying or rapid prototyping. Calculations show the printed arm fails under a 500 N impact (safety factor below 1.0), which the 10" carbon arm survives at the limit. FDM prints are also sensitive to layer adhesion, filament moisture and creep under fasteners.

**Starting recommendation: if this is your first build from this project, start with the flight-tested 10" carbon frame (or 13" carbon for a larger platform).**

## Dimensions and mass

Variants marked with a star (★) have been built and flight-tested.

| Version | Diagonal wheelbase | Arm | Bottom & main plate | Top plate | Feet | AUW w/ 900 g pack |
| --- | --- | --- | --- | --- | --- | --- |
| Carbon 10" ★ | 430 mm | 8 mm | 3 mm | 3 mm | 60 mm | 2.22 kg |
| Carbon 11" | 470 mm | 8 mm | 3 mm | 3 mm | 66 mm | 2.42 kg |
| Carbon 12" | 515 mm | 10 mm | 3 mm | 3 mm | 72 mm | 2.76 kg |
| Carbon 13" ★ | 560 mm | 14 mm | 4 mm | 3 mm | 78 mm | 3.34 kg |
| Carbon 15" | 645 mm | 14 mm | 4 mm | 3 mm | 90 mm | 3.98 kg |
| Basalt 10" ★ | 430 mm | 10 mm | 4 mm | 3 mm | 60 mm | 2.45 kg |
| Basalt 11" | 470 mm | 10 mm | 4 mm | 3 mm | 66 mm | 2.69 kg |
| Basalt 12" | 515 mm | 12 mm | 4 mm | 3 mm | 72 mm | 3.08 kg |
| Basalt 13" ★ | 560 mm | 14 mm | 5 mm | 3 mm | 78 mm | 3.61 kg |
| Basalt 15" | 645 mm | 14 mm | 5 mm | 3 mm | 90 mm | 4.32 kg |
| 3D Print 10" | 430 mm | 12-33 mm | 6 mm | 5 mm | 60 mm | 2.75 kg |

All-up weight is calculated with a 900 g battery pack across all sizes. A larger pack will increase takeoff weight accordingly.

![Top view of the FPV frame](zdjecia/gora.png)

![Side view of the FPV frame](zdjecia/bok.png)

## Calculated strength

Numbers in the table represent safety factors - how many times the assumed load each part should withstand according to calculations. Values below 1.00 (highlighted in red) indicate structural failure. Target minimum safety factors are 2.0 at full throttle for laminates (3.0 for 3D print) and 1.5 for landing.

| Version | Full throttle | Bottom impact | Side impact | Single-foot landing |
| --- | --- | --- | --- | --- |
| Carbon 10" | 3.73 | 1.06 | 2.21 | 2.16 |
| Carbon 11" | 2.96 | 1.00 | 2.31 | 2.20 |
| Carbon 12" | 3.05 | 1.26 | 2.50 | 2.43 |
| Carbon 13" | 3.23 | 1.15 | 1.81 | 2.35 |
| Carbon 15" | 2.57 | **0.93** | 1.57 | 2.57 |
| Basalt 10" | 4.19 | 1.18 | 2.04 | 1.95 |
| Basalt 11" | 3.14 | 1.05 | 1.96 | 1.99 |
| Basalt 12" | 3.09 | 1.17 | 2.12 | 2.18 |
| Basalt 13" | 2.63 | **0.94** | 1.46 | 2.17 |
| Basalt 15" | 2.20 | **0.80** | 1.33 | 2.37 |
| 3D Print 10" | 3.33 | **0.84** | **0.72** | 1.74 |

**Assumed load cases:**

- Single-motor thrust: 45 N at 10", 54 N at 11", 65 N at 12", 90 N at 13" and 15".
- Impact at motor mount: 500 N up to 12", 800 N for 13" and above.
- Single-foot landing: 400 N at 2.2 kg mass (scaled proportionally for heavier builds), plus one quarter of that force laterally.

**Assumed material properties:**

- Carbon: 50 GPa modulus, 350 MPa strength.
- Basalt: 22 GPa modulus, 280 MPa strength.
- PA12-CF: 80% of typical carbon-filled nylon values at 45°C.

These are generic engineering values, not sheet-specific manufacturer datasheet figures. Fasteners and threads, plate impact loads, nylon creep under bolt heads, heat near motor mounts and cyclic fatigue were not modelled. Natural vibration modes were estimated analytically - arm resonance near hover RPM is possible in any variant, so balance propellers carefully and enable RPM filtering. Poor layer bonding on a printed foot or arm can cause failure at far lower loads.

## What is in the package

- `dxf/karbon` and `dxf/bazalt` - 1:1 cutting profiles in millimetres. Filenames specify laminate thickness and part quantity.
- `druk/czesci_tpu_petg` - STL and 3MF files for the printed accessories used on laminate frames, organised by size.
- `druk/rama_drukowana_10_cali` - complete files for the hobby 10" 3D-printed frame. `komplet-plate` files are pre-arranged for a 200 × 200 mm print bed.
- `step` - full CAD assemblies in 10" and 15" carbon plus the printed version (compatible with FreeCAD and other CAD tools).
- `zrodla` - editable parametric source files for parts and assemblies.
- `dane.json` - complete dimensions, fasteners, masses and calculation outputs for all 11 variants.

## Bill of materials

### Electronics and propulsion

| Size | Max 6S battery size | Motors | Propellers |
| --- | --- | --- | --- |
| 10" | 155 × 50 × 50 mm | 38 mm class, Ø 19 mm bolt circle | 10", M5 hub |
| 11" | 163 × 51 × 52 mm | 38 mm class, Ø 19 mm bolt circle | 11", M5 hub |
| 12" | 171 × 52 × 54 mm | 38 mm class, Ø 19 mm bolt circle | 12", M5 hub |
| 13" | 179 × 53 × 56 mm | 49 mm class, Ø 25 mm bolt circle | 13", M5 hub |
| 15" | 195 × 55 × 60 mm | 49 mm class, Ø 25 mm bolt circle | 15", M5 hub |

You will also need:

- flight controller + 4-in-1 ESC stack (30.5 × 30.5 mm mounting), rated for motor current,
- micro 19 × 19 mm FPV camera,
- video transmitter (VTX) with 20 × 20 mm M2 mounting and RHCP antenna,
- radio receiver matching your transmitter,
- 35 V low-ESR capacitor,
- two 20 mm battery straps with anti-slip silicone,
- current limiter (smoke stopper) for first power-up,
- fireproof LiPo bag or ammunition box for battery storage and charging.

Select motor, KV rating and propeller together using the manufacturer's 6S thrust table. Do not exceed the single-motor thrust assumed in the calculations.

The battery lead and connector must safely carry full aircraft current. For 10", use at least XT90 and 10 AWG wire. For 13"-15", use a larger anti-spark connector (such as AS150) and 8 AWG wire or heavier. For 11"-12", calculate peak current and size up when in doubt. Sustained full throttle can exceed even large connectors, so configure a current limit in the ESC matching the weakest link (battery, connector, wire or ESC).

### Laminate frame materials

- arm sheet: 500 × 400 mm in the thickness listed in the dimensions table,
- bottom & main plate sheet: 500 × 400 mm,
- 3 mm sheet for the top plate and camera side plates (if the bottom/main plates are also 3 mm, cut all plates from one sheet),
- 0/90° woven epoxy laminate (carbon or basalt).

Filament required for printed parts on laminate builds:

| Size | TPU 95A and PETG |
| --- | --- |
| 10" | 31 g TPU and 105 g PETG |
| 11" | 32 g TPU and 129 g PETG |
| 12" | 34 g TPU and 158 g PETG |
| 13" | 36 g TPU and 190 g PETG |
| 15" | 40 g TPU and 266 g PETG |

### Fasteners

Carbon versions:

| Location | Qty | Carbon 10" | Carbon 11" | Carbon 12" | Carbon 13" | Carbon 15" |
| --- | --- | --- | --- | --- | --- | --- |
| arms (with M4 locknut) | 8 | M4 × 20 | M4 × 20 | M4 × 25 | M4 × 30 | M4 × 30 |
| electronics stack (with M3 locknut) | 4 | M3 × 35 | M3 × 35 | M3 × 40 | M3 × 45 | M3 × 45 |
| standoffs from below main plate | 8 | M3 × 8 | M3 × 8 | M3 × 8 | M3 × 10 | M3 × 10 |
| top plate to standoffs | 8 | CSK M3 × 8 | CSK M3 × 8 | CSK M3 × 8 | CSK M3 × 8 | CSK M3 × 8 |
| motors | 16 | M3 × 12 | M3 × 12 | M3 × 14 | M4 × 18 | M4 × 18 |
| landing feet (with M3 locknut) | 8 | M3 × 20 | M3 × 20 | M3 × 25 | M3 × 30 | M3 × 30 |
| video transmitter | 4 | M2 × 6 | M2 × 6 | M2 × 6 | M2 × 8 | M2 × 8 |
| camera cradle | 4 | M2 × 8 | M2 × 8 | M2 × 8 | M2 × 8 | M2 × 8 |

Basalt and 3D-printed (10") versions:

| Location | Qty | Basalt 10" | Basalt 11" | Basalt 12" | Basalt 13" | Basalt 15" | 3D Print 10" |
| --- | --- | --- | --- | --- | --- | --- | --- |
| arms (with M4 locknut) | 8 | M4 × 25 | M4 × 25 | M4 × 30 | M4 × 30 | M4 × 30 | M4 × 45 |
| electronics stack (with M3 locknut) | 4 | M3 × 40 | M3 × 40 | M3 × 45 | M3 × 45 | M3 × 45 | M3 × 60 |
| standoffs from below main plate | 8 | M3 × 10 | M3 × 10 | M3 × 10 | M3 × 10 | M3 × 10 | M3 × 12 |
| top plate to standoffs | 8 | CSK M3 × 8 | CSK M3 × 8 | CSK M3 × 8 | CSK M3 × 8 | CSK M3 × 8 | CSK M3 × 10 |
| motors | 16 | M3 × 14 | M3 × 14 | M3 × 16 | M4 × 18 | M4 × 18 | M3 × 16 |
| landing feet (with M3 locknut) | 8 | M3 × 25 | M3 × 25 | M3 × 25 | M3 × 30 | M3 × 30 | M3 × 35 |
| video transmitter | 4 | M2 × 8 | M2 × 8 | M2 × 8 | M2 × 8 | M2 × 8 | M2 × 10 |
| camera cradle | 4 | M2 × 8 | M2 × 8 | M2 × 8 | M2 × 8 | M2 × 8 | M2 × 8 |

All builds also require: 8× M4 locknuts, 12× M3 locknuts, 4× M5 prop nuts and 8× M3 × 30 mm standoffs (6 mm OD). For the 3D-printed version, add 16× M4 and 44× M3 steel washers (0.5 mm thick).

Motor screws should engage roughly 4 mm of thread. Never install longer screws, as they can pierce motor windings. Sizes 13" and up call for M4 × 18 - if unavailable, shorten M4 × 20 bolts.

### Tools and personal protection

- CNC router with dust extraction (or cutting service) and three 2 mm carbide composite end mills,
- drill press, carbide drill bits (2.2 / 3.2 / 4.3 mm), 90° countersink,
- 3D printer (minimum 200 × 200 mm bed for the full 10" printed frame),
- hex drivers (1.3 / 2 / 2.5 mm) and open-end spanners (5.5 / 7 / 8 mm),
- 60 W+ soldering iron and multimeter,
- medium threadlocker, thin cyanoacrylate glue, double-sided tape, cloth tape, zip ties, braided wire sleeving,
- FFP3 respirator, sealed safety goggles and protective gloves.

## Before you cut

Measure the actual bolt patterns of your motors, electronics stack, camera and VTX with calipers before ordering cuts. The model assumes Ø 19 mm motor mounts up to 12" and Ø 25 mm from 13" up. Manufacturers vary - check your hardware against the DXF files before paying for machining.

Composite machining dust irritates lungs and skin, and carbon dust is electrically conductive and can short electronics. Wear an FFP3 respirator, sealed goggles and gloves, and use active extraction at the cutter. Collect dust wet or with a HEPA vacuum - never blow it away with compressed air.

## Cutting the laminate frame

Sheet footprint required for each part:

| Part | Qty | 10" | 11" | 12" | 13" | 15" |
| --- | --- | --- | --- | --- | --- | --- |
| Bottom plate | 1 | 103 × 103 mm | 108 × 108 mm | 113 × 113 mm | 118 × 118 mm | 128 × 128 mm |
| Arm | 4 | 231 × 36 mm | 251 × 36 mm | 274 × 37 mm | 299 × 42 mm | 342 × 43 mm |
| Main plate | 1 | 103 × 176 mm | 108 × 186 mm | 113 × 196 mm | 118 × 206 mm | 128 × 226 mm |
| Top plate | 1 | 57 × 176 mm | 57 × 186 mm | 57 × 196 mm | 57 × 206 mm | 57 × 226 mm |
| Camera side plate | 2 | 42 × 36 mm | 42 × 36 mm | 42 × 36 mm | 42 × 37 mm | 42 × 37 mm |

Use a 2 mm end mill for the plates and camera side plates. Arms are 8-14 mm thick, so cut their outline with a larger cutter whose flute length exceeds sheet thickness, or use waterjet cutting. Always drill arm holes.

### 1. Cut the laminate parts

Orient fibres along and across the arms. Bond the sheet fully to the spoilboard and cut in shallow passes. DXF profiles do not include cutter-diameter compensation - configure tool offsets in your CAM software.

### 2. Drill holes to size

Use a sacrificial backing board to prevent bottom-side delamination. Drill slowly with dust extraction. Countersink the top plate at 90° from the top face for M3 flat-head screws.

### 3. Smooth and seal all edges

Wet-sand all edges on both sides with 400-grit paper. Round battery strap slots thoroughly so sharp laminate edges cannot slice straps in flight. Seal edges with thin cyanoacrylate glue, let cure fully and wipe all parts clean before installing electronics.

## Printing TPU and PETG parts

Every laminate build uses a TPU 95A camera cradle, antenna mount and battery pad, plus four PETG landing feet. Perimeters and infill match the table below. Print the feet on their side - as oriented in the file - so layers run lengthwise.

## 3D printing the 10" frame

> [!WARNING]
> **Notice: hobby and prototyping use only**  
> The PA12-CF 3D-printed 10" frame is not suitable for professional, commercial or mission-critical operations. Its impact resistance is significantly lower than carbon or basalt laminate, and it should only be used for gentle hobby flying or rapid prototyping.

![3D-printed 10-inch PA12-CF frame render](zdjecia/wersja_drukowana.png)

| Part | Qty | Perimeters | Infill | Part mass |
| --- | --- | --- | --- | --- |
| Arm, PA12-CF | 4 | 8 | 100% | 187 g |
| Bottom plate, PA12-CF | 1 | 6 | 100% | 53 g |
| Main plate, PA12-CF | 1 | 6 | 100% | 81 g |
| Top plate, PA12-CF | 1 | 6 | 100% | 42 g |
| Camera side plate, PA12-CF | 2 | 6 | 60% | 4 g |
| Camera cradle, TPU 95A | 1 | 4 | 40% | 4 g |
| Antenna mount, TPU 95A | 1 | 4 | 40% | 7 g |
| Landing foot, PETG | 4 | 8 | 100% | 27 g |
| Battery pad, TPU 95A | 1 | 3 | 100% | 21 g |

The complete printed frame uses 928 g of PA12-CF, 31 g of TPU 95A and 105 g of PETG. Buy two 1 kg spools of PA12-CF so you have enough for a spare arm.

1. Dry PA12-CF for 12 hours at 80°C (or per the manufacturer's datasheet). Print directly from a filament dryer - damp nylon loses significant strength.
2. Set nozzle, bed and chamber temperatures strictly per your filament datasheet.
3. Print one test arm flat on the bed, bottom down, without supports, rotated 45° (172 × 172 mm diagonal footprint).
4. Check M3 and M4 bolt fit and inspect layer adhesion. Discard any arm with visible delamination.
5. Print the remaining parts plus at least one spare arm.
6. Assemble per the steps below, using steel washers under bolt heads and nuts bearing on nylon (no washers under countersunk heads).
7. Dry-assemble first without threadlocker. After 24 hours, remove motor bolts one by one, apply threadlocker and torque to final tightness; then re-check all remaining fasteners.

Threads must protrude through every locknut. If washers make a bolt too short, step up one length (except on motor screws).

## Assembly (17 steps)

![Exploded assembly view of the FPV frame](zdjecia/rozlozony.png)

1. **Install standoffs on the main plate** - Fasten M3 screws from below the main plate with a drop of medium threadlocker.
2. **Mount the video transmitter (VTX)** - Use M2 screws from below and tighten gently. Never power a VTX without an antenna attached.
3. **Assemble the camera module** - Slide the camera into the TPU cradle and attach the side plates. Leave M2 screws slightly loose for angle adjustment.
4. **Seat camera side plates into the main plate** - Insert tabs into the front slots. If tight, sand the tab lightly rather than widening the slot.
5. **Arrange arms on the bottom plate** - The central wedges must meet cleanly in the middle with no gaps.
6. **Place the main plate over the arms** - Camera facing forward; align all mounting holes coaxially.
7. **Fasten arms with eight M4 bolts** - Insert the four long M3 stack bolts from below at the same time. Tighten M4 bolts in a cross pattern until arms have zero play - stop if the laminate begins to crush.
8. **Attach landing feet** - Angle feet outward toward the motors. Install two M3 bolts from below with locknuts on top of the arms.
9. **Mount motors** - Route wires inward. Apply threadlocker to every bolt. Screws should engage roughly 4 mm of thread - verify thread depth and use a multimeter to confirm zero continuity between phase wires and mounting bolts. Never use a longer screw.
10. **Install the electronics stack** - ESC on bottom, flight controller on top. Soft-mount grommets should compress lightly, never crush. No PCB or solder joint may touch conductive carbon.
11. **Solder motors and power lead** - Solder motor leads to the corner ESC pads and tape them neatly along the arms. Solder the battery lead and low-ESR capacitor observing polarity, sleeve the lead and zip-tie it to a rear standoff. Wire camera, VTX and receiver per your FC diagram.
12. **Install antenna mount and antenna** - Slide the TPU mount onto the rear standoffs, press-fit the antenna and connect it to the VTX.
13. **First power-up - props off** - Connect the battery through a smoke stopper. In the configurator, verify gyro orientation, receiver channels and failsafe. Motor rotation (viewed from above): front-right and rear-left CCW, front-left and rear-right CW. Set a current limit for the weakest link in the power chain, then disconnect the battery.
14. **Install the top plate** - Engage the camera side-plate tabs into the top plate slots. Countersunk M3 heads must sit flush so they cannot damage the battery. Set camera tilt and tighten M2 screws.
15. **Apply the battery pad** - Stick the TPU pad grooves-up, aligning cutouts with the battery strap slots.
16. **Strap the battery with two straps** - Route straps through the slots beneath the top plate and centre the pack for level CG. The battery must not budge when pulled firmly by hand. Secure the power lead, balance plug and strap tails well clear of propellers.
17. **Install propellers only at the flying site** - Mount props only with the battery disconnected, matching rotation direction. Spin each prop by hand to confirm clearance from wires and straps. Clear bystanders, verify disarm switch and zero throttle, then connect the battery.

## Battery safety

Charge LiPo/Li-Ion packs only under supervision, using a balance charger away from flammables. Store packs at storage voltage (roughly half charge). Never reuse a puffed, punctured or crash-damaged battery. After every landing, disconnect the battery first before handling or inspecting the aircraft.

## First flight and inspections

Start with two minutes of calm, low hover well away from people and obstacles. Land, disconnect the battery and check motor temperatures, bolt tightness and landing feet. On the hobby 3D-printed build, inspect motor mounts carefully - if the plastic feels hot or soft, stop flying immediately.

Before every flight, check fasteners and inspect the main plate edges for cracks. On the printed version, replace an arm after any hard impact even if it looks intact. On laminate frames, check edges closely and replace any delaminated arm before flying again.

## Aviation regulations

Takeoff mass exceeds 250 g, so in Poland and the EU you must register as a UAS operator and hold third-party liability insurance. Privately built aircraft of this weight fly in the Open Category (subcategory A3), well clear of uninvolved people and residential/urban areas, up to 120 m AGL. Flying with FPV goggles requires a visual observer maintaining VLOS. Regulatory summary as of December 2026 - always check current rules with your national aviation authority before flying.

- [Civil Aviation Authority of Poland (ULC) - Drones](https://ulc.gov.pl/drony)
- [EASA - Open Category regulations](https://www.easa.europa.eu/en/node/119320)
- [Operator registration (drony.gov.pl)](https://drony.gov.pl)

## Scaling the design

Ready-to-use files are provided for 10", 11", 12", 13" and 15". Do not uniformly scale DXF or STL files in a slicer or CAD tool - doing so will distort hole diameters and plate thicknesses. To generate another size (such as 14"), modify the propeller diameter parameter in the source files and verify structural strength before cutting.

![15-inch carbon FPV drone frame render](zdjecia/calosc_15_cali.png)

## Support the project

All CAD, DXF files and documentation are shared free of charge. If this helped you, you can buy me a coffee.  
👉 **[Buy me a coffee on buycoffee.to/maha](https://buycoffee.to/maha)**

## License and disclaimer

**Author: Matthew Halaba, 2026.**

Released under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). You may download, build, adapt and redistribute the files for non-commercial purposes provided you credit the author, link to the license, indicate changes and share derivatives under the same license.

All files are provided strictly without warranty - you build and fly at your own risk. The full license text is included in `LICENCJA.txt` inside the ZIP archive.
