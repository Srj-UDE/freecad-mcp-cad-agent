Using the existing "EV_CoolingPlate"  FreeCAD model (480 × 300 × 24 mm plate with a centered 360 × 240 × 9 mm top pocket from Z = 15 to 24 mm), create a new FreeCAD document named "EV_Battery_Integration" to visualize a 12-cell prismatic EV battery module integrating with the cooling plate in an exploded assembly view:

1. Cooling Plate Base (`Cooling_Plate`):
   - Copy the solid shape of `EV_CoolingPlate` at Z = 0 to 24.0 mm, colored metallic grey (0.72, 0.76, 0.80).

2. Dielectric Thermal Interface Pad (`Thermal_Interface_Pad`):
   - Create a centered rectangular pad: 358.0 mm (X: -179 to +179) × 238.0 mm (Y: -119 to +119) × 2.0 mm thick, sized to seat flush on the 360 × 240 mm pocket floor (Z_seated = 15.0 to 17.0 mm) to electrically insulate the cells and seal the exposed serpentine channels.
   - Position it in the exploded view at Z = 55.0 mm.
   - Color it translucent cyan/light-blue (0.20, 0.65, 0.85) with Transparency = 25.

3. 12-Cell Prismatic EV Battery Module (positioned at exploded base Z = 90.0 mm; seated base Z = 17.0 mm):
   - Cells (`Prismatic_Battery_Cells`): Array 12 prismatic cells evenly along X within a 356.0 × 236.0 mm footprint (pitch = 356.0 / 12 = 29.667 mm), each cell measuring 28.0 mm (X) × 236.0 mm (Y: -118 to +118) × 90.0 mm (Z). Compound them into one object colored dark slate (0.18, 0.24, 0.34).
   - Terminals (`Positive_Terminals` & `Negative_Terminals`): On the top face of each cell (at cell X-midpoint, Y = ±80.0 mm), place two cylindrical terminals (Ø12.0 mm, radius 6.0 mm, height 8.0 mm), alternating polarity from cell to cell along X. Color positive terminals red (0.85, 0.25, 0.20) and negative terminals dark grey (0.20, 0.20, 0.22).
   - Series Busbars (`Busbars`): Connect adjacent cells in series with 11 rectangular busbars (width 16.0 mm in Y, thickness 3.0 mm in Z, spanning between adjacent cell terminal centers plus 14.0 mm overlap in X, placed 6.0 mm above the cell top face), alternating between Y = +80.0 mm and Y = -80.0 mm. Color them copper (0.85, 0.55, 0.20).

4. Views & Output:
   - Recompute the document, clear selection, set the camera to Orthographic Isometric view, and call `fitAll()`.
   - Render and show both the Exploded Assembly View (layers at Z = 0, 55, and 90 mm) and a Seated View (translating the TIM pad to Z = 15.0 mm and the battery module to Z = 17.0 mm inside the 9 mm deep pocket), then leave the GUI in the Exploded Isometric view.
