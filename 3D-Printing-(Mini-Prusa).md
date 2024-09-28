> The following instructions are written for Windows.

## Prusa Software Setup:
* __Step 1:__ Download [Prusa Slicer Software](https://www.prusa3d.com/page/prusaslicer_424/)
   * When installing make sure to also select the drivers when it asks
* __Step 2:__ Open Prusa Slicer
   * PrusaSlicer - Configuration Assistant will pop up
![Prusa config windo](https://github.com/cornellmotionstudio/DIYDrone/blob/master/figs/image01.png)

<img width="902" alt="Screenshot 2024-09-28 at 3 51 45 PM" src="https://github.com/user-attachments/assets/7c9760c5-0f86-4f4b-a2dc-0f7c4e110c03">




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