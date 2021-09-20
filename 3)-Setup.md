_What you need to know to get DeltaZ's software up and running_

<!-- TABLE OF CONTENTS -->
<details open="open">
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#arduino">Arduino</a>
      <ul>
        <li><a href="#install-and-setup-arduino-software">Install and Setup Arduino Software</a></li>
        <li><a href="#install-CH340-driver">Install CH340 Driver</a></li>
        <li><a href="#running-files-on-arduino">Running files on Arduino</a></li>
      </ul>
    </li>
    <li>
      <a href="#GUI">GUI</a>
      <ul>
        <li><a href="#install-matlab-runtime-compiler">Install MATLAB Runtime Compiler</a></li>
        <li><a href="#install-CH340-driver">Install CH340 Driver</a></li>
        <li><a href="#running-the-deltaz-gui">Running the DeltaZ GUI</a></li>
      </ul>
    </li>
    <li>
      <a href="#tinkerCAD">TinkerCAD</a>
      <ul>
        <li><a href="#sign-up">Sign Up</a></li>
        <li><a href="#tutorials">Tutorials</a></li>
      </ul>
    </li>
  </ol>
</details>

[<img src = "https://github.com/alvaresc/DeltaZ/blob/main/Images/setup_play.jpg" width = "800">](https://rose-hulman.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=dbfe3c20-bdea-4d1f-88f8-ad780141999b)

# Arduino
[Arduino](https://www.arduino.cc/) is a free and open source software geared towards developing electronic projects. They have a number of awesome products, but DeltaZ uses one of their boards, the Arduino Nano. The Nano in an affordable product with great functionality. Your computer may not have the drivers to detect the Nano, so you may need to install them. This section will give you a brief overview of how to get the Arduino software, install the drivers for this board, and how to run programs. 
### Install and Setup Arduino Software
Downloading Arduino is pretty straightforward. Simply navigate to their [software page](https://www.arduino.cc/en/software) and download the option that is correct for your computer. 

<img src = "https://github.com/alvaresc/DeltaZ/blob/main/Images/arduino_download.PNG" width = "800">

After this, a .exe file should download to your computer. Just click next through the entire download process and use the defaults. If the download was successful, you should be able to run the Arduino IDE on your computer to being up a "sketch" or code script that looks like this:

<img src = "https://github.com/alvaresc/DeltaZ/blob/main/Images/arduino_IDE.PNG" width = "400">

Don't let the white space or code scare you off quite yet! I will walk you through how to use this later, and you do not need to write a line of text code if you do not want to. 

If you are experiencing trouble with the download, I would reference [this video](https://www.youtube.com/watch?v=TbHsOgtCMDc) for Windows users and [this video](https://www.youtube.com/watch?v=Q4RPK-gf-v4) for Mac users.

### Install CH340 Driver
The Arduino Nano requires a CH340 driver to be able to connect to board. Your computer may or may not have the drivers already installed. Rather than recreating a manual on how to do this, I reccomend checking out [SparkFun's Manual on installing CH340 Drivers](https://learn.sparkfun.com/tutorials/how-to-install-ch340-drivers#drivers-if-you-need-them). They have all of the information and files that you may need to download for Mac or Windows. 

Note: if you have a Mac, plugging in an Arduino Nano may cause your computer to turn off if the CH340 drivers are not installed correctly. Please verify and install the correct drivers before you plug the Arduino into your computer. Take note of the port name that your device is connected to.

The SparkFun link above provides information on how to know if you installed the drivers correctly towards the bottom of the page. In summary, you will know that you have completed this step successfully when you are able to plug in your Arduino and have your computer notice it in your list of serial ports.  
### Running files on Arduino
1. The first step to running a file on your Arduino is to first plug in the Arduino using the included USB cable (blue):

<img src = "https://github.com/alvaresc/DeltaZ/blob/main/Images/connect.jpg" width = "600">

2. Open up the Arduino IDE so you have a blank sketch that looks like the image of the sketch above.

3. Select the port of the board by selecting Tools->Port and selecting your Arduino (note, it will only appear if you have the correct driver installed).

<img src = "https://github.com/alvaresc/DeltaZ/blob/main/Images/selecting_port.png" width = "400">

4. Open the example program Blink by clicking File->Examples->01.Basic->Blink. Arduino has many useful example sketches. I would recommend looking [here](https://www.arduino.cc/en/Tutorial/BuiltInExamples) if you would like to see what other example programs Arduino has. 

<img src = "https://github.com/alvaresc/DeltaZ/blob/main/Images/opening_blink.png" width = "400">

5. Upload Blink by clicking the circle with an arrow to the right. Note that the program will be verified (checked to ensure no errors) then it will be uploaded. You you just want to verify the program without uploading, you can click the the circle with a check mark. After you upload the program, one of the LEDs built into the Arduino should begin blinking on for one second and then off for one second.

<img src = "https://github.com/alvaresc/DeltaZ/blob/main/Images/upload_verify.PNG" width = "400">

6. Modify and save the code. You can increase the frequency at which the light flashes by changing the delays from 1000 milliseconds to 500 milliseconds. After you upload this, the built in light on the Arduino should begin flashing more quickly than before. Save the sketch by clicking File->Save As. Select the name and location that is convenient for you (I chose modified_blink for my name). Note that Arduino will automatically create a folder for the file that has the exact same name as the sketch. It is essential to have your sketches in a folder with exactly the same name as the sketch. 

<img src = "https://github.com/alvaresc/DeltaZ/blob/main/Images/modify_blink.png" width = "400">

Good work, you just uploaded, ran, and modified your first Arduino sketch.

# GUI
In order to run the GUI for DeltaZ, you must have MATLAB Runtime Compiler (MRC) installed on your computer. Although MATLAB is not free, MRC is free. Once you have MRC installed, you should be able to run the DeltaZ GUI. 
### Install MATLAB Runtime Compiler
Install MRC by visiting [here](https://www.mathworks.com/products/compiler/matlab-runtime.html). If you are running a computer with Windows, download the MATLAB 2020a version, and if you are using MacOS, download the MATLAB 2019b version. When downloading, just click though by selecting yes and selecting the defaults. 

<!--<img src = "https://github.com/alvaresc/DeltaZ/blob/main/Images/MRC_version.PNG" width = "800">-->

### Running the DeltaZ GUI
1. Once you have the correct version of MRC installed, you can download the DeltaZ files by navigating to the [main repository page](https://github.com/alvaresc/DeltaZ). Click on the green "Code" button, then click download ZIP. If you would like to clone the project so you have source control, I would recommend downloading [GitHub Desktop](https://desktop.github.com/) and watching this [video](https://www.youtube.com/watch?v=8yqQeTbFZUg) to learn how to clone the project.  If you plan on making contributions to the code or adding large amounts of code to the repository, then you may also want to fork the repo (learn more [here](https://www.youtube.com/watch?v=nT8KGYVurIU) and please leave a comment in discussion before creating any pull requests). Although it is cool to learn how to use GitHub for source control, I will recommend that you just downlead the ZIP file and use a local copy on your computer.

<img src = "https://github.com/alvaresc/DeltaZ/blob/main/Images/download_files.PNG" width = "800">

2. Once the ZIP file downloads, extract all files to a convenient location. Navigate to the folder DeltaZ\Arduino\DeltaZ_communication. Run the DeltaZ_communication.ino (.ino is the file extension for Arduino sketches) file within the DeltaZ_communication folder. A large sketch should open up. Without changing any of the code, upload this file to your Arduino as shown previously. We will talk about the contents of this folder more in later sections. As a preview, the DeltaZ_communication.ino handles the communication with the GUI and controls the movements of the robot. 

3. Plug in your Arduino to your favorite port. 

4. Navigate to the Arduino communications folder DeltaZ-main\GUI\DeltaZ_GUI_Compiled and run the application called DeltaZ_GUI (for Windowns) or DeltaZ_GUI.app in the DeltaZ_GUI_MacOS folder (for MacOS). You computer computer may warn you that it is unsafe. Simply click on run anyway (I promise you that the GUI will not harm your computer). The GUI should pop open and look something like this:
<img src = "https://github.com/alvaresc/DeltaZ/blob/main/Images/opening_gui.png" width = "800">

Also, please be patient with your GUI opening and getting running, it takes a bit of time to get moving. After getting it running, it should respond relatively quickly.

5. Enter the name of your Arduino's COM port in the dialogue box that pops up and click "Okay". Even with no servos attached to your robot, the GUI should function. If you want to see something cool, click "Enable" on the Stick View. Wait a few seconds, and a model of your future DeltaZ will come up. If you click on and drag around the blue dot, you will see the stick view update in real time. Once you build your DeltaZ, it will move with this figure.

<img src = "https://github.com/alvaresc/DeltaZ/blob/main/Images/GUI_running.PNG" width = "800">


# TinkerCAD
TinkerCAD is a free online program by Autodesk. It is really useful and... oh yeah, did I mention it is a free CAD software?! Note that this section is not essential unless you wish to design your own circuits or hardware. In the [Manipulation] section, I will give some instructions on how to use the 3D designs sections of TinkerCAD which I think is really cool. You can also make your own circuits and even code an online verion of an Arduino with the circuits functionality of TinkerCAD. 
### Create Account
Creating an account with TinkerCAD is easy and straightforward. Simply go [here](https://www.tinkercad.com/) and click Join Now. 

### Tutorials 
If you would like to learn how to do 3D modeling in TinkerCAD, do the tutorials [here](https://www.tinkercad.com/learn/designs). They are called Place it! View it! Move it! Rotate it! There are other tutorials as well if you enjoy working with TankerCAD.
