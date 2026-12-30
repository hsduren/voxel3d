# How to Open an STL File Online and Check If It Fits Your 3D Printer

An STL file can look perfectly fine on screen and still be too large for your printer. Before you slice it, check the actual dimensions and compare them with the machine’s usable build volume. Here is a worked example using the same wrench model in two different build volumes.

## Open the file and read the dimensions

Open the Voxel3D STL Viewer in your browser. Click Open STL File or drag your .stl file into the viewer. Drag the preview to inspect the shape from several angles. The viewer displays the model’s X, Y and Z dimensions; in this example they are 230 × 80 × 35 mm, with 9,140 triangles. The original STL has no unit field, so select mm or in according to how it was exported. Do not assume the screen size indicates the print size.

## Compare the model with the printer

Enter the printer’s usable X, Y and Z build dimensions. With 220 × 220 × 250 mm, the wrench exceeds X by 10 mm (230 − 220). The viewer flags the X axis.

![The 230 × 80 × 35 mm wrench exceeds a 220 mm X limit.](images/bed220-en.jpg)

Change only X to 240 mm, keeping Y at 220 and Z at 250. The same model now fits in its current orientation according to the viewer. The geometry and scale have not changed.

![The same wrench fits geometrically when X is increased to 240 mm.](images/bed240-en.jpg)

## What if your printer is only 220 mm wide?

Rotating the camera in the viewer does not rotate the actual print orientation. In a separate geometry calculation on the same STL, rotating its mesh 45° around Z gave a bounding box of about 186.76 × 186.76 × 35 mm; rotating 90° gave 80 × 230 × 35 mm and moved the overflow to Y. This is a geometric calculation, not a slicing or printing test. Try rotating the part in your slicer, then check the actual printable area, margins, brim and support structures. A part that fits geometrically is not automatically printable.

## The final check

If the dimensions are unexpected, verify the original design units before resizing. Keep the real part size if it has to fit another component. Then open the STL in your slicer, choose the exact printer profile and review the print preview before starting.

[Open an STL file in Voxel3D](https://voxel3d.app/stl-viewer).
