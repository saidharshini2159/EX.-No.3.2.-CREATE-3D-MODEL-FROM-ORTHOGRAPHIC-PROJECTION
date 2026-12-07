# EX No.3.2. CREATE 3D MODEL FROM ORTHOGRAPHIC PROJECTION
## DATE: 02-11-2026
## AIM:
To create a 3D model from given orthographic projection.

## REQUIREMENTS:
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:



STEP-1: Start a New Design

1. Open the Fusion 360 application on your computer.
2. Create a new design file.
3. Ensure the document units are set to Millimeters (mm) in the Browser under Document Settings.

STEP-2: Create the Base Profile Sketch (Front View)

1. Select Create Sketch from the toolbar.
2. <img width="537" height="672" alt="Screenshot 2026-11-16 222808" src="https://github.com/user-attachments/assets/acc86423-9e18-4772-9152-446f3754fd55" />

3. Select the XZ Plane (Front Plane) for sketching.
4. <img width="235" height="250" alt="Screenshot 2026-11-16 181952" src="https://github.com/user-attachments/assets/4c41c6a5-7623-47cb-ba49-32db24beff39" />

5. Select the Line tool and draw vertical and horizontal construction lines through the origin as reference axes.
6. <img width="272" height="475" alt="Screenshot 2026-11-16 015558" src="https://github.com/user-attachments/assets/c73d9b32-4c09-408f-b0ce-a8f477a9596f" />

7. Draw the 30 mm thick base flange extending horizontally to an overall length of 420 mm (centered on the vertical axis, i.e., 210 mm on each side).
8. Select Create > Arc > Center Point Arc and draw the central outer arch with a radius of R110 mm centered at the origin on the bottom baseline.
9. Draw the rectangular inner cutout at the bottom center with a width of 120 mm (60 mm on each side of the centerline) and a height of 60 mm from the bottom edge.
10. Use the Trim tool to remove any overlapping lines at the base of the arch and cutout so the profile forms a closed loop.
11. Click Finish Sketch.

STEP-3: Extrude the Main Body

1. Select Create > Extrude from the Solid toolbar.
2. <img width="665" height="711" alt="Screenshot 2026-11-16 020756" src="https://github.com/user-attachments/assets/8045dd8f-25d6-4201-aeb9-e742490609f7" />

3. Select the closed profile of the arch and base flange.
4. Set the Direction to Symmetric and enter a total extrusion width of 150 mm (or 75 mm per side).
5. Click OK to create the main 3D solid body.

STEP-4: Shape the Rounded End Lugs (Top View)

1. Select Create Sketch and click on the top flat face of the 30 mm base flange.
2. Draw horizontal and vertical construction centerlines through the center of the part.
3. Select Create > Circle > Center Diameter Circle and place two circles on the horizontal centerline at a distance of 150 mm left and right from the center (giving a 300 mm center-to-center distance).
4. Dimension both circles to a diameter of 120 mm (matching the R60 mm outer end radius).
5. Use the Line tool to connect the outer edges of the R60 mm circles tangentially to the main 150 mm wide central block.
6. Click Finish Sketch.
7. <img width="480" height="263" alt="Screenshot 2026-11-16 223618" src="https://github.com/user-attachments/assets/a46b451c-2fd0-49d6-8eae-14061044ef44" />

8. Select Extrude, choose the excess corner regions outside the rounded lug profile, set the operation to Cut, and cut through the 30 mm base flange.

STEP-5: Create the Mounting Holes and Top Center Hole

1. Select Create Sketch on the top face of the base flange again (or use the Hole tool directly).
2. At the same centers used for the R60 mm rounded ends (300 mm apart), draw two circles with a diameter of Ø40 mm.
3. Click Finish Sketch and use Extrude (Cut) through the 30 mm flange to create the two side mounting holes.
4. Next, select Create > Hole (or create a sketch on the top peak of the R110 mm arch).
5. Place a hole at the exact center of the top arch with a diameter of Ø20 mm.
6. Set the extent to To Object (selecting the inner roof of the 60 mm rectangular cutout) so the hole passes cleanly through the top wall without cutting the base.

STEP-6: Inspect and Verify the 3D Model

1. Select Inspect > Measure from the toolbar.
2. Verify the overall length (420 mm), overall width (150 mm), and overall height (110 mm).
3. Check the hole diameters (Ø40 mm and Ø20 mm), center distances (300 mm and 150 mm), and radii (R110 mm and R60 mm).

STEP-7: Generate the 2D Orthographic Drawing

1. Switch from the Design workspace to the Drawing workspace by selecting Drawing > From Design.
2. Choose the required sheet size (e.g., A3) and ISO standard, then click OK.
3. Place the Front View on the lower-left area of the sheet.
4. Select Projected View, click the Front View, and drag upward to place the Top View and to the right to place the Right Side View.
5. Turn on Hidden Edges in the view settings so internal features (such as the Ø20 mm through-hole, Ø40 mm holes, and 60 mm cutout) appear as dashed lines.
6. Select Dimensions from the toolbar and add all linear, radial, and diameter dimensions shown in the reference drawing.

STEP-8: Save and Export the Final Drawing

1. Review all three orthographic views to ensure centerlines, hidden lines, and dimensions are clear and accurate.
2. Save the Fusion 360 design and drawing files.
3. Select Export > Export PDF to save the final engineering drawing.
<img width="330" height="355" alt="スクリーンショット 2026-12-06 160413" src="https://github.com/user-attachments/assets/3ed5241f-89b3-4af1-8a69-c1e73d0b5a99" />


## INPUT:
<img width="801" height="663" alt="Screenshot 2026-11-16 032615" src="https://github.com/user-attachments/assets/e4e651e4-23ae-4408-a510-06f0f5d684b9" />


## OUTPUT:
<img width="1018" height="723" alt="Screenshot 2026-11-16 033445" src="https://github.com/user-attachments/assets/d364cc0e-de49-4e73-b792-43e01c1d7434" />



## RESULT:
Thus, 3D model is created from orthographic projection.



