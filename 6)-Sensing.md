_How to receive information about the world and act_

<!-- TABLE OF CONTENTS -->
<details open="open">
  <summary>Contents</summary>
  <ol>
    <li>
      <a href="#general-setup">General Setup</a>
    </li>
    <li>
      <a href="#analog-inputs">Analog Inputs</a>
      <ul>
        <li><a href="#Potentiometer">Potentiometer</a></li>
        <li><a href="#photocell">Photocell</a></li>
        <li><a href="#Force-Sensitive-Resistor">Force Sensitive Resistor</a></li>
        <li><a href="#Joystick">Joystick</a></li>
        <li><a href="#combining-inputs">Combining Inputs</a></li>
      </ul>
    </li>
  </ol>
</details>

[<img src = "https://github.com/alvaresc/DeltaZ/blob/main/Images/sensing_play.jpg" width = "800">](https://rose-hulman.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=97014d5f-0ceb-4645-9899-ad7801882f69)

# General Setup
The key idea that I would like to convey in this section is that robots can recieve/sense information from their environment, process the information, and then make decisions and act upon that information.

Microcontrollers (which are the brains of the Arduino) have [digital inputs](https://www.arduino.cc/reference/en/language/functions/digital-io/digitalread/) and [outputs](https://www.arduino.cc/reference/en/language/functions/digital-io/digitalwrite/) which can either input or output a 1 or 0. As an example, consider a button which is a common digital input. If you press the button, you want the microcontroller to register it being pressed, and when you release it, you want the microcontroller to notice that the button is not pressed. There is no in-between state where the button is partially pressed. On the Arduino board, all of the pins are capable of digital input or output (even the pins labeled with A#) as seen in the "pinout" below (from [Arduino's documentation](https://docs.arduino.cc/hardware/nano)). (FYI: A pinout is just a diagram of the pin functionalities and their arrangement on the physical component). 

<img src = "https://github.com/alvaresc/DeltaZ/blob/main/Images/pinout_nano.png" width = "1200">

There are only a subset of all pins that are capable of analog input, and they are labeled with A and then a number (i.e. A0, A1...). I am not going to get into the science behind Analog to digital conversion because [this video](https://www.youtube.com/watch?v=cmc-BPtkdAU) explains it so much better than I ever could! Basically, an input comes in between 0 and 5 volts. Then, your Arduino converts this to a value between 0 and 1022 (since the resolution is 10 bits, there are 2<sup>10</sup> = 1023 options for values to map a signal between 0 and 5 volts to. 0 counts as one of the values, so your input can be 0,1,2,3...1022). Coding an analog input is easy since Arduino has a library function to do analog to digital conversion. It is called [analogRead()](https://www.arduino.cc/reference/en/language/functions/analog-io/analogread/), and it is super easy to use. You just wire an analog input to one of the A# pins and then call analogRead(pin). If your analog input was wired to A0, you would code, analogRead(A0).

The interesting thing about analog inputs is that with the same code, we can get the same output from various analog inputs. In this section, I am going to instruct you on how use code in the DeltaZ_communication.ino file to get the robot to move with a variety of input types. 

In terms of hardware, only acquire the analog inputs from the optional parts in the [1) Materials](https://github.com/alvaresc/DeltaZ/wiki/1%29-Materials) section that you think would be fun to play with. You do not need to buy all of the analog input components unless you really want them all. 

Follow these steps to get setup for analog inputs, and then I will show you how to wire and operate the various input components. 

1. Open DeltaZ_communication.ino and uncomment these following lines of code (by highlighting them and pressing ctrl+/) and then upload to the Arduino.

Before setup: This code defines global variables for the analog reading, and an average analog reading. 
```
int analogVal;
float avgAnalogVal;
int analogPin = A0;
```
(Notice - no code necessary in setup) 

In loop: This code finds the average of 5 sensor readings, maps to it the range op possible heaights, -75 to -35 mm, prints the height, then tells the robot to go to that height.
```
  avgAnalogVal = avg5Analog(analogPin);
  height = map(avgAnalogVal, 0, 1022, -75, -35);
  Serial.println("Height: "+String(height));
  myDelta.goTo(0, 0, height);
```

After loop: this function takes the average of five input readings. Often time analog inputs are noisy, so averaging 5 values prevents erratic motion of the robot. There is also a short delay between each reading to let the input reset if necessay.
```
float avg5Analog(int analogPin){
  float sumReadings = 0;
  int reading = 0;
  for (int i = 0; i<5; i++){
    reading = analogRead(analogPin);
    sumReadings = sumReadings + reading;
    delay(10);
  }
  return sumReadings/5;
}
```

2. If you chose to purchase the [Servo Extender](https://www.sparkfun.com/products/15808), then remove the shroud. To do this, you need to wedge a flathead screwdriver (I used a 3/16" screwdriver (or a flathead screwdriver close to this size) into the shroud to pop it off. [This video](https://www.youtube.com/watch?v=P80F2cfuvnk) gives a demonstration (do not remove pins). 

3. Connect the servo extender to the A0 row as shown by the red arrow below. If you did not purchase the servo extender, just connect 3 jumper cables in the same spot as the servo extender. On the servo extender, the colors indicate:
* Black -> Ground
* Red -> Power (5V)
* White -> Signal

If you use jumpers, keep track of which cable is connected to which pin for the following steps.

<img src = "https://github.com/alvaresc/DeltaZ/blob/main/Images/connect_servo_extender_v2.PNG" width = "500">

4. Run the cable out of the robot as shown below.

<img src = "https://github.com/alvaresc/DeltaZ/blob/main/Images/run_wire.jpg" width = "1200">

5. Screw the top onto DeltaZ. 

6. Remove the tape cover on the Breadboard and stick it to the top of DeltaZ.

7. Plug the Servo Extender into the Breadboard. Your robot should look like the following.

<img src = "https://github.com/alvaresc/DeltaZ/blob/main/Images/mount_breadboard.jpg" width = "500">

Breadboard are fun and easy to use. If you haven't used on before, [here](https://www.youtube.com/watch?v=fq6U5Y14oM4) is a video explaining how they are setup. 

You are ready to wire your first input!

# Analog Inputs
### Potentiometer
The first step to using any component is to read the documentation for the part and learn how it works and how it is wired. Briefly, a potentiometer is a resistor that can change resistance values based on the position of the knob. [Here](https://www.sparkfun.com/datasheets/Components/General/TSR-3386.pdf) is the data sheet for the TSR-3386 potentiometer, and [here](https://www.electrical4u.com/potentiometer/) is some further information on how a potentiometer works. From [SparkFun](https://learn.sparkfun.com/tutorials/sparkfun-inventors-kit-experiment-guide---v40/circuit-1b-potentiometer), here is the potentiometer pinout.

<img src = "https://github.com/alvaresc/DeltaZ/blob/main/Images/pot_pinout.jpg" width = "500">

And here is what the wiring should look like on your breadboard

<img src = "https://github.com/alvaresc/DeltaZ/blob/main/Images/pot_wiring.jpg" width = "600">

Here is a demo video (click on image).

[<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/pot_overall.jpg" width="500">](https://photos.app.goo.gl/dM5R5t5vE2KRczJs5)


### Photocell
Photocells are able to change resistance based on the intensity of light on the component. [Here](http://cdn.sparkfun.com/datasheets/Sensors/LightImaging/SEN-09088.pdf) is the datasheet, and [this video](https://www.youtube.com/watch?v=u9Riurh4y9U) gives more details of the working principle of a photoresistor. Below is the wiring diagram (take from [here](http://cactus.io/hookups/sensors/light/ldr/hookup-arduino-to-ldr-sensor)).

<img src = "http://static.cactus.io/img/sensors/light/ldr/ldr-circuit.jpg" width = "600">

What this shows is that one pin from the photoresistor needs to be connected to power, and the other pin needs to be connected to signal. From the pin that goes to signal, there needs to be a 10K (10,000 ohm) resistor. A resistor is an electrical component that restricts the flow of electricity causing a voltage drop across the resistor. [Here](https://www.digikey.com/en/resources/conversion-calculators/conversion-calculator-resistor-color-code) is a cool tool that tells you a resistor's value based on the colored bands on the resistor. Below is what the wiring looks like on our breadboard.

<img src = "https://github.com/alvaresc/DeltaZ/blob/main/Images/photo_wiring.jpg" width = "600">

The photocell is connected between power and ground (don't worry, there isn't a "direction" to a photocell. As long as you get the pins in the right locations, you can't go wrong. The same thing applies with direction of the 10K resistor). The 10K resistor is connected between signal and ground.

Experiment with covering the photocell and shining a light on it and see how DeltaZ responds. Here is a quick demo (click on image).

[<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/photo_cover.jpg" width="500">](https://photos.app.goo.gl/hDJuydQykWbVy82L6)

### Force Sensitive Resistor
A force resistive sensor can measure how hard something is pressing on it. [Here](https://cdn.sparkfun.com/assets/8/a/1/2/0/2010-10-26-DataSheet-FSR402-Layout2.pdf) is the datasheet, and [here](https://learn.adafruit.com/force-sensitive-resistor-fsr/overview) is a some information on the working principle. Good news, the wiring for the Force sensitive resistor (FSR) is exactly the same as the photocell. Just for clarification, here is wiring diagram (image from taken from here).

<img src = "https://github.com/alvaresc/DeltaZ/blob/main/Images/fsr_wiring.jpg" width = "600">

What this shows is that one pin from the FSR needs to be connected to power, and the other pin needs to be connected to signal. From the pin that goes to signal, there needs to be a 10K (10,000 ohm) resistor. Here is what this looks like on our breadboard.

And here is a demo video (click on image)!

[<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/fsr_cover.jpg" width="500">](https://photos.app.goo.gl/xhsNGM6tjGKELrHr6)

### Joystick
The joystick module is a bit more challenging to wire up than the other inputs. The joystick is basically two potentiometers in one. If you move the stick along the x-axis, that adjusts one potentiometer, and if you move the joystick in the y-axis, you adjust the other potentiometer. Of course, if you only want to use one axis of the joystick, you can easily wire the it as shown below. This will allow you to use the same code as before.

<img src = "https://github.com/alvaresc/DeltaZ/blob/main/Images/1dof_joystick_wiring.jpg" width = "600">

The first 3 pins are connected to the joystick (ground, +5V, and VRx), are connected to ground power and signal. This requires no additional wires to be routed! Here is a demo video (click on image).

[<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/1dof_joystick_cover.jpg" width="500">](https://photos.app.goo.gl/PqMtFPEeGyZLx3eM8)

If you want dive into something a bit more advanced, we can use the other axis of the joystick with a bit of coding and wiring. Let's control the x- and y-position of the robot using the joystick. First, lets wire the joystick. First, you need to take one of your jumpers, connect it to A1, and then run it though the same hole as the servo extender. Connect this jumper to the VRy pin on the Joystick as shown below. 

<img src = "https://github.com/alvaresc/DeltaZ/blob/main/Images/2dof_joystick_wiring.jpg" width = "600">

Comment out the code for the general analog input. Comment in this code, and then upload to your arduino: 

From before setup:
```
int zVal = -47.06;
int xVal;
int yVal;
int analogX;
int analogY;
int analogZ;
int zPin = A2;
int xPin = A1;
int yPin = A0;
```

In the loop:
```
  analogX = avgAnalogFast(xPin);
  xVal = map(analogX, 0, 1022, -21, 21);
  analogY = avgAnalogFast(yPin);
  yVal = map(analogY, 0, 1022, -21, 21);
  myDelta.goTo(xVal,yVal,zVal);
```

After the loop: 
```
float avgAnalogFast(int analogPin){
  float sumReadings = 0;
  int reading = 0;
  for (int i = 0; i<5; i++){
    reading = analogRead(analogPin);
    sumReadings = sumReadings + reading;
  }
  return sumReadings/5;
}
```
(This is the same averaging functions as before except without the delay. It makes the joystick run more smoothly).

<img src = "https://github.com/alvaresc/DeltaZ/blob/main/Images/2dof_joystick_wiring.jpg" width = "600">

Here is a demo of this functioning (click on image)!

[<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/2_dof_cover.jpg" width="500">](https://photos.app.goo.gl/PqMtFPEeGyZLx3eM8)

### Combining Inputs
If you get creative, you can combine the different sensors to control the different degrees of freedom of the robot. In this example, you can use the same code from the joystick section except comment in the final two lines in the loop:

```
  analogZ = avgAnalogFast(zPin);  // only uncomment this line if using potnetiometer with joystick
  zVal = map(analogZ, 0, 1022, -75, -35); // only uncomment this line if using potnetiometer with joystick
```

You can control the XY position of the robot using the joystick and the Z-position using the potentiometer. This allows you to move the robot around in 3 degrees of freedom! In terms of wiring, use exactly the same wiring as given above for the joystick. For the potentiometer, connect another servo extender to row A2 and run it out of the robot to the board. Then wire the potentiometer as given above. Here is how I laid out my board.

<img src = "https://github.com/alvaresc/DeltaZ/blob/main/Images/3dof_wiring.jpg" width = "600">

Here is a quick demo video (click on image).

[<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/3dof_cover.jpg" width="500">](https://photos.app.goo.gl/inYKH1Wudy95UP3C9)

If all of these aren't interesting enough for you, there are a number of other analog inputs including IR Distance sensors, ultrasonic distance sensors, temperature sensors, humidity sensors, etc. The key idea here is that robots can gain input from their surroundings and then act upon that information. I encourage you to program different functionalities with the robot and its sensors and share back to the community in the [Discussions](https://github.com/alvaresc/DeltaZ/discussions/categories/show-and-tell) page! Can you design an end effector that can do something interesting given a sensor input? Can you make a game with DeltaZ? Use your creativity to explore and learn.