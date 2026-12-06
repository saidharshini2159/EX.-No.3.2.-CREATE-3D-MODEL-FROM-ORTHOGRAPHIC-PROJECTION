# EX No.3.2. CREATE 3D MODEL FROM ORTHOGRAPHIC PROJECTION
## DATE:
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

STEP-2: Create the Base Profile Sketch (Front View)

1. Select Create Sketch from the toolbar.
2. <img width="676" height="707" alt="Screenshot 2026-11-16 015952" src="https://github.com/user-attachments/assets/cdde6fa2-e63b-426d-aeaa-cd2a03082dec" />

3. Select the XZ Plane (Front Plane) for sketching.
4. <img width="235" height="250" alt="Screenshot 2026-11-16 181952" src="https://github.com/user-attachments/assets/7a35b071-1018-45ff-86ff-011b89dad2f6" />

5. Select the Line tool and draw vertical and horizontal construction lines through the origin as reference axes.
6. Draw the 30 mm thick base flange extending horizontally to an overall length of 420 mm .
7. Select Create > Arc > Center Point Arc and draw the central outer arch with a radius of R110 mm centered at the origin on the bottom baseline.
8. Draw the rectangular inner cutout at the bottom center with a width of 120 mm and a height of 60 mm from the bottom edge.
9. Use the Trim tool to remove any overlapping lines at the base of the arch and cutout so the profile forms a closed loop.
10. <img width="227" height="326" alt="Screenshot 2026-11-16 020603" src="https://github.com/user-attachments/assets/05bc13dd-ba5f-4f22-a0cb-fa604c332841" />

11. Click Finish Sketch.

STEP-3: Extrude the Main Body

1. Select Create > Extrude from the Solid toolbar.
2. <img width="665" height="711" alt="Screenshot 2026-11-16 020756" src="https://github.com/user-attachments/assets/e4cd8bd9-d61a-4bd8-aea1-4cb62e98a630" />

3. Select the closed profile of the arch and base flange.
4. Set the Direction to Symmetric and enter a total extrusion width of 150 mm (or 75 mm per side).
5. Click OK to create the main 3D solid body.

STEP-4: Shape the Rounded End Lugs (Top View)

1. Select Create Sketch and click on the top flat face of the 30 mm base flange.
2. Draw horizontal and vertical construction centerlines through the center of the part.
3. Select Create > Circle > Center Diameter Circle and place two circles on the horizontal centerline at a distance of 150 mm left and right from the center (giving a 300 mm center-to-center distance).
4. Dimension both circles to a diameter of 120 mm (matching the R60 mm outer end radius).
5. <img width="480" height="263" alt="Screenshot 2026-11-16 223618" src="https://github.com/user-attachments/assets/d6198f95-d1d8-4fac-9627-d42c1d343c30" />

6. Use the Line tool to connect the outer edges of the R60 mm circles tangentially to the main 150 mm wide central block.
7. Click Finish Sketch.
8. Select Extrude, choose the excess corner regions outside the rounded lug profile, set the operation to Cut, and cut through the 30 mm base flange.

STEP-5: Create the Mounting Holes and Top Center Hole

1. Select Create Sketch on the top face of the base flange again (or use the Hole tool directly).
2. At the same centers used for the R60 mm rounded ends (300 mm apart), draw two circles with a diameter of Ø40 mm.
3. Click Finish Sketch and use Extrude (Cut) through the 30 mm flange to create the two side mounting holes.
4. <img width="480" height="263" alt="Screenshot 2026-11-16 223618" src="https://github.com/user-attachments/assets/f039f01e-cc39-4648-8f94-2fdad0abe816" />

5. Next, select Create > Hole (or create a sketch on the top peak of the R110 mm arch).
6. Place a hole at the exact center of the top arch with a diameter of Ø20 mm.
7. Set the extent to To Object (selecting the inner roof of the 60 mm rectangular cutout) so the hole passes cleanly through the top wall without cutting the base.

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


## INPUT:

![Uploading Screenshot 2026-11-16 032615.png…]()

## OUTPUT:

![Uploading Screenshot 2026-11-16 033402.png…]()

## RESULT:
Thus, 3D model is created from orthographic projection.



