> The following instructions are written for Windows.

## Prusa Software Setup:
* __Step 1:__ Download [Prusa Slicer Software](https://www.prusa3d.com/page/prusaslicer_424/)
   * When installing make sure to also select the drivers when it asks
* __Step 2:__ Open Prusa Slicer
   * PrusaSlicer - Configuration Assistant will pop up
![Prusa config windo](https://media.github.coecis.cornell.edu/user/17502/files/18343ffc-7d1b-4e69-acdc-9f73147f92c0)

   * Click Next 3 times
   * Prusa Research FFF Technology Printers will pop up
![Prusa Research FFF](https://media.github.coecis.cornell.edu/user/17502/files/011729f3-3db1-4022-834e-ff54f42dadac)

   * Unselect the first printer & Scroll down to the "MINI Family" 
![Prusa Unselect](https://media.github.coecis.cornell.edu/user/17502/files/43aefa27-e78d-4850-9bb9-162da99375b6)

   * Select the 0.4mm nozzle on the Original Prusa MINI & MINI+ (NOT the input shaper)
![Prusa Select Mini](https://media.github.coecis.cornell.edu/user/17502/files/4af4b440-6825-4070-8831-76e47cdfa9d8)

   * Click "Finish"
## Prusa Slicing Steps:
* __Step 1:__ Download .STL file you want to print
* __Step 2:__ Select "Plater" (Top options bar) 
![Prusa Plater](https://media.github.coecis.cornell.edu/user/17502/files/27289ba0-4040-426e-aab5-0f2bfae4a4b0)

* __Step 3:__ Click on the box with a + sign (Top of screen)
![Prusa Plus box](https://media.github.coecis.cornell.edu/user/17502/files/3daadbb4-4424-4054-aad3-824a09373511)

* __Step 4:__ Select your .STL file
* __Step 5:__ Rotate your part so that it is in the orientation that will make it print best (usually the orientation that has the most surface area on the plate)
   * You can rotate using the rotation box on the left OR using the "Rotate (relative)" OR Place on face (select the largest face and it will snap to the bottom)
![Prusa Rotate box](https://media.github.coecis.cornell.edu/user/17502/files/ef24bd04-7647-486b-97c7-eb5f911a38b7)
![Prusa Rotate Relative](https://media.github.coecis.cornell.edu/user/17502/files/30fd154e-a311-4a09-9bb6-dc73a81ada81)
![Prusa Face to plate](https://media.github.coecis.cornell.edu/user/17502/files/38d1b0ac-477c-415e-a0fd-1cb9e2476079)

* __Step 6:__ Choose your infill (15% should work) 
![Prusa Infill](https://media.github.coecis.cornell.edu/user/17502/files/aeec10fa-38cd-4290-a722-9c42e32a36af)

* __Step 7:__ Choose supports, if needed (you usually wont need supports for flat parts)
![Prusa Supports](https://media.github.coecis.cornell.edu/user/17502/files/4d41b76c-dc7e-44d6-967b-cf1648d751ef)

* __Step 8:__ Choose Filament Type (correct filament depends on the part you are printing)
![Prusa Filament](https://media.github.coecis.cornell.edu/user/17502/files/ccf09bd2-ad31-468f-834b-3e80e6a64b12)

* __Step 9:__ Choose Printer ("Original Prusa MINI & MINI+")
![Prusa Printer](https://media.github.coecis.cornell.edu/user/17502/files/fbeec97e-0e37-43b0-b474-416429215f8d)

* __Step 10:__ Choose Print Settings (0.15mm QUALITY works well)
![Prusa Print Setting](https://media.github.coecis.cornell.edu/user/17502/files/62b9bce6-1ccf-49e9-be23-21187e592eb5)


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