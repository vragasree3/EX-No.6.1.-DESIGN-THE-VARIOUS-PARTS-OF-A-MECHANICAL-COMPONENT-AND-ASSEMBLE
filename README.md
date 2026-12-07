# EX-No.6.1. DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE

## DATE:

## AIM: 
To Design the various parts of a mechanical component and assemble it using a bottom-up approach then convert it into the orthographic view

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 4 GB of RAM (integrated graphics recommend 6 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## COMMANDS USED:
### Align: 
The Align tool allows you to align, distribute or organize selected elements, annotations, tags and text along the axis you specify. Furthermore, the Arrange feature will automatically neatly place your tags around the current view.
The Align plug-in for Autodesk® Revit® can help to save time while producing complex drawings with large sets of annotation.
Just select a few elements and the Align tool will sort them for you.

### Derive:
Insert design elements such as Components, Bodies, Sketches, Work geometry, Flat patterns or parameters from another design.
The inserted elements update with changes to the original design

### Move: Moves the selected face, body, sketch, or construction geometry a specified distance or angle.
Select the objects to modify then specify the distance or angle. Use set pivot to reposition the manipulator

## PROCEDURE:
Step 1: Open Fusion, click New and choose Part Design. Save the file with the name of the part (base plate, gear arm, link, jaw or pin). The same method is repeated for every part of the gripper.

Step 2: Click Create Sketch and select the plane on which the outline of the part is to be drawn.

<img width="396" height="256" alt="image" src="https://github.com/user-attachments/assets/af214f5c-79c6-41e8-8055-4560d5a619d0" />

Step 3: Open the Create menu in the sketch. Use Line, Circle, Arc, Slot, Polygon and Circular Pattern to draw the outline of the part: the plate with its holes and slot, the gear arm with its toothed hub, the link with a hole at each end, the jaw and the pin.

<img width="237" height="482" alt="Screenshot 2026-11-13 210155" src="https://github.com/user-attachments/assets/c3bdb569-8515-4b8c-8511-384610964e6c" />

Step 4: Use Trim from the Modify menu to remove the extra line segments so that each outline becomes one closed loop.

<img width="210" height="103" alt="image" src="https://github.com/user-attachments/assets/309f5f00-1e93-4a87-b2fc-3e1198c555bc" />

Step 5: Add constraints (coincident, concentric, tangent, horizontal, vertical) so that the sketch holds its shape.

<img width="295" height="107" alt="image" src="https://github.com/user-attachments/assets/68094a14-cf91-4b9b-b732-ac6b2cafd9c9" />

Step 6: Use Sketch Dimension (shortcut D) to give the sizes until the sketch is fully defined.

Step 7: Click Finish Sketch to leave the sketch.

<img width="202" height="173" alt="image" src="https://github.com/user-attachments/assets/17ee9884-0167-4595-8028-8078eca1f65c" />

Step 8: Go to the Solid tab and use Extrude to give the closed profile its thickness. The Modify panel (Press Pull, Fillet, Shell, Combine, Move) is available for any finishing change. Save the part assembly.

<img width="375" height="171" alt="image" src="https://github.com/user-attachments/assets/aea41f06-fff2-498e-9e40-84dbe6667a70" />


Step 9: Click New and choose Assembly Design. Save the file as ex.6.1. Right-click in the browser and use Add To Assembly (or New Component) to bring in the saved parts one by one: the base plate, the gear arms, the links, the jaws and the pins.

<img width="227" height="507" alt="image" src="https://github.com/user-attachments/assets/b6bfd8ee-e846-4923-a4fc-cd35aa2b3e89" />

Step 10: Select a component, right-click and choose Appearance. With Apply To set to Bodies/Components, pick a colour for it from the library so that every kind of part can be told apart: grey for the plate, blue for the gear arms, yellow for the links, red for the jaws and black for the pins. Click Close.

<img width="277" height="347" alt="image" src="https://github.com/user-attachments/assets/ef5fdcd0-7ce8-4179-b554-5acced52b8bc" />

Step 11: The parts are now in the design, each coloured and lying apart from the others, as shown below.

<img width="425" height="270" alt="image" src="https://github.com/user-attachments/assets/7c885a39-804a-4fc5-be47-a14beea96899" />

Step 12: Place the gear arm on the base plate with the hole of its toothed hub in line with the hole of the plate, so that it turns about that point.

<img width="381" height="253" alt="image" src="https://github.com/user-attachments/assets/15656870-3688-40d7-972e-76aa15e8251a" />

Step 13: Bring the link into position and connect it to the base plate and to the gear arm with joints, so that it swings between the two.

<img width="407" height="252" alt="Screenshot 2026-12-07 201632" src="https://github.com/user-attachments/assets/689653bf-1f69-40ec-b618-74508a0a5388" />

Step 14: Bring the jaw into position and connect it to the end of the gear arm and to the end of the link. The red jaw now follows the motion of the gear arm.

<img width="385" height="215" alt="image" src="https://github.com/user-attachments/assets/7093678b-dc61-430c-ad36-4a784c6e9574" />

Step 15: Insert the pin through the aligned holes of the arm, the link and the jaw so that the joint is held together.

<img width="418" height="238" alt="image" src="https://github.com/user-attachments/assets/94507eb7-ee53-402f-8d03-5ba30ee59b05" />

Step 16: Repeat the same arrangement on the other side of the base plate, mirrored, so that the teeth of the two blue gear arms mesh with each other. The two jaws now open and close together.

Step 17: Click New and choose Drawing, select the design ex.6.1 and click Create New.

<img width="402" height="255" alt="image" src="https://github.com/user-attachments/assets/49a8c1c6-344b-4b1a-93bd-83a43563c878" />

Step 18: In the Create Drawing window choose Manual, standard ISO, units mm, sheet size A3 (420 mm by 297 mm), landscape, 1 sheet, then click OK.

<img width="267" height="288" alt="image" src="https://github.com/user-attachments/assets/419d9586-30d2-4402-aa87-4b1aee3ddaed" />

Step 19: In the Drawing View window select the design, set the orientation, choose the style and the scale, and switch on the center marks and center lines. Click on the sheet to place the base view and press OK. Place the other views (side views and an isometric view) beside it.

<img width="205" height="455" alt="Screenshot 2026-12-07 202017" src="https://github.com/user-attachments/assets/58603211-53a8-45d3-9999-2283f9226ea0" />

Step 20: Add center marks and center lines to the holes and gears of the views.

Step 21: Fill in the title block with the title (ex.6.1 (Assembly)), name and date.

Step 22: Save the drawing, or export it as a PDF.

Components:
The parts that make up the assembly are listed below.
Component	Colour	Function in the gripper
Base plate	Grey	Fixed plate that carries the two gear arms; it has the holes and the slot.
Gear arm (2 nos.)	Blue	Toothed hub with an arm; the two teeth sets mesh so that both sides move together.
Link (2 nos.)	Yellow	Connects the gear arm to the jaw and passes the motion on.
Jaw (2 nos.)	Red	Long gripping arm that opens and closes.
Pin	Black	Cylindrical pin that joins the arm, link and jaw through their holes.


### Note: 
If the components do not fit properly into the slots, it can be moved into the slot using the Move option.

## INPUT: 

#### LINKAGE
<img width="670" height="455" alt="Screenshot 2026-12-07 195923" src="https://github.com/user-attachments/assets/2ba669cf-d593-4412-96eb-d8920e6339cd" />


#### BASE PLATE  
<img width="641" height="397" alt="Screenshot 2026-12-07 195937" src="https://github.com/user-attachments/assets/a7b34efe-9ecf-483f-a9b6-394ed2da9024" />


#### GEAR LINKAGE
<img width="678" height="533" alt="Screenshot 2026-12-07 195948" src="https://github.com/user-attachments/assets/76600661-da44-475e-bec8-b216441c6d98" />

#### FINGER
<img width="627" height="500" alt="Screenshot 2026-12-07 200003" src="https://github.com/user-attachments/assets/b8f5a532-5c87-4982-8b11-6ae52dc530a1" />

#### ASSEMBLED VIEW
<img width="647" height="342" alt="Screenshot 2026-12-03 195804" src="https://github.com/user-attachments/assets/a4e17b79-1fbe-462d-a49d-850bd2c89eee" />

OUTPUT:
<img width="1010" height="716" alt="Screenshot 2026-12-03 200940" src="https://github.com/user-attachments/assets/f6a613e0-a6c2-4031-b161-6391340f14de" />

## RESULT:
Thus, a design of various parts of a mechanical component and assemble it using a bottom-up approach in orthographic view has been done
