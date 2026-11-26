Create a parametric real-scale EV battery module cooling plate of Aluminum 6061-T6 in FreeCAD in a new document named "EV_CoolingPlate" (set the object and document Label to "EV_CoolingPlate"). Build all geometry directly in millimeter units at full scale using exact analytical primitives and sweeps (do not scale after building), centered at the origin in X and Y with the bottom face at Z = 0:

1. Base Plate:
   - Extrude a rectangular plate: 480.0 mm (X: -240 to +240) × 300.0 mm (Y: -150 to +150) × 24.0 mm (Z: 0 to 24).
   - Apply 12.0 mm fillets to all four vertical outer corners.

2. Mounting Holes:
   - Cut 4 vertical through-holes (16.5 mm diameter, radius 8.25 mm) inset 30.0 mm from the X and Y outer edges, centered at (±210.0, ±120.0) mm.

3. Inlet & Outlet Pipe Bosses:
   - Centered at the plate midplane Z = 12.0 mm, fuse two horizontal cylindrical outer pipe bosses (18.0 mm OD, radius 9.0 mm) extending 42.0 mm outward from the narrow faces:
     - Inlet boss: on the left face at (X = -240.0, Y = -72.0, Z = 12.0), extending in the -X direction to X = -282.0 mm.
     - Outlet boss: on the right face at (X = +240.0, Y = +72.0, Z = 12.0), extending in the +X direction to X = +282.0 mm.

4. Continuous Round-Profile Serpentine Channel & Hollow Port Bores:
   - Use a single continuous 12.0 mm diameter (radius 6.0 mm) circular cross-section for BOTH the port inner bores and the entire serpentine channel so they are 100% coaxial and flush with zero diameter mismatch or internal obstructions.
   - Construct a single G1-continuous 2D centerline `Part.Wire` on the Z = 12.0 mm midplane with 15 transverse passes (odd count so Pass 1 enters from the lower-left and Pass 15 exits to the upper-right without a terminal hook):
     - Pass X-positions: 15 evenly spaced passes from X_1 = -174.0 mm to X_15 = +174.0 mm (pitch P = 348.0 / 14 = 24.8571 mm; U-bend centerline radius R_mid = P / 2 = 12.4286 mm).
     - Inlet lead & 90° fillet: straight line along Y = -72.0 mm from X = -283.5 mm to X = -187.5 mm, followed by a smooth 90° circular fillet arc (R_fillet = 13.5 mm, center at (-187.5, -58.5, 12.0)) turning tangentially into Pass 1 at (-174.0, -58.5, 12.0), then straight up to Y_top = +96.0 mm.
     - Internal passes & U-bends: alternate 180° semicircular U-bend arcs (top U-bends centered at Y_top = +96.0 mm, bottom U-bends centered at Y_bot = -96.0 mm) and straight vertical passes between Y_top and Y_bot.
     - Outlet 90° fillet & lead: Pass 15 runs up from Y_bot = -96.0 mm to (+174.0, +58.5, 12.0), turns via a smooth 90° circular fillet arc (R_fillet = 13.5 mm, center at (+187.5, +58.5, 12.0)) tangentially into (+187.5, +72.0, 12.0), then straight along Y = +72.0 mm out to X = +283.5 mm.
   - Sweep a 6.0 mm radius circle along this spine wire using `spine.makePipeShell([circ_wire], True, True)` to create a single valid solid cutter, and cut it from the plate + port bosses so the inlet, outlet, and serpentine channel form one continuous, unobstructed hollow passage.

5. Recessed Battery Contact Pocket (Exposed Channels):
   - Cut a centered rectangular pocket of 360.0 mm (X: -180 to +180) × 240.0 mm (Y: -120 to +120) × 9.0 mm deep from the top face (Z = 15.0 to 24.5 mm).
   - Because the Ø12.0 mm channels span Z = 6.0 to 18.0 mm, this 9.0 mm pocket slices open the top 3.0 mm of all 15 passes and U-bends inside the pocket, exposing the empty round-bottom channels to the battery surface while keeping the outer perimeter rim (including mounting holes and port transitions) at full 24.0 mm thickness.

6. Display & Verification:
   - Keep only the solid plate object (opaque metallic grey, no separate blue coolant solid) so the empty channels are shown directly.
   - Clear selection, set the camera to Orthographic Isometric view, fit all geometry (`fitAll()`), verify `Shape.isValid()` is True, verify zero solid collision along the port bores, and report the final solid volume in cm³ (expected: ~2345.738 cm³).
