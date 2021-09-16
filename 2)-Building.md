_3D-printing and assembly instructions_

<!-- TABLE OF CONTENTS -->
<details open="open">
  <summary>Contents</summary>
  <ol>
    <li>
      <a href="#naming">Naming</a>
    </li>
    <li>
      <a href="#3d-printing">3D Printing</a>
       <ul>
        <li><a href="#rigid-components">Rigid Components</a></li>
        <li><a href="#soft-delta">Soft Delta</a></li>
        <li><a href="#optional-parts">Optional Parts</a></li>
      </ul>
    </li>
    <li>
      <a href="#assembly">Assembly</a>
    </li>   
  </ol>
</details>

[<img src = "https://github.com/alvaresc/DeltaZ/blob/main/Images/building_play.jpg" width = "800">](https://www.youtube.com/watch?v=Mg2i0toDOXg&t=1s)

(Note: you can enable subtitles on this video by clicking on the "CC" icon at the bottom of the screen).

# Naming 
Before we get into the nitty-gritty with 3D printing and assembly, we need to establish a common naming scheme in order to reference parts. Here is a labeled image with all of the parts to build the robot, included the 3D printed parts. Note that Self Tapping Screws (12) and the Servo Screws (13) are included with the Servos (15). 

<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/numbered_parts.PNG" width="1000">

All tools are labeled in the image below.

<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/labeled_tools.PNG" width="500">

All of the parts and tools correspond to the names in the tables below.

| Part Number | Part Name | Description | Quantity |
|   :----:   |   :----:   |    :----:   |   :----:   |
| 1 | Body| Container for servos and electronics | 1 |
| 2 | Base | Prevent robot from tipping | 1 |
| 3 | Cap| Cover electronics | 1 |
| 4 | Leg | Support the Body | 3 |
| 5 | Divider | Separate electronics from servos | 1 |
| 6 | Expansion Board | Wiring access | 1 |
| 7 | Nano| Brains of robot | 1 |
| 8 | 8mm Screw| M3x8mm socket screw | 4 |
| 9 | 10mm Screw | M3x10mm socket screw | 3 |
| 10 | Washer | M3 size | 3 |
| 11 | Nuts| M3 nut | 7 |
| 12 | Self Tapping Screw | Small self tapping screw included with servos | 6 |
| 13 | Servo Screw | Small bolt included with servos | 3 |
| 14 | Forearm | Connect servo to Soft Delta | 3 |
| 15 | Servo | Motor for motion | 3 |
| 16 | Soft Delta | Flexible hinges to allow delta kinematics | 1 |

| Tool Number | Tool Name | Description | Quantity |
|   :----:   |   :----:   |    :----:   |   :----:   |
| A | Cross Wrench| Tighten Nuts | 1 |
| B | Allen Key | 2.5mm hex | 1 |
| C | Screwdriver | #0 screwdriver | 1 |

# 3D Printing
If you have not 3D printed before, have no fear! I will give you a few resources and tips that will help you get on your way. If you are familiar with 3D printing, I would recommend going onto the Rigid Components sections. If you do not have access to a 3D printer, then I would recommend using the 3D printing service, [Craftcloud](https://craftcloud3d.com/material/offer). On Cloudcraft, you will need to upload the SLT files for the parts you would like to have printed and select the correct material (PLA for all parts except the Soft Delta which is made from TPU).

[3D Now](https://www.youtube.com/watch?v=GJ98Lydc54k&t=0s) gives an awesome intro to what 3D printing is, the ideas behind it, and other useful information. [This](https://www.youtube.com/watch?v=OomRF6pKh2k) is another awesome intro video for 3D printing. Thomas Sanladerer has a [10 part 3D printing basics video series](https://www.youtube.com/playlist?list=PLDJMid0lOOYnkcFhz6rfQ6Uj8x7meNJJx) that is well done, particularly Ep6 about slicing software. 

As a summary of the above software, here is how 3D printing goes from an engineer's perspective:

1. **Understand your design.** As an engineer or roboticist, it is important to understand why you are making something before you go into making or designing anything. Always put people at the center of your design process. In particular, consider things such as why someone would need your design and how it will benefit them.  
2. **Create a CAD model.** There are many free CAD programs including [Fusion 360](https://www.autodesk.com/products/fusion-360/overview?panel=buy&AID=10282382&PID=8206971&SID=jkp_Cj0KCQjw9O6HBhCrARIsADx5qCQ_YZXj4OcWCRfyLNK-kZwN2qgacRYwS-rKoSqc8JWPcyaD8gQ01j0aAoWIEALw_wcB&cjevent=4dc181d0ecbc11eb81f902420a82b821&mktvar002=afc_us_deeplink&affname=8206971_10282382) (free if you can verify that you are in school) and [TinkerCAD](https://www.tinkercad.com/), a great beginning CAD software. I give a brief intro to using TinkerCAD in section [6) Manipulation](https://github.com/alvaresc/DeltaZ/wiki/5%29-Manipulation). 
3. **Save the CAD model as an .stl file.** If you want to learn more about the STL file format, visit [here](https://en.wikipedia.org/wiki/STL_%28file_format%29).
4. **Slice the CAD model.** Choose the slicing software of your choice such as [Cura](https://ultimaker.com/software/ultimaker-cura] (my favorite) or [PrusaSlicer](https://www.prusa3d.com/prusaslicer/). The slicing software will generate a path for the 3D printer to travel through and allow you to export the path. [Here](https://www.youtube.com/watch?v=btLCKun-xFQ&list=PLDJMid0lOOYnkcFhz6rfQ6Uj8x7meNJJx&index=6&t=88s) is a reference to learn PrusaSlicer and [here](https://www.youtube.com/watch?v=5w_rukAQ9n8) is a reference to learn Cura. Behind developing a good design, this is the most critical part of 3D printing. Selecting the right settings in your slicing software will make or break your print. 
5. **Export your sliced model and run on printer.** Don't be afraid if your prints don't work on the first try. Make sure to export the file in the format that is suitable for your printer.

### Rigid Components
The components that will be printed from PLA are:
* Body 
* Base
* Cap
* Legs (x3)
* Divider
* Forearm (x3)

If you downloaded a ZIP file of all the repository's files, then the STLs for these parts are in the folder, DeltaZ/CAD/STL/Main Components/. Otherwise, the STL files for these parts can be downloaded individually from GitHub [here](https://github.com/alvaresc/DeltaZ/tree/main/CAD/STL/Main%20Components). If you wish you modify the parts, the Fusion 360 project file is [here](https://github.com/alvaresc/DeltaZ/blob/main/CAD/Fusion/deltaz_assembly.f3z). 

I do not have any special recommendations for your PLA print settings, and I do not foresee you having too much trouble with printing these parts. All 6 parts listed above are able to print without support material. Your biggest challenge will likely be the top of the three arches on the Body. To get this to print well, I would recommend using a layer height of 0.1 mm (if you have the time). If not, a layer height of 0.2 mm with 20% infill will give great results. I like to use adhesion (or brim) to adhere the legs to the baseplate since they are so tall. Other than that, I recommend just use default slicer settings for PLA. 

If you have trouble with the holes for the self tapping screw on the Body being too small, then I would recommend printing [this version of the body](https://github.com/alvaresc/DeltaZ/blob/main/CAD/STL/Main%20Components/body_small_self_tapping_screw_holes.stl). This version has smaller holes for the self tapping screws compared to body.stl.

Here is an image showing how I arranged the parts on the build plate of my 3D printer. This shoul give you a sense of how to orient parts when printing.

<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/parts_on_build_plate.PNG" width="1200">

### Soft Delta
The Soft Delta is printed from TPU 95A which is a flexible material. 3D printing this part requires a bit more attention to detail, but with some persistence (and some luck), you will be able to successfully print TPU (even if you have a Bowden drive printer).

If you have an Ultimaker, you are in luck, because Cura's default settings for TPU work pretty well. In particular, I would recommend using adhesion (or brim), 20% infill with cross 3D pattern, and 0.2 mm layer height. Also, the 2.85mm filament for the Ultimaker is stiffer than the 1.75 mm filament of other printers, so the filament travels through the feed tube more easily. 

If you have any other 3D printer (either [Bowden or direct drive](https://airwolf3d.com/comparing-bowden-vs-direct-drive-3d-printer/)), then you will need to adjust a few of your printer's settings. The name of the game with printing with TPU is slow and steady. Here is a summary of the critical settings that I used to find success with a [Prusa Mini+](https://www.prusa3d.com/original-prusa-mini/) Bownden drive printer:
* Extrusion Temp: 220 °C
* Bed temp: 65 °C 
* 0.2 mm layer height
* All speeds at 25 mm/s
* Extrusion multiplier: 1.15
* Brim/adhesion
* At least 20% infill (cross 3D pattern if possible)

Again I highly recommend using SainSmart TPU if you are using 1.75 mm filament. [Here is a resource](https://www.sainsmart.com/products/all-colors-tpu-flexible-filament-1-75mm-0-8kg-1-76lb) with some more printing tips for SainSmart TPU. 

Another part that you must check for in your slicing software before printing the Soft Delta is that noodles are running through the thin hinges of the part, as shown below. This ensures the delta is printed as one piece. 

<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/noodles.PNG" width="800">

You should be able to get your slicing software to send noodles through these thin sections using the soft_delta.stl file. If not, your slicer should certainly be able to work with soft_delta_thick.stl. If you cannot get this to work, please feel free to post something in the discussion page (or outsource your TPU print to [Craftcloud](https://craftcloud3d.com/material/offer)). 
 
# Assembly
1. **Plug Nano into Expansion Board**
<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/nano_on_expansion.jpg" width="500">

2. **Set the servos to 90 degrees.** Do this by connecting three servos to the Expansion Board on rows 9, 10, and 11. Open up a new sketch, and paste the code below into the sketch (without modification). Plug the Nano into your computer. Then, save the sketch in a convenient location. Make sure to set the correct port and processor, likely the ATmega328P (Old Bootloader), and run it by uploading it to the Arduino. If you have not yet installed the CH340 drivers or setup Arduino, please reference the Arduino section of [3) Setup](https://github.com/alvaresc/DeltaZ/wiki/3%29-Setup). If you are curious what the code below does, I have added comments to the file [here](https://github.com/alvaresc/DeltaZ/blob/main/Arduino/setup_servos/setup_servos.ino). If successful, you should hear the servos move to 90 degrees. 
<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/servos_to_90_v3.PNG" width="700">

```
#include <Servo.h> 
Servo servo1;  
Servo servo2;
Servo servo3;

void setup() {
 servo1.attach(9);
 servo2.attach(10);
 servo3.attach(11);
 servo1.write(90);
 servo2.write(90);
 servo3.write(90);
}

void loop() {
  // do nothing
}
```

3. **Press the Forearms onto the Servos.** This should be a tight fit and may take some wiggling. It is key that all Forearms are orientated exactly the same as shown in the image below. The servo should be approximately 90 degreed to the forearm. 
<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/press_on_servo_v2.PNG" width="500">

4. **Secure the Forearms onto the Servos with the Servo Screws.** Use the Screwdriver to do this. Ensure that the servos are still plugged into the Expansion board during this step. 
<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/servo_screw.jpg" width="500">
<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/servos_with_forearm.jpg" width="500">

5. **Unplug the servos from the Expansion Board and unplug the Nano from the USB.**

6. **Place the Servos in the Body.** Ensure the cables on the Servos are pointing down, but are routed into the Body, as shown below.
<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/servos_in_body.jpg" width="500">

7. **Secure the Servos with the Self Tapping Screws.** Use the Screwdriver to do this.
<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/screw_servos_to_body.jpg" width="500">

8. **Bolt Expansion Board onto Divider.** Ensure that the Divider is oriented such that the shrouds on the Divider are facing the Expansion Board. Use four of the 8mm Screws and four Nuts to secure the Expansion Board. Use a Cross wrench (or pliers) to hold the nut and use the Allen Key to tighten. 
<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/expansion_on_divider.jpg" width="500">
<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/expansion_on_divider_back.jpg" width="300">
<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/side_of_board.jpg" width="500">

Here is how I tightened the bolts using the Allen Key and Cross Wrench 

<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/using_cross_wrench.jpg" width="500">

9. **Place the divider in the Body.** Route the cables as shown.

<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/add_divider_to_body.jpg" width="500">

10. **Screw the Divider to the Body.** Use three of the Self Tapping Screws and the Screwdriver. Ensure that the USB port on the Nano is facing towards the side of the Body with two holes. 
<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/screw_divider_to_body.jpg" width="500">

11. **Connect the Servos.** The key to this step is to first orient the body so that the dimple is facing you. Then, wire the servos according to the picture below.
<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/wiring.PNG" width="700">

12. **Screw on the Cap.** 
<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/add_cap.jpg" width="500">

13. **Add Nuts to the Forearms.** Flip the robot over and drop the nuts in the slot in the forearm as shown by the red arrows below. 
<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/add_nuts_v2.PNG" width="600">

14. **Add Washers to each of the three 10mm Screws.** 
<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/washers_on.jpg" width="500">

15. **Attach the Soft Delta to the Forearms.** Use three 10mm Bolts and Washers to do this. Use the Allen Key to tighten the bolts. Ensure that the flat sections of the Soft Delta legs are flush with the Forearms.
<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/tighten_delta.jpg" width="500">
<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/attached_delta.jpg" width="400">
<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/flush.PNG" width="500">


16. **Put Legs through Base.** Orient the Legs so the wide lip on the Legs catches on the lip on the Base.
<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/run_legs.jpg" width="500">
<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/lips_catching.jpg" width="500">


17. **Screw the legs to the Body.** I recommend tightening the legs gradually. Tighten the first leg a bit, then the second leg, then the third leg, then repeat until all legs are secure. 
<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/legs_attached.jpg" width="500">



