Explain how to get robot moving

<!-- TABLE OF CONTENTS -->
<details open="open">
  <summary>Contents</summary>
  <ol>
    <li><a href="#first-movements">First Movements</a></li>
    <li><a href="#forward-and-inverse-kinematics">Forward and Inverse Kinematics</a></li>
    <li><a href="#workspace">Workspace</a></li>
    <li><a href="#special-functions">Special Functions</a></li>
    <li><a href="#videos-of-other-manipulators">Videos of Other Manipulators</a></li>
  </ol>
</details>

# First Movements
We will first get DeltaZ moving with its GUI. Before we run any code, I want to give a brief overview of how the code is setup and where it is run. On the Arduino, you will run the file, DeltaZ_communication.ino, on the Arduino. If you downloaded the repository as recommended in [3) Setup](https://github.com/alvaresc/DeltaZ/wiki/3%29-Setup), this file is in DeltaZ\Arduino\DeltaZ_communication. Within this folder, there should be three files, DeltaRobot.cpp, DeltaRobot.h, and DeltaZ_communcation.ino. You must have all three of these files in the DeltaZ_communcation folder for the code to function. DeltaRobot is a library which contains the code to create a Delta object ([here](https://www.youtube.com/watch?v=SiBw7os-_zI) is a link to learn more about object oriented programing if you are interested! Also [freeCodeCamp](https://www.freecodecamp.org/) is an awesome resource to learn how to code). Essentially a Delta object has information, or properties, such as where the end-effector of the robot is, the joint angles of the robot, and anything else that would be important for a Delta to know. The Delta object can also do things with its methods, or functions. A summary of what the Delta knows and can do is given below.

|Delta Object|
|  :------  |
|<ul>**What the Delta knows:**<li>θ1, θ2, θ3</li> <li>x0, y0, z0</li> <li>servo1, servo2, servo3</li><li>Workspace size</li><li>Physical parameters of robot</li></ul>|
|<ul>**What the Delta can do:**<li>goHome()</li> <li>goToAngle(x, y, z)</li> <li>setupMotors(pin1, pin2, pin3)</li><li>setupMotors(pin1, pin2, pin3)</li><li>reportPosition()</li><li>reportAngles()</li><li>testInWorkSpace(x, y, z)</li></ul>|




# Forward and Inverse Kinematics

# Workspace

# Special Functions
(For more advanced users)

# Videos of Other Manipulators