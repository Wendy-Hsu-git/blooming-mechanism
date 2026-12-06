# Blooming Mechanism

A 3D-printed manual blooming flower modeled after a lisianthus — my favorite flower, built for **Mechanical Manufacturing** (NYCU, Apr 2025).

&lt;!-- 1. 結果影片放最前面：審委點進來 3 秒內直接看到機構會動 --&gt;
&lt;p align=&quot;center&quot;&gt;
  &lt;!-- 直接把壓縮好的結果影片 (&lt;10 MB) 拖進來替換下方這行 --&gt;
  [[Drag &amp; Drop Result Demo Video (.mp4) Here](https://github.com/user-attachments/assets/daf6dcfb-eae3-4113-8025-733d20617a2c)]
&lt;/p&gt;

&lt;p align=&quot;center&quot;&gt;
  &lt;em&gt;Manual stem-pull actuation driving 5 petals simultaneously via a rack-and-pinion linkage.&lt;/em&gt;
&lt;/p&gt;

---

## Inspiration & Design Concept

I wanted to build a mechanical flower as a personal gift—something tactile that opens like a real lisianthus bud (~80° opening angle, 4–5 cm bud diameter) rather than a stiff decorative model.

Most commercial motorized blooming flowers use a worm gear, which is harder to model and parameterize cleanly. To keep the mechanism simple and reliable for manual stem-pulling, I replaced it with a **rack-and-pinion transmission** and added two practical features to the base hub:
* **Stop blocks** to prevent adjacent petal gears from interfering at full open/close.
* **Extended guide walls** to keep the central rack from tilting or wobbling when pulled by hand.

---

## From Sketch to Motion

&lt;table&gt;
  &lt;tr&gt;
    &lt;td align=&quot;center&quot; width=&quot;50%&quot;&gt;
      &lt;img src=&quot;media/sketch.jpg&quot; width=&quot;100%&quot; alt=&quot;Initial hand sketch and gear calculations&quot; /&gt;&lt;br /&gt;
      &lt;sub&gt;&lt;b&gt;1. Initial Sketch &amp;amp; Gear Sizing&lt;/b&gt;&lt;br/&gt;5 petals · 10 teeth · M=1 · D=25 mm · 20° pressure angle&lt;/sub&gt;
    &lt;/td&gt;
    &lt;td align=&quot;center&quot; width=&quot;50%&quot;&gt;
      &lt;img src=&quot;media/solidworks_motion.gif&quot; width=&quot;100%&quot; alt=&quot;SolidWorks motion study GIF&quot; /&gt;&lt;br /&gt;
      &lt;sub&gt;&lt;b&gt;2. SolidWorks Motion Study&lt;/b&gt;&lt;br/&gt;Checking mesh clearance and hub stop-block limits&lt;/sub&gt;
    &lt;/td&gt;
  &lt;/tr&gt;
&lt;/table&gt;

&lt;details&gt;
  &lt;summary&gt;Click to view 2D Engineering Drawing &amp;amp; Exploded View&lt;/summary&gt;
  &lt;p align=&quot;center&quot;&gt;
    &lt;img src=&quot;media/exploded_and_2d.jpg&quot; width=&quot;700&quot; alt=&quot;Exploded view and 2D drawing&quot; /&gt;
  &lt;/p&gt;
&lt;/details&gt;

---

## Fabrication Takeaways (PLA, FDM)

Turning CAD into a smooth physical mechanism required fixing two real printing issues:

1. **Printer &amp; Cooling (D-Force_300_V3 → Bambu Lab A1):**  
   Early racks printed on an older delta printer had melted teeth, stringing, and fused support residue between teeth. Increasing tooth thickness/pitch with tree supports helped, and switching to a **Bambu Lab A1** (PLA, 180–220 °C nozzle, 40–60 °C bed) cleanly resolved the tooth geometry.
2. **Post-Processing &amp; Friction:**  
   Removed sharp overhangs in CAD, cleaned burrs with sandpaper and a rotary tool, and lubricated the gear teeth with sewing machine oil so all 5 petals move smoothly on a single pull.

### Measured 3D-Printing Shrinkage (~0.5–0.6 mm)

| Feature | Designed | Actual Printed | Fit &amp; Lesson Learned |
| :--- | :--- | :--- | :--- |
| M3 pivot holes (2.4 mm thread) | `Ø 3.5 mm` | `Ø 2.9 mm` | Free rotation with M3 screw/nut |
| Holder guide hole (3.0 mm stem) | `Ø 4.0 mm` | `Ø 3.4 mm` | Smooth sliding clearance |
| Core rack hole (3.0 mm stem) | `Ø 3.5 (+0.3/-0) mm` | `Ø 3.2 mm` | Slipped under 5-gear load; bonded with glue (revise to `Ø 3.6 mm`) |

&lt;p align=&quot;center&quot;&gt;
  &lt;img src=&quot;media/rack_before_after.jpg&quot; width=&quot;680&quot; alt=&quot;Rack print comparison before and after&quot; /&gt;
&lt;/p&gt;

---

## Reflection &amp; Next Steps

This project was my first full loop from hand-calculated gear geometry to toleranced 3D printing and physical debugging. Measuring how a 0.6 mm print shrinkage changes a transition fit into a loose slip taught me far more about DFM than CAD alone. If I revisit this design, I'd revise the rack-stem bore to `Ø 3.6 mm` for a press-free mechanical lock and explore a compact servo drive at the base.

---

## Files

```text
blooming-mechanism/
├── README.md
├── cad/        # SolidWorks parts/assembly (.SLDPRT, .SLDASM, .STEP) & 2D drawing PDF
└── media/      # Demo video, hand sketch, SolidWorks motion GIF, and print photos
```
