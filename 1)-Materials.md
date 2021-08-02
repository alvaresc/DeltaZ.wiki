_What you will need to make this project happen_
<!-- TABLE OF CONTENTS -->
<details open="open">
  <summary>Contents</summary>
  <ol>
    <li>
      <a href="#BOM">BOM</a>
      <ul>
        <li><a href="#essential-parts">Essential Parts</a></li>
        <li><a href="#tools">Tools</a></li>
        <li><a href="#optional-parts">Optional Parts</a></li>
      </ul>
    </li>
    <li>
      <a href="#filament">Filament</a>
      <ul>
        <li><a href="#rigid">Rigid</a></li>
        <li><a href="#flexible">Flexible</a></li>
      </ul>
    </li>
  </ol>
</details>

[<img src = "https://github.com/alvaresc/DeltaZ/blob/main/Images/materials_image.jpg" width = "800">](https://rose-hulman.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=6991ba41-76bc-421c-a915-ad7800347957)

# BOM
There are some parts of the DeltaZ which are essential to the construction and functioning of the robot. I would recommend buying fasteners from [BoltDepot](https://www.boltdepot.com/Default.aspx) since you are able to buy part of a package. Note that the nuts, bolts, and washers are pretty tiny so you may want to order a few extra incase you drop them. Also, if you plan to attach end-effectors to your DeltaZ, I would recommend buying 4 additional 10mm Screws and Nuts.

### Essential Parts
| Part (Linked)| Description | Quantity    | Unit Cost | Total Cost |
|   :----:   |    :----:   |   :----:   |   :----:   |   :----:   |
| [Arduino Nano](https://www.amazon.com/ATmega328P-Microcontroller-Board-Cable-Arduino/dp/B00NLAMS9C/ref=asc_df_B00NLAMS9C/?tag=hyprod-20&linkCode=df0&hvadid=309776868400&hvpos=&hvnetw=g&hvrand=11064455047215980478&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9016050&hvtargid=pla-593018008274&psc=1) | Microcontroller with headers | 1 | $9.99 | $9.99 |
| [Expansion Shield](https://www.amazon.com/HiLetgo-Expansion-Sensor-Arduino-Duemilanove/dp/B00OLBDXC6/ref=sr_1_17?dchild=1&keywords=arduino+nano+expansion+board&qid=1626820970&sr=8-17)| Shield for Nano | 1 | $5.29 | $5.29 |
| [Servos](https://www.amazon.com/MG90S-Servo-Motor-Helicopter-Arduino/dp/B07L6FZVT1/ref=sr_1_6?crid=11I9YL8RPQNN0&dchild=1&keywords=mg90s&qid=1626821217&s=toys-and-games&sprefix=mg90s%2Ctoys-and-games%2C173&sr=1-6) | 4 of MG90s metal gear servos with included hardware | 1 | $15.98 | $15.98 |
| [10mm bolt](https://www.boltdepot.com/Product-Details.aspx?product=6380)|M3x10mm socket bolt| 3 | $0.07 | $0.21 |
| [8mm bolt](https://www.boltdepot.com/Product-Details.aspx?product=6379)|M3x8mm socket bolt| 4 | $0.07 | $0.28 |
| [Nut](https://www.boltdepot.com/Product-Details.aspx?product=4773)|3mm nut| 7 | $0.06 | $0.42 |
| [Washer](https://www.boltdepot.com/Product-Details.aspx?product=4513)|3mm flat washer| 3 | $0.06 | $0.18 |
| **TOTAL**| - |  20 | - | $32.35 |

### Tools
There are a few simple tools that you will need to assemble DeltaZ. If you have the proper size metric Allen key, then there is no need to purchase this. The cross wrench works well, but if you are comfortable using (and have) a pair of needle nose pliers, then that will work as well.

| Part (Linked)| Description | Quantity    | Unit Cost | Total Cost |
|   :----:   |    :----:   |   :----:   |   :----:   |   :----:   |
| [Allen key](https://www.mcmaster.com/7289A13/) | 2.5 mm hex L-key | 1 | $0.20 | $0.20 |
| [Mini cross wrinch](https://www.amazon.com/PZRT-Spanner-Titanium-Hexagonal-Maintenance/dp/B08QV51VVC/ref=sr_1_2_sspa?dchild=1&keywords=cross+wrench&qid=1626872992&s=hi&sr=1-2-spons&psc=1&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUExTzRMMDU5OFM2VkswJmVuY3J5cHRlZElkPUEwODczMDAyMzBSUUJSR1VSM1hNTSZlbmNyeXB0ZWRBZElkPUEwMjUyMjExMVo5VE5RWlFHS1JUUiZ3aWRnZXROYW1lPXNwX2F0ZiZhY3Rpb249Y2xpY2tSZWRpcmVjdCZkb05vdExvZ0NsaWNrPXRydWU=)|M2 M2.5 M3 M4 cross wrench| 1 | $5.99 | $5.99 |
| [Screw driver](https://www.mcmaster.com/5682A91/)|Number 0 Phillips| 1 | $3.34 | $3.34 |
| **TOTAL**| - |  3 | - | $9.53 |

### Optional Parts
Depending on if you are interested in learning about inputs and sensing, you make or may not decide to purchase any of the parts from the list. I will provide information about each of the inputs in the [6) Sensing](https://github.com/alvaresc/DeltaZ/wiki/6%29-Sensing) section, but you do not need to buy every input device (unless you want to). I would most recommend the potentiometer and force sensitive resistor if you had to only pick two inputs. If you are interested in learning about inputs, I recommend buying, at minimum, a breadboard and the male to female jumper cables. Also, if you plan on adding an additional servo or other high draw elements to your DeltaZ, you must use an external power supply to meet the current demand of your components (the total current draw must be under 0.5A with USB supply or under 1A with external barrel supply). Most of the electronics are linked to Sparkfun, a reputable electronic component distributor. 

| Part (Linked)| Description | Quantity    | Unit Cost | Total Cost | Notes |
|   :----:   |    :----:   |   :----:   |   :----:   |   :----:   |   :----:   |
| [Breadboard](https://www.sparkfun.com/products/12002) | Small breadboard with adhesive | 1 | $4.95 | $4.95 | Recommended for wiring inputs |
| [Male to female jumpers](https://www.sparkfun.com/products/9385)| 10 pack M/F | 1 | $4.50 | $4.50 | Useful for routing signals from Arduino to breadboard|
| [Low profile jumpers](https://www.sparkfun.com/products/124)| 140 pc jumper wire kit | 1 | $5.95 | $5.95 | Useful routing signals neatly on breadboard|
| [Photocell](https://www.sparkfun.com/products/9088) | Mini Photocell | 1 | $1.50 | $1.50 | Requires 10K resistor, analog input |
| [Force sensitive resistor](https://www.sparkfun.com/products/9375) | 0.5" FSR | 1 | $6.95 | $6.95 | Requires 10K resistor, analog input |
| [Potentiometer](https://www.sparkfun.com/products/9806) | 10K trimpot with knob | 1 | $0.95 | $0.95 | Analog input |
| [10K Resistors](https://www.sparkfun.com/products/14491) | 20 pack of 10K resistors | 1 | $1.20 | $1.20 | Necessary for Photocell and FSR |
| [Servo Extender](https://www.sparkfun.com/products/15808) | M/F Servo extension cable | 1 | $2.95 | $2.95 | Must Remove Shroud with 3/16" flathead screwdriver! Route ground, voltage and signal from Arduino to breadboard|
| [Flathead Screwdriver](https://www.mcmaster.com/5682A15/) | 3/16" x 3" flathead screw driver | 1 | $3.80 | $3.80 | to remove shroud on Servo Extender|
| [Joystick Module](https://www.amazon.com/HiLetgo-Controller-JoyStick-Breakout-Arduino/dp/B00P7QBGD2/ref=sr_1_1_sspa?dchild=1&keywords=Joystick+module&qid=1626893430&sr=8-1-spons&psc=1&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUEzMjZaOE8xU1FCQ1VWJmVuY3J5cHRlZElkPUExMDIxMDAzRDFMWjFHVTlQWVdKJmVuY3J5cHRlZEFkSWQ9QTAwNDIxODEyTDZQRkY1M0dWM1NOJndpZGdldE5hbWU9c3BfYXRmJmFjdGlvbj1jbGlja1JlZGlyZWN0JmRvTm90TG9nQ2xpY2s9dHJ1ZQ==) | Joystick sensor for ps2 | 1 | $4.89 | $4.89 | Analog input |
| [Colored pencils](https://www.amazon.com/Crayola-68-4112-Colored-Pencils-12-Pack/dp/B009R5RQU6/ref=sr_1_2?dchild=1&keywords=short+colored+pencils&qid=1626959577&sr=8-2) | 12 pack, short Crayola | 1 | $3.29 | $3.29 | For drawing with DeltaZ |
| [Letter stamps](https://www.amazon.com/gp/product/B0793YCQLH/ref=ppx_yo_dt_b_asin_title_o02_s01?ie=UTF8&psc=1) | Small wooden alphabet stamps | 1 | $7.99 | $7.99 | For stamping with DeltaZ |
| [Power supply](https://www.amazon.com/ELEGOO-100V-240V-Converter-Adapter-Certificate/dp/B074BRR5YN/ref=sr_1_8?dchild=1&keywords=power+supply+arduino&qid=1626959729&sr=8-8) | Elegoo 9V DC 1A supply | 1 | $7.98 | $7.98 | Necessary for additional current draw |

<!---| [Ultrasonic distance sensor](https://www.sparkfun.com/products/15569) | HC-SR04 sensor| 1 | $3.95 | $3.95 | Not an analog input! Will require additional coding/wiring |--->

# Filament
### Rigid 
All of the rigid components of the robot will be printed out of PLA (polylactic acid). Any PLA of any color that is suitable for your printer will work for DeltaZ. If you are going to purchase PLA, remember to purchase the correct diameter of filament - some printers call for 2.85 mm filament, and other call for 1.75 mm filament. If you must purchase PLA, here are my recommended filaments: 

>Recommended 1.75 mm PLA filament ($19.99/kg): [Overture PLA](https://www.amazon.com/OVERTURE-Filament-Printer-Dimensional-Accuracy/dp/B08HVP2Q1C/ref=sr_1_1_sspa?dchild=1&keywords=PLA&qid=1626818062&sr=8-1-spons&psc=1&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUEyVzROUExWUzBGOUxKJmVuY3J5cHRlZElkPUEwNjM5NjQ3M0JWSzBQRllKRDNJQiZlbmNyeXB0ZWRBZElkPUEwNDE2Mzc1VDMwWFdPMlY1VkNEJndpZGdldE5hbWU9c3BfYXRmJmFjdGlvbj1jbGlja1JlZGlyZWN0JmRvTm90TG9nQ2xpY2s9dHJ1ZQ==)

>Recommended 2.85 mm PLA filament ($24.88/kg): [eSUN PLA](https://www.amazon.com/eSUN-Printer-Filament-2-2lbs-Diameter/dp/B01EKFV4RS/ref=sr_1_3?dchild=1&keywords=PLA+2.85+mm&qid=1626818478&sr=8-3)

Again, there really isn't a "magic" PLA here. Anything that works with your printer will work just fine for the robot. 

### Flexible
The flexible components of DeltaZ are printed from a flexible material called TPU (thermoplastic polyurethane). TPU is not as common as PLA, so it is likely that you will need to purchase this. There is one type of TPU95A (TPU with a hardness rating of 95A). If you have a bowden drive printer (filament driving motor is not on the extruder), then you should order one of the two filaments below. Although many places online will say that you cannot print TPU on a bowden drive printer, the SainSmart and Ultimaker PLA will work. If you need to purchase TPU:

>Recommended 1.75 mm TPU 95A filament ($29.99/0.8kg): [SainSmart TPU](https://www.amazon.com/SainSmart-Flexible-Printing-Filament-Dimensional/dp/B00TI3JUUQ/ref=sr_1_1_sspa?dchild=1&keywords=sainsmart%2BTPU&qid=1626819135&sr=8-1-spons&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUEyVjU1UlJMTlNNWDhBJmVuY3J5cHRlZElkPUEwMjA5NTMxMzdFQjhZTEhPRVpWVSZlbmNyeXB0ZWRBZElkPUEwNzQwMTkwMTVHWFM2NzlBSTJYSyZ3aWRnZXROYW1lPXNwX2F0ZiZhY3Rpb249Y2xpY2tSZWRpcmVjdCZkb05vdExvZ0NsaWNrPXRydWU&th=1)

>Recommended 2.85 mm TPU 95A filament ($49.95/0.75 kg): [Ultimaker TPU](https://www.dynamism.com/ultimaker-nfc-pla-white.html)

I know that the Ultimaker 2.85 mm TPU filament is expensive, but it is the only 2.85 mm TPU that I have worked with and can guarantee will work for you. If that is out of your price range, then [Polymaker TPU](https://www.amazon.com/Polymaker-PolyFlex-Flexible-Filament-Dimensional/dp/B083XJ2NQ8/ref=sr_1_3?dchild=1&keywords=2.85+mm+TPU+95A&qid=1626819617&sr=8-3) at $29.99 would be a better option for you (based on its reviews). For more information on 3D printing and tips on how to get your TPU prints to work, see the 3D Printing section of the [2) Building](https://github.com/alvaresc/DeltaZ/wiki/2%29-Building) page.