# Blooming Mechanism

A hand-operated, 3D-printed mechanical flower modeled on a lisianthus bud. Course project for Mechanical Manufacturing at National Yang Ming Chiao Tung University (NYCU), April 2025.

<table>
  <tr>
    <td width="45%" align="center">
      <img src="https://github.com/user-attachments/assets/3f4c8bf2-a2bf-4dd3-97e2-a90ad7c369dc" alt="Finished flower with organza petals" width="100%" />
    </td>
    <td width="55%" align="center">
      <video src="https://github.com/user-attachments/assets/127bed5a-4334-4c56-a4f7-d46f273d56be" controls muted width="100%"></video>
    </td>
  </tr>
</table>

## Overview

Pulling the stem downward drags a central rack, the rack turns five petal gears, and the petals rotate open. I designed, printed, and assembled the mechanism and made the petals myself.

I wanted to give friends and family something tactile that opens like a real lisianthus instead of a static model. The design targets came from the real flower: an opening angle of about 80° and a bud diameter of 4–5 cm.

## Design

Commercial motorized blooming flowers mostly use a worm gear, which I found harder to draw and parameterize. I used a rack-and-pinion transmission instead. I added two features to the base hub:

- **Stop blocks** that keep neighboring petal gears from colliding when the flower is fully open or closed.
- **Extended guide walls** that keep the central rack from tilting or wobbling when the stem is pulled by hand.

<p align="center">
  <img width="420" alt="Stop blocks and guide walls on the base hub" src="https://github.com/user-attachments/assets/708e3d2e-d5bc-454c-b564-ee02b5995ece" />
</p>

<p align="center"><sub>Stop blocks and extended guide walls on the base hub.</sub></p>

**Gear sizing.** 5 petals, 10 teeth, module 1, D = 25 mm, 20° pressure angle.

<p align="center">
  <img width="640" alt="Initial sketch and gear sizing" src="https://github.com/user-attachments/assets/1b249f71-bf12-4162-ab47-0c7af2e8ef37" />
</p>

<p align="center"><sub>Initial sketch with target dimensions and gear parameters.</sub></p>

**Motion study.** I used a SolidWorks motion study to check mesh clearance and the travel limits set by the stop blocks.

https://github.com/user-attachments/assets/7d6a56f7-5058-4227-8d6a-a62219583e74

<details>
<summary>2D engineering drawing and exploded view</summary>

<br />

<p align="center">
  <img width="640" alt="2D engineering drawing" src="https://github.com/user-attachments/assets/76b57274-b54a-4c13-a6f5-8c7fa76c2084" />
</p>

<p align="center">
  <img width="640" alt="Exploded view" src="https://github.com/user-attachments/assets/a9630fde-fc8b-4a5f-95f9-3981b655413e" />
</p>

</details>

## Petals

The petals are made of organza over a wire frame. Thin wires run along each petal as a skeleton and hold its shape, and the organza forms the translucent surface. Each petal is attached to one of the five petal gears through its mounting tab, so the gear's rotation opens and closes the petal.

I chose organza and wire because they are light, so the gears carry little load, and the wires keep the petals from collapsing when the flower opens.

## Fabrication

All parts are PLA, printed with a 180–220 °C nozzle and a 40–60 °C bed. PLA is easy to print and warps little, but it has low heat resistance.

### Problem 1: Melted rack teeth

My first racks were printed on a D-Force_300_V3 delta printer. The teeth melted and strung, and support residue between the teeth was hard to remove. I traced this to three causes: the older machine could not resolve fine parts, the nozzle dwelled too long at too high a temperature with weak cooling, and it kept extruding during travel moves.

I first increased the rack tooth thickness, depth, and pitch, and switched to tree supports. I then moved the print to a Bambu Lab A1, which improved tooth quality considerably and resolved both the accuracy and heat problems.

<p align="center">
  <img width="640" alt="Racks from the D-Force_300_V3 and the Bambu Lab A1" src="https://github.com/user-attachments/assets/b78b3b5b-3926-4f97-9fa6-9f1ed3cfc3e7" />
</p>

<p align="center"><sub>Left: D-Force_300_V3 and its racks. Right: Bambu Lab A1 and its rack.</sub></p>

### Problem 2: Rough surfaces

Rough printed surfaces made assembly harder and increased friction between gears. I lowered the print speed, adjusted the temperature, and removed thin or overhanging corners in CAD to avoid over-melting and material buildup. After printing, I sanded the parts, cleaned them with a rotary tool, and oiled the gear teeth with sewing machine oil. Screw tightness also affected how smoothly the gears turned.

### Measured 3D-Printing Shrinkage (~0.5–0.6 mm)

| Feature | Designed | Actual Printed | Fit & Lesson Learned |
| :--- | :--- | :--- | :--- |
| M3 pivot holes (2.4 mm thread) | `Ø 3.5 mm` | `Ø 2.9 mm` | Free rotation with M3 screw and nut |
| Core rack hole (3.0 mm stem) | `Ø 3.5 (+0.3/-0) mm` | `Ø 3.2 mm` | Transition fit. The stem slipped under the load of five gears, so I bonded it with glue (revise to `Ø 3.6 mm`) |
| Holder guide hole (3.0 mm stem) | `Ø 4.0 mm` | `Ø 3.4 mm` | Smooth sliding clearance |

<p align="center">
  <img width="640" alt="Assembly fit close-ups" src="https://github.com/user-attachments/assets/598373ca-f6ee-495b-bf38-bd821cf28ffb" />
</p>

<p align="center"><sub>Left to right: petal gears on the hub, rack on the stem, holder on the stem.</sub></p>

## Reflection

This project was my first full cycle from concept to a printed, assembled part. I had to account for print shrinkage, choose fits deliberately, and fix problems I only saw after printing. While researching, I found that similar designs have been studied widely. That pushed me to make my own version parameterized and reliable.

For the next revision, I would change the rack bore to `Ø 3.6 mm` so it holds the stem without glue. I would also test the gear-rack fit and tolerances more systematically, make the design modular, evaluate a motor drive, and improve the petal shape and fabrication method.

## Files

```text
blooming-mechanism/
├── README.md
└── cad/        # SolidWorks parts/assembly (.SLDPRT, .SLDASM, .STEP)
```
