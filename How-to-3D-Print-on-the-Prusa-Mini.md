<p align="center">
  <img width="400" alt="Prusa Mini Image" src="https://github.com/user-attachments/assets/fdbcbe2d-5736-4abc-8c60-ce4804e8b881">
</p>

## Navigating this page

* If you are setting up your 3D printer to use in different projects: [Prusa Software Setup](#prusa-software-setup)

* If you have a CAD file and want to print it: [Prusa Slicing](#prusa-slicer-steps)

* If you already have the slicer files (.gcode) ready: [Let's Start Printing](#lets-start-printing)


## Prusa Software Setup:

> [!NOTE]  
> The following instructions are written for MacOS, but have also been verified to work with Windows and Linux.

__Step 1:__ Download [Prusa Slicer](https://www.prusa3d.com/page/prusaslicer_424/)
> [!IMPORTANT]  
> When installing on a Windows machine, make sure to also install the drivers from the installer pop-up menu.

__Step 2:__ Open Prusa Slicer: the `Prusa Slicer - Configuration Assistant` will pop up as shown below

<img width="800" alt="Screenshot 2024-09-28 at 3 51 45 PM" src="https://github.com/user-attachments/assets/82d90ff7-654d-4665-a34a-3f3c3a8084ab">

**Step 3:** Click the `next` button to advance to the next screen.

<img width="800" alt="Screenshot 2024-09-28 at 3 51 48 PM" src="https://github.com/user-attachments/assets/b166a4fc-b2b4-4f16-a846-00e63163e70b">

**Step 4:** The login is not a required step and can be skipped. Advance to the next screen.

<img width="800" alt="Screenshot 2024-09-28 at 3 51 51 PM" src="https://github.com/user-attachments/assets/0765cfdf-e373-4978-bfde-104b650c2c39">

**Step 5:** After only leaving the `Prusa FFF` printer box checked, advance to the next screen. 

> [!Tip]
> The term **FFF printer** refers to a type of 3D printer, such as the Prusa Mini, that uses Fused Filament Fabrication (FFF) technology.

<img width="800" alt="Screenshot 2024-09-28 at 3 52 37 PM" src="https://github.com/user-attachments/assets/1ae993b3-d723-4f76-acaf-fbee83dd40e8">

**Step 6:** Unselect the printer that is initially selected in the beginning & scroll down to the `MINI Family`. Select the `Original Prusa MINI & MINI+ Input Shaper` and check the `0.6mm nozzle` option, as this is the nozzle that we currently have installed on the printer. 

> [!Tip]
> The **0.6mm nozzle** option was installed as opposed to the conventional 0.4mm nozzle to more than double print speed as more material can flow thus less layers, or printer motions are required per part.

> [!Tip]
> **Input shaping** optimizes printer movements by adjusting the timing of motor commands to reduce vibrations, which greatly increases print speed by allowing faster accelerations and decelerations without sacrificing print quality.

<img width="800" alt="Screenshot 2024-09-28 at 3 52 41 PM" src="https://github.com/user-attachments/assets/361dbd92-07fc-490a-a2d3-2aba81dc0b68">

**Step 7:** Skip the create a custom printer setup by advancing to the next screen.

<img width="800" alt="Screenshot 2024-09-28 at 4 04 38 PM" src="https://github.com/user-attachments/assets/566287ef-2cda-40b9-8503-8a901b3f58ea">

**Step 8:** In the filament profiles be sure to select the `Prusament PC Blend`, `Generic PETG`, `Generic PLA`, and `SainSmart TPU` as these are the materials (filaments) we will be using to print the drone components with.

> [!Tip]
> **Filaments** are the plastic material that the printer uses that looks like a roll of string and has a diameter of 1.75mm. This material is melted by the nozzle and laid down layer by lower, this is how the printer makes 3D objects. 
> - **Polycarbonate (PC)** is a strong, impact-resistant thermoplastic with high temperature tolerance and excellent layer adhesion, making it suitable for durable, functional parts that can withstand demanding conditions such a the frame of a drone.
> - **Thermoplastic Polyurethane (TPU)** is a flexible and elastic material that provides excellent abrasion resistance and impact strength, making it ideal for creating rubber-like parts such as ducts for the drone.
> - **Polylactic Acid (PLA)** is a biodegradable and easy-to-print thermoplastic known for its low warping, excellent detail, and a wide range of vibrant colors, making it ideal for beginners and aesthetic prints.
> - **Polyethylene Terephthalate Glycol (PETG)** combines the ease of printing of PLA with a good degree of strength and durability, offering good chemical resistance, flexibility, and a glossy finish.


<img width="800" alt="Screenshot 2024-09-28 at 4 05 01 PM" src="https://github.com/user-attachments/assets/f6eb7ec8-6b93-452f-b09d-e049be557894">

**Step 9:** Leave the automatic updates and profile configuration boxes at their default values.

<img width="800" alt="Screenshot 2024-09-28 at 4 05 05 PM" src="https://github.com/user-attachments/assets/848be16d-0a32-45c0-8d94-9c8a5c026025">

**Step 10:** Leave the download from configurator checkbox also checked at its default value.

<img width="800" alt="Screenshot 2024-09-28 at 4 05 27 PM" src="https://github.com/user-attachments/assets/91ff5477-7a5e-497f-8771-7b66055288a3">

**Step 11:** Leave this option turned off as by default.

<img width="800" alt="Screenshot 2024-09-28 at 4 05 35 PM" src="https://github.com/user-attachments/assets/3820f938-9f70-4aff-90b5-7d4be2810fb3">

**Step 12:** Leave the view mode by default at `Simple Mode` and hit finish to end the Prusa Slicer setup.

Now that the Prusa Slicer is open, we can advance onto the next step:

## Prusa Slicer Steps:

### From a `.STL` File:

> [!CAUTION]
> Under Construction

> [!TIP]
> The `.STL` file format is a widely used 3D model format that represents the surface geometry of a three-dimensional object using a collection of triangular facets, but it does not include color, texture, or other model attributes.

* __Step 1:__ Download .STL file you want to print
* __Step 2:__ Select "Plater" (Top options bar) 
![Prusa Plater](https://github.com/cornellmotionstudio/DIYDrone/blob/master/figs/image05.png)

* __Step 3:__ Click on the box with a + sign (Top of screen)
![Prusa Plus box](https://github.com/cornellmotionstudio/DIYDrone/blob/master/figs/image06.png)

* __Step 4:__ Select your .STL file
* __Step 5:__ Rotate your part so that it is in the orientation that will make it print best (usually the orientation that has the most surface area on the plate)
   * You can rotate using the rotation box on the left OR using the "Rotate (relative)" OR Place on face (select the largest face and it will snap to the bottom)
![Prusa Rotate box](https://github.com/cornellmotionstudio/DIYDrone/blob/master/figs/image07.png)
![Prusa Rotate Relative](https://github.com/cornellmotionstudio/DIYDrone/blob/master/figs/image08.png)
![Prusa Face to plate](https://github.com/cornellmotionstudio/DIYDrone/blob/master/figs/image09.png)

* __Step 6:__ Choose your infill (15% should work) 
![Prusa Infill](https://github.com/cornellmotionstudio/DIYDrone/blob/master/figs/image10.png)

* __Step 7:__ Choose supports, if needed (you usually wont need supports for flat parts)
![Prusa Supports](https://github.com/cornellmotionstudio/DIYDrone/blob/master/figs/image11.png)

* __Step 8:__ Choose Filament Type (correct filament depends on the part you are printing)
![Prusa Filament](https://github.com/cornellmotionstudio/DIYDrone/blob/master/figs/image12.png)

* __Step 9:__ Choose Printer ("Original Prusa MINI & MINI+")
![Prusa Printer](https://github.com/cornellmotionstudio/DIYDrone/blob/master/figs/image13.png)

* __Step 10:__ Choose Print Settings (0.15mm QUALITY works well)
![Prusa Print Setting](https://github.com/cornellmotionstudio/DIYDrone/blob/master/figs/image14.png)

* __Step 11:__ Select "Slice Now" (Bottom right screen)
   * If any errors pop up, attempt to fix them & look up on google if you don't know how

* __Step 12:__ Select "Export G-Code" (Bottom right screen)
   * Export the G-Code to the Prusa Flash Drive 


### From a `.3mf` file already designed for DIYDrone:

> [!Note]
> The `.3mf` files for DIYDrone can be found [here](https://github.com/cornellmotionstudio/DIYDrone/tree/master/frame/prusa_slicer_project).

> [!Tip]
> `.3mf` is a 3D printing file format that encapsulates all the necessary data to be able to print a 3D model (or collection of models), including geometry, colors, materials, and print settings, in a single, compressed package.

<img width="800" alt="Screenshot 2024-09-28 at 7 40 48 PM" src="https://github.com/user-attachments/assets/1cd1c29f-c1df-4f6b-9c3a-3968fb5fd450">

**Step 1:** Verify Prusa Slicer is open, your window should look similar to screenshot above. If it is not already open, open it. 
 
<img width="400" alt="Screenshot 2024-09-28 at 7 44 09 PM" src="https://github.com/user-attachments/assets/c17e60b0-0bfe-4f1f-8f94-97d96f43402e">

**Step 2:** With Prusa Slicer open, import the `.3mf` file by dragging the file from a file explorer window into the Prusa Slicer window. When printing the drone parts, select `Open as project`.

> [!CAUTION]
> Be sure that you are selecting the file for the correct nozzle diameter. In our case, the Prusa Mini in the Drone Squad has a 0.6mm nozzle installed on it, so import the `frame_0.6mm` or `guard_0.6mm` files. Failure to do so will result in failed prints and even damage to the printer itself.

> [!Tip]
> **Open as project** ensures that all the filament (material) and printer settings are already imported and applied in Prusa Slicer for the imported parts. 

<img width="800" alt="Screenshot 2024-09-28 at 8 11 22 PM" src="https://github.com/user-attachments/assets/125df8b2-c612-4ea5-9dc3-8f08894ba4ea">

<img width="800" alt="Screenshot 2024-09-28 at 7 55 20 PM" src="https://github.com/user-attachments/assets/f8bc2c58-0964-48d6-af90-383c29d13839">

**Step 3:** Depending on the imported file (ducts or frame), the Prusa Slicer window should look like either of the screenshots above. These files are already optimized for printing, so no other steps are required apart from pressing the `Slice Now` button.

> [!Tip]
> **Slicing** is the process of converting a 3D model into horizontal layers and generating a G-code file that provides detailed instructions for the printer, including movement paths, extrusion amounts, temperatures, and speeds, enabling the printer to build the object layer by layer. 

<img width="800" alt="Screenshot 2024-09-28 at 8 11 30 PM" src="https://github.com/user-attachments/assets/adef387b-537e-4b54-b5a4-4e4c82b28a96">

<img width="800" alt="Screenshot 2024-09-28 at 8 09 21 PM" src="https://github.com/user-attachments/assets/70974343-f473-43f6-8ff3-e0af20b36997">

**Step 4:** After the files are sliced, the print time and material usage is shown as in the screenshots above. Press on the `Export G-code` button to save the sliced file to the USB drive that will be used with the printer.

## Let's start printing!

> [!CAUTION]
> Under Construction

* __Step 1:__ Insert flash drive (Back righthand side of the printer)
* __Step 2:__ Select "Print" (push on the black button)
* __Step 3:__ Select "Tune" (__EXAMPLE FOR PETG__)
   * Scroll down (rotate the black button) to "Print Speed" 
      * Press the black button and scroll to 85 then click the black button again
   * Scroll down to "Nozzle" 
      * Press the black button and scroll to 245 then click the black button again
   * Scroll down to "Heatbed" 
      * Press the black button and scroll to 90 then click the black button again
   * Scroll to "Return" and click the black button
* __Step 4:__ Watch the print for a little bit and make sure the filament is printing nicely and not getting too stringy or lifting any of the part as it prints.
* __Step 5:__ (OPTIONAL) After the first full round of the part is put down you can go back to tune and change the print speed to 100 and turn the nozzle temp down to 135.
* __Step 6:__ Remove the print and wipe off the plate with rubbing alcohol and a paper towel