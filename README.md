EX-No.6.1

DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE

AIM:

To Design the various parts of a mechanical component and assemble it using a bottom-up approach then convert it into the orthographic view.

REQUIREMENTS:

1. Autodesk Fusion 360


2. Windows 10


3. 4 GB of RAM (integrated graphics recommend 6 GB or more)


4. 2.5 Mbps or faster download; 500 Kbps or faster upload.



PROCEDURE:

1. Open Autodesk Fusion, start a new design file, and set the document units to millimetres (mm).
<img width="752" height="328" alt="Screenshot 2026-12-07 191144" src="https://github.com/user-attachments/assets/5ceb8db2-6ce3-4f39-8332-61473856d62c" />


2. Create a sketch on the XY plane for the base mounting plate, dimensioning the outer profile and pivot pin holes.
<img width="693" height="742" alt="Screenshot 2026-12-07 191156" src="https://github.com/user-attachments/assets/cfe49ff7-27f2-443b-b5e6-f48cf2220b8d" />


3. Extrude the base plate profile to the required thickness and save it as a separate component.
<img width="752" height="823" alt="Screenshot 2026-12-07 191212" src="https://github.com/user-attachments/assets/6d87784c-5287-47c1-acd2-9641c4282158" />


4. Use the built-in Spur Gear generator (under Utilities > Add-Ins) to create two identical spur gears with matching module and tooth counts.


5. Sketch and extrude the inner white parallel connecting links with accurate center-to-center hole distances.


6. Sketch and extrude the outer gripper arms and angled jaws to match the linkage geometry.


7. Apply small Fillets and Chamfers to all sharp outer edges and pin holes for smooth mechanical clearance.


8. Insert all individual components (base plate, two gears, two inner links, and two gripper jaws) into a main assembly file.


9. Apply a Rigid joint or Ground the base plate so it stays fixed in the workspace.


10. Use Revolute joints to attach the two spur gears to their respective pivot pins on the base plate.
<img width="783" height="672" alt="Screenshot 2026-12-07 191227" src="https://github.com/user-attachments/assets/731a6fd5-9dfd-4390-9b5c-ffcda4c3ea45" />


11. Adjust the rotation angle of one gear slightly so its teeth mesh cleanly into the valleys of the second gear without interference.


12. Create a Motion Link between the two gear revolute joints with a -1 ratio so they rotate in opposite directions at equal speeds.


13. Connect the inner white links and outer gripper jaws to the base and gears using Revolute joints to complete the four-bar parallel linkage.


14. Enable Contact Sets or test the range of motion by dragging one gear to verify that the jaws open and close smoothly without colliding.


15. Save the completed assembly and generate a 2D engineering drawing with exploded and assembled views if required for documentation.
<img width="807" height="387" alt="Screenshot 2026-12-07 191243" src="https://github.com/user-attachments/assets/d03ce305-f9b0-4f91-ba2c-6940e7e21b65" />



OUTPUT:

<img width="780" height="467" alt="Screenshot 2026-12-07 184445" src="https://github.com/user-attachments/assets/82b388b7-f131-4aab-83b8-8380d1c42b6d" />

<img width="812" height="585" alt="Screenshot 2026-12-07 184320" src="https://github.com/user-attachments/assets/ca7506b1-15e3-4dd1-b1a5-ad00d1249c6e" />


RESULT:

Thus, a design of various parts of a mechanical component and assemble it using a bottom-up approach in orthographic view has been done.

