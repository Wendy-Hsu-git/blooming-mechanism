# blooming-mechanism
A 3D-printed manual blooming flower modeled after a balloon flower (Platycodon), built for Mechanical Manufacturing (NYCU, Apr 2025).<!-- 1. 結果影片放最前面：審委點進來 3 秒內直接看到機構會動 -->
<p align="center">
<!-- 直接把壓縮好的結果影片 (<10 MB) 拖進來替換下方這行 -->
[Drag & Drop Result Demo Video (.mp4) Here]
</p><p align="center">
<em>Manual stem-pull actuation driving 5 petals simultaneously via a rack-and-pinion linkage.</em>
</p>Inspiration & Design ConceptI wanted to build a mechanical flower as a personal gift—something tactile that opens like a real Platycodon bud (~80° opening angle, 4–5 cm bud diameter) rather than a stiff decorative model.Most commercial motorized blooming flowers use a worm gear, which is harder to model and parameterize cleanly. To keep the mechanism simple and reliable for manual stem-pulling, I replaced it with a rack-and-pinion transmission and added two practical features to the base hub:Stop blocks to prevent adjacent petal gears from interfering at full open/close.Extended guide walls to keep the central rack from tilting or wobbling when pulled by hand.From Sketch to Motion<table>
<tr>
<td align="center" width="50%">
<img src="media/sketch.jpg" width="100%" alt="Initial hand sketch and gear calculations" /><br />
<sub><b>1. Initial Sketch &amp; Gear Sizing</b><br/>5 petals · 10 teeth · M=1 · D=25 mm · 20° pressure angle</sub>
</td>
<td align="center" width="50%">
<img src="media/solidworks_motion.gif" width="100%" alt="SolidWorks motion study GIF" /><br />
<sub><b>2. SolidWorks Motion Study</b><br/>Checking mesh clearance and hub stop-block limits</sub>
</td>
</tr>
</table><details>
<summary>Click to view 2D Engineering Drawing &amp; Exploded View</summary>
<p align="center">
<img src="media/exploded_and_2d.jpg" width="700" alt="Exploded view and 2D drawing" />
</p>
</details>Fabrication Takeaways (PLA, FDM)Turning CAD into a smooth physical mechanism required fixing two real printing issues:Printer & Cooling (D-Force_300_V3 → Bambu Lab A1):Early racks printed on an older delta printer had melted teeth, stringing, and fused support residue between teeth. Increasing tooth thickness/pitch with tree supports helped, and switching to a Bambu Lab A1 (PLA, 180–220 °C nozzle, 40–60 °C bed) cleanly resolved the tooth geometry.Post-Processing & Friction:Removed sharp overhangs in CAD, cleaned burrs with sandpaper and a rotary tool, and lubricated the gear teeth with sewing machine oil so all 5 petals move smoothly on a single pull.Measured 3D-Printing Shrinkage (~0.5–0.6 mm)FeatureDesignedActual PrintedFit & Lesson LearnedM3 pivot holes (2.4 mm thread)Ø 3.5 mmØ 2.9 mmFree rotation with M3 screw/nutHolder guide hole (3.0 mm stem)Ø 4.0 mmØ 3.4 mmSmooth sliding clearanceCore rack hole (3.0 mm stem)Ø 3.5 (+0.3/-0) mmØ 3.2 mmSlipped under 5-gear load; bonded with glue (revise to Ø 3.6 mm)<p align="center">
<img src="media/rack_before_after.jpg" width="680" alt="Rack print comparison before and after" />
</p>
