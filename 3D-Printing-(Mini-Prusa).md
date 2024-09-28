> The following instructions are written for Windows.

## Prusa Software Setup:
* __Step 1:__ Download [Prusa Slicer Software](https://www.prusa3d.com/page/prusaslicer_424/)
   * When installing make sure to also select the drivers when it asks
* __Step 2:__ Open Prusa Slicer
   * PrusaSlicer - Configuration Assistant will pop up

<img width="800" alt="Screenshot 2024-09-28 at 3 51 45 PM" src="https://github.com/user-attachments/assets/82d90ff7-654d-4665-a34a-3f3c3a8084ab">

**Step 3:** Click the next button to advance to the next screen.

<img width="800" alt="Screenshot 2024-09-28 at 3 51 48 PM" src="https://github.com/user-attachments/assets/b166a4fc-b2b4-4f16-a846-00e63163e70b">

**Step 4:** The login is not a required step and can be skipped. 

<img width="800" alt="Screenshot 2024-09-28 at 3 51 51 PM" src="https://github.com/user-attachments/assets/0765cfdf-e373-4978-bfde-104b650c2c39">

**Step 5:** Only leave the FFF printer box checked. The term "FFF printer" refers to a type of 3D printer, such as the Prusa Mini, that uses Fused Filament Fabrication (FFF) technology.

<img width="800" alt="Screenshot 2024-09-28 at 3 52 37 PM" src="https://github.com/user-attachments/assets/1ae993b3-d723-4f76-acaf-fbee83dd40e8">

**Step 6:** Scroll down and select the Prusa Mini printer with input shaper, as this will increase the printer speed. Check the 0.6mm nozzle option, as this is the nozzle that we currently have installed on the printer rather than the standard 0.4mm nozzle. 

> This nozzle option was installed to nearly double print speed as more material can flow.

<img width="800" alt="Screenshot 2024-09-28 at 3 52 41 PM" src="https://github.com/user-attachments/assets/361dbd92-07fc-490a-a2d3-2aba81dc0b68">

**Step 7:** Skip the create a custom printer setup.

<img width="800" alt="Screenshot 2024-09-28 at 4 04 38 PM" src="https://github.com/user-attachments/assets/3154b771-8be2-4340-93f2-206f3f0e2701">

**Step 8:** Next, in the filament profiles be sure to select the **Prusament PC Blend**, **Generic PETG**, **Generic PLA**, and **SainSmart TPU**.

<img width="800" alt="Screenshot 2024-09-28 at 4 05 01 PM" src="https://github.com/user-attachments/assets/66c0d728-512e-463d-8976-6fb3fedcdfa4">

**Step 9:** Leave the automatic updates and profile configuration boxes on their default values.

<img width="800" alt="Screenshot 2024-09-28 at 4 05 05 PM" src="https://github.com/user-attachments/assets/c37ca5a1-3ec6-4799-9c3e-a7ca8ae27488">

**Step 10:** Leave the download from configurator checkbox also checked.

<img width="800" alt="Screenshot 2024-09-28 at 4 05 27 PM" src="https://github.com/user-attachments/assets/a704c7f2-d674-4fb0-b49e-30d1f284da85">

**Step 11:** Leave this option also by default.

<img width="800" alt="Screenshot 2024-09-28 at 4 05 35 PM" src="https://github.com/user-attachments/assets/8596d820-9cba-4ff2-af24-e0a718d97675">

**Step 12:** Leave the view mode by default at Simple Mode.

   * Click Next 3 times
   * Prusa Research FFF Technology Printers will pop up
![Prusa Research FFF](https://github.com/cornellmotionstudio/DIYDrone/blob/master/figs/image02.png)

   * Unselect the first printer & Scroll down to the "MINI Family" 
![Prusa Unselect](https://github.com/cornellmotionstudio/DIYDrone/blob/master/figs/image03.png)

   * Select the 0.4mm nozzle on the Original Prusa MINI & MINI+ (NOT the input shaper)
![Prusa Select Mini](https://github.com/cornellmotionstudio/DIYDrone/blob/master/figs/image04.png)

   * Click "Finish"
## Prusa Slicing Steps:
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
## Prusa 3-D Printing 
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