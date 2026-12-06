# Blooming Mechanism

A 3D-printed manual blooming flower modeled after a lisianthus — my favorite flower, built for **Mechanical Manufacturing** (NYCU, Apr 2025).

<div align="center">
  <table>
    <tr>
      <td width="380">

https://github.com/user-attachments/assets/127bed5a-4334-4c56-a4f7-d46f273d56be

      </td>
    </tr>
  </table>
</div>

---

## Inspiration &amp; Design Concept

<table>
  <tr>
    <td valign="top">
      <p>I wanted to build a mechanical flower as a personal gift—something tactile that opens like a real lisianthus bud (~80° opening angle, 4–5 cm bud diameter) rather than a stiff decorative model.</p>
      <p>Most commercial motorized blooming flowers use a worm gear, which is harder to model and parameterize cleanly. To keep the mechanism simple and reliable for manual stem-pulling, I replaced it with a <strong>rack-and-pinion transmission</strong> and added two practical features to the base hub:</p>
      <ul>
        <li><strong>Stop blocks</strong> to prevent adjacent petal gears from interfering at full open/close.</li>
        <li><strong>Extended guide walls</strong> to keep the central rack from tilting or wobbling when pulled by hand.</li>
      </ul>
    </td>
    <td align="center" width="340">
      <img width="320" alt="features" src="https://github.com/user-attachments/assets/708e3d2e-d5bc-454c-b564-ee02b5995ece" />
      <br />
      <sub>Hub stop blocks &amp; guide walls in CAD</sub>
    </td>
  </tr>
</table>

---

## From Sketch to Motion

<table>
  <tr>
    <td align="center" width="50%">
      <img width="100%" alt="Initial hand sketch" src="https://github.com/user-attachments/assets/1b249f71-bf12-4162-ab47-0c7af2e8ef37" />
      <br />
      <sub><b>1. Initial Sketch &amp; Gear Sizing</b><br/>5 petals · 10 teeth · M=1 · D=25 mm · 20° pressure angle</sub>
    </td>
    <td align="center" width="50%">

https://github.com/user-attachments/assets/7d6a56f7-5058-4227-8d6a-a62219583e74

      <br />
      <sub><b>2. SolidWorks Motion Study</b><br/>Checking mesh clearance and hub stop-block limits</sub>
    </td>
  </tr>
</table>

<details>
  <summary>Click to view 2D Engineering Drawing &amp; Exploded View</summary>
  <p align="center">
    <img width="700" alt="2D Engineering Drawing" src="https://github.com/user-attachments/assets/76b57274-b54a-4c13-a6f5-8c7fa76c2084" />
    <br /><br />
    <img width="700" alt="Exploded View" src="https://github.com/user-attachments/assets/a9630fde-fc8b-4a5f-95f9-3981b655413e" />
  </p>
</details>

---

## Fabrication Takeaways (PLA, FDM)

Turning CAD into a smooth physical mechanism required fixing two real printing issues:

1. **Printer Precision &amp; Thermal Effects (D-Force_300_V3 → Bambu Lab A1):**  
   Early racks printed on an older delta printer suffered from melted teeth, stringing, and fused support residue between teeth because of limited machine precision, excessive nozzle dwell/temperature, and insufficient cooling. Increasing tooth thickness/pitch with tree supports helped, and switching to a **Bambu Lab A1** (PLA, 180–220 °C nozzle, 40–60 °C bed) cleanly resolved both the dimensional accuracy and thermal deformation issues.
2. **Post-Processing &amp; Friction:**  
   Removed sharp overhangs in CAD, cleaned burrs with sandpaper and a rotary tool, and lubricated the gear teeth with sewing machine oil so all 5 petals move smoothly on a single pull.

### Measured 3D-Printing Shrinkage (~0.5–0.6 mm)

| Feature | Designed | Actual Printed | Fit &amp; Lesson Learned |
| :--- | :--- | :--- | :--- |
| M3 pivot holes (2.4 mm thread) | `Ø 3.5 mm` | `Ø 2.9 mm` | Free rotation with M3 screw/nut |
| Core rack hole (3.0 mm stem) | `Ø 3.5 (+0.3/-0) mm` | `Ø 3.2 mm` | Slipped under 5-gear load; bonded with glue (revise to `Ø 3.6 mm`) |
| Holder guide hole (3.0 mm stem) | `Ø 4.0 mm` | `Ø 3.4 mm` | Smooth sliding clearance |

<details>
  <summary>View close-ups of the assembly fit</summary>
  <p align="center">
    <img width="700" alt="Assembly fit close-ups" src="https://github.com/user-attachments/assets/598373ca-f6ee-495b-bf38-bd821cf28ffb" />
  </p>
</details>

<p align="center">
  <img width="680" alt="Rack print comparison" src="https://github.com/user-attachments/assets/b78b3b5b-3926-4f97-9fa6-9f1ed3cfc3e7" />
  <br />
  <sub>Left: D-Force_300_V3 (melted teeth &amp; stringing) · Right: Bambu Lab A1 (clean tooth profile)</sub>
</p>

---

## Reflection &amp; Next Steps

This project was my first full loop from hand-calculated gear geometry to toleranced 3D printing and physical debugging. Measuring how a 0.6 mm print shrinkage changes a transition fit into a loose slip taught me far more about DFM than CAD alone. If I revisit this design, I'd revise the rack-stem bore to `Ø 3.6 mm` for a press-free mechanical lock and explore a compact servo drive at the base.
