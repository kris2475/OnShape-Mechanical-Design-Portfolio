# Parametric CAD Portfolio: Transitioning from Tinkercad to Onshape

This repository documents my structured upskilling in **Onshape**, a browser-based, parametric 3D CAD platform that closely mirrors the feature-tree architecture and assembly workflows of SolidWorks. 

Having previously worked in **Tinkercad** (a direct-modelling tool built around boolean solid primitives) my objective here has been to master **feature-based parametric design**. Rather than pushing and pulling static shapes, I am focusing on fully constrained 2D sketches, robust parent-child feature dependencies, multi-body Part Studios, and kinematic assemblies with defined degrees of freedom (DoF).

---

## Current Proficiency & Skill Progression

* **Current Level:** Upper-Beginner / Developing Intermediate in Parametric CAD.
* **Core Competencies Acquired:**
  * **Sketching & Design Intent:** Creating fully defined 2D sketches using geometric constraints (tangency, concentricity, symmetry, collinearity) and dimensional relations to ensure predictable model updates.
  * **Solid & Surface Feature Trees:** Building clean, non-destructive feature histories utilising **Extrude**, **Revolve**, **Sweep**, **Loft**, **Shell**, **Draft**, **Split**, and **Boolean** operations.
  * **Multi-Part Studios:** Designing interrelated components within a single Part Studio to share master sketches and reference geometry before instantiating them into assemblies.
  * **Kinematic Assemblies:** Applying **Mate Connectors** and high-level mates (**Fastened**, **Revolute**, **Slider**, and **Group**) to restrict degrees of freedom and validate mechanical motion.

---

## Primary Curriculum & References
* ***Onshape Fundamentals Workbook* (1st Ed., 2025–2026)** by Ed Charlwood, Jake O. Sugden, and Joshua Manley (CADclass)
* Independent community CAD challenges, mechanical reference drawings, and Onshape Learning Centre documentation.

---

## Featured Kinematic Assemblies

Unlike traditional CAD systems that require multiple point-to-point mates (e.g., concentric + coincident) to constrain a single joint, Onshape uses explicit **Mate Connectors** to define local coordinate systems and constrain multiple degrees of freedom simultaneously.

### 1. Pizza Cutter Assembly
A three-component functional assembly comprising a contoured handle, axle pin, and rotary cutting wheel.

* **Modelling Workflow:** Created separate parts for the handle, pin, and blade, paying attention to radial clearances around the blade guard and axle bore.
* **Assembly Constraints:**
  * **Fastened Mate:** Fixed the axle pin rigidly to the handle housing (0 DoF).
  * **Revolute Mate:** Constrained the cutting wheel to the axle pin using central Mate Connectors, isolating a single rotational degree of freedom around the pin's Z-axis while locking axial translation.

<video src="Hinge-ezgif.com-video-to-gif-converter.gif" controls width="720" title="Pizza Cutter Assembly Motion Study"></video>

*(Fallback static render: `![Pizza Cutter Assembly](./media/pizza-cutter.png)`)*

---

### 2. Door Hinge Assembly
A multi-part mechanical barrel hinge designed to test knuckle alignment, leaf clearance, and constrained angular rotation.

* **Modelling Workflow:** Modelled two interlocking hinge leaves with alternating knuckles and countersunk mounting holes, alongside a central hinge pin.
* **Assembly Constraints:**
  * **Group Mate:** Locked the stationary hinge leaf and central pin together into a rigid sub-group.
  * **Revolute Mate:** Applied between the knuckle bore of the moving leaf and the stationary pin axis to validate smooth swing kinematics without knuckle interference.

<video src="./media/door-hinge-assembly.mp4" controls width="720" title="Door Hinge Assembly Motion Study"></video>

*(Fallback static render: `![Door Hinge Assembly](./media/door-hinge.png)`)*

---

## Technical Part Modelling Breakdown

The models below chart my progression from basic prismatic extrusions to complex multi-plane lofting and helical sweeps.

### 1. Prismatic Parts, Patterns & Surface Wrapping
* **Bearing Bracket (`Bearing1`):** Focused on sketch efficiency and design intent. Built a bossed cylindrical housing connected to a slotted mounting plate, maintaining concentricity and tangency constraints so slot dimensions update cleanly.
* **Spur Gear (`Gear`):** Generated a single tooth profile on a pitch circle, extruded the base blank, and used a **Circular Pattern** feature to propagate the teeth around the central axis. Finished with a **Boolean** subtraction to cut a keyed bore for shaft torque transmission.
* **Hex Key Holder:** Practised creating offset/angled planes and blind hexagonal pocket extrusions with uniform edge **Fillets** for 3D-printability.
* **Brick Ring:** Combined precision boss geometry (interlocking studs) on an external flat face with the **Wrap** tool to project and emboss text cleanly onto the curved inner cylindrical wall without distortion.

### 2. Turned Geometries & Multi-Body Part Studios
* **Chess Piece (`Bishop`) & Trophy:** Used closed half-section profiles and **Revolve** features around a central construction axis. Practised breaking complex turned silhouettes into discrete sequential revolves for cleaner feature management.
* **Lollipop:** Combined spherical and cylindrical profile revolves into a single unified part.
* **Saturn V Rocket & Classic Donut:** Explored multi-part workflows within a single Part Studio. Used the **Split** tool to separate fuselage stages and icing layers into distinct bodies (`Part 1` through `Part 10`), applying **Thicken** and **Fillet** features to create realistic surface transitions.
* **5.56×45mm NATO Cartridge:** Modelled a two-part assembly (casing and projectile) in a single Part Studio using stepped cylindrical extrusions and an ogive **Revolve** for the bullet tip.

### 3. Path-Based Modelling: Sweeps & Helices
* **Carabiner:** Constructed a continuous closed loop path (`Sketch 1`) and swept a rectangular profile (`Sweep 1`) along the trajectory. Added an interlocking nose notch and recessed custom typography via secondary extrusions.
* **Paper Clip:** Defined a continuous multi-bend wire path on a 2D plane and used **Sweep** with a circular profile to maintain constant cross-sectional diameter through tight bend radii.
* **Coil Spring:** Generated a cylindrical surface reference (`Extrude 1`), projected a **Helix** curve with defined pitch and turn count, swept a circular wire profile along the helical path, and used **Delete Part** to clean up the temporary construction cylinder.

### 4. Multi-Section Lofting & Thin-Walled Shells
* **Ergonomic Grip (`Grip2`):** Built four parallel offset planes (`Plane 1`–`Plane 4`) containing varied cross-sectional profiles. Used **Loft** with a guide curve to interpolate smooth, ergonomic finger grooves across the changing sections.
* **Faceted Vase:** Lofted across multiple polygonal profiles on offset planes to generate a tapered, fluted exterior, then applied the **Shell** feature to hollow the interior with a uniform wall thickness.
* **Finger Surfboard:** Blended aerofoil-inspired cross-sections across four construction planes via **Loft** to shape the rocker and hull, followed by an extruded skeg/fin and perimeter edge fillets.

### 5. Foundational Mechanism Studies
* **Piston & Cylinder:** Constrained a cylindrical rod inside a hexagonal housing using a **Slider** mate to restrict motion strictly to linear translation along a single axis.
* **Basic Moving Assembly:** Grounded a filleted base block and attached a lever arm via a **Revolute** mate to test rotational pivot behaviour before moving on to multi-part assemblies.

---

## Repository Structure

```text
├── media/
│   ├── pizza-cutter-assembly.mp4
│   ├── door-hinge-assembly.mp4
│   └── renders/
└── README.md
```

---

## Next Steps in Development
* **Parametric Configurations & Variables:** Implementing Onshape Variable Studios and configuration tables to drive families of parts from shared parameters.
* **Assembly Limits & Gear Relations:** Adding angular/linear mate limits and mechanical gear/rack-and-pinion relations.
* **2D Technical Drawings:** Producing orthographic views, section views, and GD&T callouts for manufacturing readiness.
