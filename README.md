# Blooming Mechanism

A 3D-printed manual blooming flower modeled after a lisianthus — my favorite flower, built for **Mechanical Manufacturing** (NYCU, Apr 2025).

<p align="center">
<img width="680" alt="Demo" src="https://github.com/user-attachments/assets/f0c242f7-dbc9-4643-9850-eff7894813e7" />
</p>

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
      &lt;!-- 拖進手繪草圖後，將該 &lt;img&gt; 的 width 改為 &quot;100%&quot; 並刪掉 height --&gt;
      [把「手繪草圖」拖進這一行]
      &lt;br /&gt;
      &lt;sub&gt;&lt;b&gt;1. Initial Sketch &amp;amp; Gear Sizing&lt;/b&gt;&lt;br/&gt;5 petals · 10 teeth · M=1 · D=25 mm · 20° pressure angle&lt;/sub&gt;
    &lt;/td&gt;
    &lt;td align=&quot;center&quot; width=&quot;50%&quot;&gt;
      &lt;!-- 拖進 SolidWorks 動作 GIF 後，將該 &lt;img&gt; 的 width 改為 &quot;100%&quot; 並刪掉 height --&gt;
      [把「SolidWorks 動作 GIF」拖進這一行]
      &lt;br /&gt;
      &lt;sub&gt;&lt;b&gt;2. SolidWorks Motion Study&lt;/b&gt;&lt;br/&gt;Checking mesh clearance and hub stop-block limits&lt;/sub&gt;
    &lt;/td&gt;
  &lt;/tr&gt;
&lt;/table&gt;

&lt;details&gt;
  &lt;summary&gt;Click to view 2D Engineering Drawing &amp;amp; Exploded View&lt;/summary&gt;
  &lt;p align=&quot;center&quot;&gt;
    &lt;!-- 拖進 2D 工程圖 / 爆炸圖後，將 width 改為 &quot;700&quot; 並刪掉 height --&gt;
    [把「2D 工程圖 / 等角爆炸圖」拖進這一行]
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
  &lt;!-- 拖進列印前後對比圖後，將 width 改為 &quot;680&quot; 並刪掉 height --&gt;
  [把「齒條列印前後對比圖」拖進這一行]
&lt;/p&gt;

---

## Reflection &amp; Next Steps

This project was my first full loop from hand-calculated gear geometry to toleranced 3D printing and physical debugging. Measuring how a 0.6 mm print shrinkage changes a transition fit into a loose slip taught me far more about DFM than CAD alone. If I revisit this design, I'd revise the rack-stem bore to `Ø 3.6 mm` for a press-free mechanical lock and explore a compact servo drive at the base.

---

## Files

```text
blooming-mechanism/
├── README.md
└── cad/        # SolidWorks parts/assembly (.SLDPRT, .SLDASM, .STEP) & 2D drawing PDF
```
