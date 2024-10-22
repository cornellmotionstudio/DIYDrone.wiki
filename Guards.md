# 3D Printing the guards

This are the guards that will be printing. Since each guard only covers two propellers, two ducts per drone are needed. Files are ready for you and can be downloaded here. Follow steps from here to print

>[!TIP]
> more info [here](https://github.com/cornellmotionstudio/DIYDrone/wiki/How-to-3D-Print-on-the-Prusa-Mini) if you wanna know what's going on!

<img width="702" alt="Screenshot 2024-10-22 at 08 24 19" src="https://github.com/user-attachments/assets/9b6116bd-8815-484b-9fbe-b96046f16978">

## Required Materials:

### Required Filament:
- TPU (thermoplastic polyurethane) 95A, [here's](https://www.amazon.com/Overture-Filament-Flexible-Consumables-Dimensional/dp/B07VBKDM74/ref=sr_1_4?crid=3MU1ONTIAOAJ&dib=eyJ2IjoiMSJ9.FpCSwxR4TyJ78JqBztFgvGWm3wp1rAm5lb2aPUZkoTCAW36GyJTsCt269j6yK0TDd8Ac50OQjaE65RwfVfiGl9t53lOlPgqY-mI4rtHEGAJ_-uAvvqClux2WUVBWJlOt8HYcq-SH61ch2UYPpJ6WYcnKwaInGK-iz__UT5HoXYupNfMH-Gb0ih__F7AakoKFTrpY5SWnPTIfxDd8qxw_DIVYHoC8OiSYmkjHj1E-oiw.fkAyY9pHDOtIwS7aSDJVRJELWKXUD_dBx05-EXy0Nsk&dib_tag=se&keywords=tpu%2B95a&qid=1726365597&sprefix=tpu%2B95%2Caps%2C128&sr=8-4&th=1) the one we used in particular.
- It is ***vital to ensure that the filament is properly dried***, and kept in a dry environment as TPU has a tendency to absorb moisture from it surroundings that will affect the final print quality and lead to bubbling noises coming from the printer as the water vapor is vaporized.

### Other Materials:
- 1x USB Drive that should be attached to the printer's USB port. 

## Steps

### Step 1: Download File to USB Drive for Printing

Plug the USB drive from the printer into your computer.

Download the file for the frame [here](https://github.com/cornellmotionstudio/DIYDrone/blob/master/frame/prusa_mini_gcode/frame_0.6mm_0.6n_0.3mm_PC_MINIIS_2h24m.bgcode), saving it directly to the USB Drive of the printer.

Once the file is loaded onto the USB Drive, the USB drive can be safely ejected.

>[!TIP]
> This file was already sliced and is directly ready for printing.

### Step 2: Ensuring Correct Filament is Loaded

Ensure that the correct filament type **TPU** is loaded into the printer by verifying the material that is currently on and feeding into the printer. If a material other than **TPU** is loaded, reference the [following video](https://www.youtube.com/watch?v=HnPeZxVaX9o) to change filaments. 

### Step 3: Ensuring the Correct Build Plate is Used

Ensure that the correct build platform is used by verifying that the following words are written on the build surface `Spring Steel Sheet`. If not, find the build platform that is the `Spring Steel Sheet` and remove the one that is there currently, and place the `Spring Steel Sheet` (It is attached with magnets).

### Step 4: Starting Printing

If the printer is turned off (the screen is dark), turn the printer on using the on switch at the back of the printer. Once the boot-up screen has finished loading please proceed to the next step.

Place the USB drive into USB port of the printer, then the most recently loaded print job will pop up. Press `Print Now` to start the print.

## Resources:
- The duct CAD files are available on Onshape: [Link](https://cad.onshape.com/documents/7de229710a5769dcea70d33f/w/a361731c2e298d2c6e283035/e/6aab78923736995bb8b96cf8)
- All of the Frame and Duct files of various states of preparedness (.STL, .3mf, .gcode) can be found in [this folder](https://github.com/cornellmotionstudio/DIYDrone/tree/master/frame) in the repository.