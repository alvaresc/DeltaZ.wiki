BOM + shopping links as well as assembly/printing instructions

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
    <li>
      <a href="#wiring">Wiring</a>
    </li>
    
  </ol>
</details>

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
| C | Screw Driver | #0 screw driver | 1 |

# 3D Printing
If you have not 3D printed before, have no fear! I will give you a few resources and tips that will help you get on your way. If you are familiar with 3D printing, I would recommend going onto the Rigid Components sections. 

[3D Now](https://www.youtube.com/watch?v=GJ98Lydc54k&t=0s) gives an awesome intro to what 3D printing is, the ideas behind it, and other useful information. [This](https://www.youtube.com/watch?v=OomRF6pKh2k) is another awesome intro video for 3D printing. Thomas Sanladerer has a [10 part 3D printing basics video series](https://www.youtube.com/playlist?list=PLDJMid0lOOYnkcFhz6rfQ6Uj8x7meNJJx) that is well done, particularly Ep6 about slicing software. 

As a summary of the above software, here is how 3D printing goes from an engineer's perspective:

1. Understand your design. As an engineer or roboticist, it is important to understand why you are making something before you go into making or designing anything. Always put people at the center of your design process. In particular, consider things such as why someone would need your design and how it will benefit them.  
2. Create a CAD model. There are many free CAD programs including [Fusion 360](https://www.autodesk.com/products/fusion-360/overview?panel=buy&AID=10282382&PID=8206971&SID=jkp_Cj0KCQjw9O6HBhCrARIsADx5qCQ_YZXj4OcWCRfyLNK-kZwN2qgacRYwS-rKoSqc8JWPcyaD8gQ01j0aAoWIEALw_wcB&cjevent=4dc181d0ecbc11eb81f902420a82b821&mktvar002=afc_us_deeplink&affname=8206971_10282382) (free if you can verify that you are in school) and [TinkerCAD](https://www.tinkercad.com/), a great beginning CAD software. I give a brief intro to using TinkerCAD in section [6) Manipulation](https://github.com/alvaresc/DeltaZ/wiki/5%29-Manipulation). 
3. Save the CAD model as an .stl file. If you want to learn more about the STL file format, visit [here](https://en.wikipedia.org/wiki/STL_%28file_format%29).


### Rigid Components
The components that will be printed from PLA are:
* Body 
* Base
* Cap
* Legs (x3)
* Divider
* Forearm

If you downloaded a ZIP file of all the repository files, then the STLs for these parts are in DeltaZ/CAD/STL/Main Components/. Otherwise, the STL files for these parts can be downloaded individually from GitHub [here](https://github.com/alvaresc/DeltaZ/tree/main/CAD/STL/Main%20Components).

### Soft Delta

# Assembly



# Wiring