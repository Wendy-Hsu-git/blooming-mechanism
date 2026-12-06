# Blooming Mechanism

![SolidWorks](https://img.shields.io/badge/CAD-SolidWorks-red)
![Material](https://img.shields.io/badge/Material-PLA-blue)
![Printer](https://img.shields.io/badge/Printer-Bambu%20Lab%20A1-green)
![Course](https://img.shields.io/badge/NYCU-Mechanical%20Manufacturing-lightgrey)

A 3D-printed manual blooming flower modeled after a lisianthus — my favorite flower, built for Mechanical Manufacturing (NYCU, Apr 2025).

https://github.com/user-attachments/assets/127bed5a-4334-4c56-a4f7-d46f273d56be

## Inspiration & Design Concept

I wanted to build a mechanical flower as a personal gift — something tactile that opens like a real lisianthus bud (~80° opening angle, 4–5 cm bud diameter) rather than a stiff decorative model.

Most commercial motorized blooming flowers use a worm gear, which is harder to model and parameterize cleanly. To keep the mechanism simple and reliable for manual stem-pulling, I replaced it with a **rack-and-pinion transmission** and added two practical features to the base hub:

- **Stop blocks** to prevent adjacent petal gears from interfering at full open/close.
- **Extended guide walls** to keep the central rack from tilting or wobbling when pulled by hand.

<p align="center">
  <img width="420" alt="Hub features" src="https://github.com/user-attachments/assets/708e3d2e-d5bc-454c-b564-ee02b5995ece" />
</p>

## From Sketch to Motion

### 1. Initial Sketch & Gear Sizing

5 petals · 10 teeth · M = 1 · D = 25 mm · 20° pressure angle

<p align="center">
  <img width="640" alt="Initial sketch and gear sizing" src="https://github.com/user-attachments/assets/1b249f71-bf12-4162-ab47-0c7af2e8ef37" />
</p>

### 2. SolidWorks Motion Study

Checking mesh clearance and hub stop-block limits.

https://github.com/user-attachments/assets/7d6a56f7-5058-4227-8d6a-a62219583e74

<details>
<summary>Click to view 2D Engineering Drawing & Exploded View</summary>

<br />

<p align="center">
  <img width="640" alt="2D Engineering Drawing" src="https://github.com/user-attachments/assets/76b57274-b54a-4c13-a6f5-8c7fa76c2084" />
</p>

<p align="center">
  <img width="640" alt="Exploded View" src="https://github.com/user-attachments/assets/a9630fde-fc8b-4a5f-95f9-3981b655413e" />
</p>

</details>

## Fabrication Takeaways (PLA, FDM)

Turning CAD into a smooth physical mechanism required fixing two real printing issues:

1. **Printer & Cooling (D-Force_300_V3 → Bambu Lab A1)**
   Early racks printed on an older delta printer had melted teeth, stringing, and fused support residue between teeth because of limited machine precision, excessive nozzle dwell/temperature, and insufficient cooling. Increasing tooth thickness/pitch with tree supports helped, and switching to a **Bambu Lab A1** (PLA, 180–220 °C nozzle, 40–60 °C bed) cleanly resolved both the dimensional accuracy and thermal deformation issues.

2. **Post-Processing & Friction**
   Removed sharp overhangs in CAD, cleaned burrs with sandpaper and a rotary tool, and lubricated the gear teeth with sewing machine oil so all 5 petals move smoothly on a single pull.

### Measured 3D-Printing Shrinkage (~0.5–0.6 mm)

| Feature | Designed | Actual Printed | Fit & Lesson Learned |
| :--- | :--- | :--- | :--- |
| M3 pivot holes (2.4 mm thread) | `Ø 3.5 mm` | `Ø 2.9 mm` | Free rotation with M3 screw/nut |
| Core rack hole (3.0 mm stem) | `Ø 3.5 (+0.3/-0) mm` | `Ø 3.2 mm` | Slipped under 5-gear load; bonded with glue (revise to `Ø 3.6 mm`) |
| Holder guide hole (3.0 mm stem) | `Ø 4.0 mm` | `Ø 3.4 mm` | Smooth sliding clearance |

<details>
<summary>View close-ups of the assembly fit</summary>

<br />

<p align="center">
  <img width="640" alt="Assembly fit close-ups" src="https://github.com/user-attachments/assets/598373ca-f6ee-495b-bf38-bd821cf28ffb" />
</p>

</details>

<p align="center">
  <img width="640" alt="Design vs. printed comparison" src="https://github.com/user-attachments/assets/b78b3b5b-3926-4f97-9fa6-9f1ed3cfc3e7" />
</p>

## Reflection & Next Steps

This project was my first full loop from hand-calculated gear geometry to toleranced 3D printing and physical debugging. Measuring how a 0.6 mm print shrinkage changes a transition fit into a loose slip taught me far more about DFM than CAD alone.

If I revisit this design, I'd revise the rack-stem bore to `Ø 3.6 mm` for a press-free mechanical lock and explore a compact servo drive at the base.

## Files

```text
blooming-mechanism/
├── README.md
└── cad/        # SolidWorks parts/assembly (.SLDPRT, .SLDASM, .STEP) & 2D drawing PDF
```
