Cool ways to input information about the outside world to the robot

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
        <li><a href="#Joystick">Joystick</a></li>
        <li><a href="#IR-Sensor">IR Sensor</a></li>
        <li><a href="#Ultrasonic-Sensor">Ultrasonic Sensor</a></li>
        <li><a href="#Photoresistor">Photoresistor</a></li>
        <li><a href="#Force-Sensitive-Resistor">Force Sensitive Resistor</a></li>
        <li><a href="#combining-inputs">Combining Inputs</a></li>
      </ul>
    </li>
  </ol>
</details>

# General Setup
The key idea that I would like to convey in this section is that robots can recieve/sense information from their environment, process the information, and then make decisions and act upon that information.

Microcontrollers (which are the brains of the Arduino) have [digital inputs](https://www.arduino.cc/reference/en/language/functions/digital-io/digitalread/) and [outputs](https://www.arduino.cc/reference/en/language/functions/digital-io/digitalwrite/) which can either input or output a 1 or 0. As an example, consider a button which is a common digital input. If you press the button, you want the microcontroller to register it being pressed, and when you release it, you want the microcontroller to notice that the button is not pressed. There is no in-between state where the button is partially pressed. On the Arduino board, all of the pins are capable of digital input or output (even the pins labeled with A#) as seen in the "pinout" below (from [Arduino's documentation](https://docs.arduino.cc/hardware/nano)). A pinout is just a diagram of what the pin functionalities. 

<img src = "https://github.com/alvaresc/DeltaZ/blob/main/Images/pinout_nano.png" width = "1200">

There are only a subset of all pins that are capable of analog input, and they are labeled with A and then a number (i.e. A0, A1...). I am not going to get into the science behind Analog to digital conversion because [this video](https://www.youtube.com/watch?v=cmc-BPtkdAU) explains it so much better than I ever could! Basically, an input comes in between 0 and 5 volts. Then, your Arduino converts this to a value between 0 and 1022 (since the resolution is 10 bits, there are 2<sup>10</sup> = 1023 options for values to map a signal between 0 and 5 volts. 0 counts as one of the values, so your input can be 0,1,2,3...1022). Coding an analog input is easy since Arduino has a library function to do analog to digital conversion. It is called [analogRead()](https://www.arduino.cc/reference/en/language/functions/analog-io/analogread/), and it is super easy to use. You just wire an analog input to one of the A# pins and then call analogRead(pin). If your analog input was wired to A0, you would code, analogRead(A0).

The interesting thing about analog inputs is that with the same code, we can get the same output from various analog inputs. In this section, I am going to instruct you on how use code in the DeltaZ_communication.ino file to get the robot to move with various inputs. 

In terms of hardware, only acquire the analog inputs from the optional parts in the [1) Materials](https://github.com/alvaresc/DeltaZ/wiki/1%29-Materials) section that you think would be fun to play with. You do not need to buy all of the analog inputs unless you really want them all. Follow the following steps to get setup, and then I will show you how to wire and operate the various sensors. 

1. Open DeltaZ_communication.ino and uncomment these following lines of code (by highlighting them and pressing ctrl+/).



We are going to get into analog input and sensing in this section. 

# Analog Inputs
### Potentiometer
### Joystick
### IR Sensor
### Ultrasonic Sensor
### Photoresistor
### Force Sensitive Resistor
### Combining Inputs

If all of these aren't interesting enough for you, there are a number of other analog inputs including IR Distance sensors, temperature sensors, humidity sensors, etc. The key idea here is that robots can gain input from their surroundings and then act upon that information. 