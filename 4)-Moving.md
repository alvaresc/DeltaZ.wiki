_How to get DeltaZ moving and the supporting math_

<!-- TABLE OF CONTENTS -->
<details open="open">
  <summary>Contents</summary>
  <ol>
    <li><a href="#first-movements">First Movements</a></li>
    <li><a href="#forward-and-inverse-kinematics">Forward and Inverse Kinematics</a>
      <ul>
        <li><a href="#forward-kinematics-example">Forward Kinematics Example</a></li>
        <li><a href="#inverse-kinematics-example">Inverse Kinematics Example</a></li>
        <li><a href="#forward-and-inverse-kinematics-of-deltaz">Forward and Inverse Kinematics of DeltaZ</a></li>
      </ul>
    </li>
    <li><a href="#special-functions">Special Functions</a></li>
    <li><a href="#videos-of-other-manipulators">Videos of Other Manipulators</a></li>
  </ol>
</details>

[<img src = "https://github.com/alvaresc/DeltaZ/blob/main/Images/moving_play.jpg" width = "800">](https://rose-hulman.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=d77d7449-a970-470c-9314-ad7801519024)

# First Movements
We will first get DeltaZ moving with its GUI. Before we run any code, I want to give a brief overview of how the code is setup and where it is run. On the Arduino, you will run the file, DeltaZ_communication.ino. If you downloaded the repository as recommended in [3) Setup](https://github.com/alvaresc/DeltaZ/wiki/3%29-Setup), this file is in DeltaZ\Arduino\DeltaZ_communication. Within this folder, there should be three files, DeltaRobot.cpp, DeltaRobot.h, and DeltaZ_communcation.ino. You must have all three of these files in the DeltaZ_communcation folder for the code to function. DeltaRobot is a library which contains the code to create a Delta object ([here](https://www.youtube.com/watch?v=SiBw7os-_zI) is a link to learn more about object oriented programing if you are interested! Also [freeCodeCamp](https://www.freecodecamp.org/) is an awesome resource to learn how to code). Essentially a Delta object has information, or properties, such as where the end-effector of the robot is, the joint angles of the robot, and anything else that would be important for a Delta to know. The Delta object can also do things with its methods, or functions. A summary of what the Delta knows and can do is given below.

|Delta Object|
|  :------  |
|<ul>**What the Delta knows:**<li>θ1, θ2, θ3</li> <li>x0, y0, z0</li> <li>servo1, servo2, servo3</li><li>Workspace size</li><li>Physical parameters of robot</li></ul>|
|<ul>**What the Delta can do:**<li>goHome()</li> <li>goTo(x, y, z)</li> <li>goToAngle(θ1, θ2, θ3)</li> <li>setupMotors(pin1, pin2, pin3)</li><li>setupMotors(pin1, pin2, pin3)</li><li>reportPosition()</li><li>reportAngles()</li><li>testInWorkSpace(x, y, z)</li><li>Calculate forward and inverse kinematics</li></ul>|

You do not need to understand what each of these properties are and how to use all of the methods (if you want to learn more about the methods, the [DeltaRobot.cpp](https://github.com/alvaresc/DeltaZ/blob/main/Arduino/DeltaZ_communication/DeltaRobot.cpp) file has further information and comments). What you should know is that the Arduino will run a sketch that creates a Delta object. The code that runs on the Arduino also handles messages which are sent through the serial port of the the Arduino via simple messages (think GOTO X Y Z or HOME). If you run the Delta_communications.ino file on the DeltaZ, the robot will simply move to its home position and sit there idle waiting for incoming messages. 

What we need is something to communicate with the Delta_communications.ino file. This is exactly what the GUI does! The GUI is located in DeltaZ\GUI\DeltaZ_GUI_Compiled (or [here](https://github.com/alvaresc/DeltaZ/blob/main/GUI/DeltaZ_GUI_Compiled/DeltaZ_GUI.exe) if you did not download the repository as a ZIP). You will run the GUI on your computer. The GUI has a lot of cool functionalities such as an XY slider and stick model which we will talk about more later. When using these parts of the GUI, the GUI sends messages to Arduino via the "serial port". Think of the serial port as a walkie talkie. The GUI will send a message on the walkie talkie to the Arduino, and then the Arduino will hear the message and then do whatever the message said. Then, the Arduino will send another message back to the GUI saying that the task is complete. In summary, here is how the GUI and Arduino tag team to make your DeltaZ move:

<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/software_setup.PNG" width="1000">

So now that you have an understand of what is going on with the pipes of the software, it is time to run some code. Run DeltaZ_communication.ino on the Arduino (while the file is in a folder called DeltaZ_communication that contains the other two DeltaRobot files mentioned above). If you have set this up correctly, when you open DeltaZ_communication.ino, it will look like this (notice you have three tabs on top, DeltaZ_communcation, DeltaRobot.cpp, and DeltaRobot.h). 

<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/running_communications.PNG" width="500">

Upload DeltaZ_communcation.ino to the Arduino. Note that it may move sporadically while uploading (this is okay since the delta is flexible). After uploading, the robot should go to its home position where all of the forearms are parallel to the ground.

Next, you will want to run DeltaZ_GUI.exe. When the program opens (be patient, it may take a moment), you will need to type the name of the serial port that your Arduino is connected to. After this, you are ready to move the robot. Let me walk you through how to move the robot with the GUI. I will explain more functions of the GUI in the next section as well. 

First off, I would recommend setting your delta up so the front dot is facing you. This makes moving the robot much more intuitive. The image below shows the coordinate axis that DeltaZ knows which is located at the center of its servos. 

<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/dot_orientation.PNG" width="500">

Note that (x,y,z) = (0,0,0) is right in the middle of the servo motors. The Delta must be at a negative z-height. As the robot's end-effector moves down, it will be at a more negative z-height (i.e. z=-35 mm is the max height of the end-effector and -75 mm is the lowest the end-effector can travel). The workspace of the robot, which is clear blue, is labeled in the image below. This is a cross-sectional view of the robot at the center of the servos. (Note: all dimensions are in millimeters, and ϕ indicates a diameter).

<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/labeled_workspace_v2.PNG" width="800">

You can change the XY position of the robot by clicking and dragging the blue dot in the Teleoperate-Position Panel. You can adjust the z-height of the robot by adjusting the Z position slider. 

I recommend enabling the 3D Model (it may take a few moments to start up). This will show you a model of what your physical robot should be doing as you move it. 

If you ever get your DeltaZ in a weird position or just need to reset, you can always click on the Home button in the upper right corner to take the robot to its neutral position. 

Have fun playing! We will review the other functionalities of the DeltaZ in the next few section. I recommend familiarizing yourself with how the robot moves before going onto the next section. 

# Forward and Inverse Kinematics
Before we get into some awesome robot math, I want to make sure that we are on the same page with a few terms:
* **End-effector:** this is the part of the robot that actually does the required task of the robot. As a roboticist we care about the location (in x, y, and z coordinates) of the end-effector because that is the part of the robot that will do useful work. On DeltaZ, I would consider the the lower triangle of the robot and anything attached to this part to be the end-effector, as shown below.  

<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/end-effector.PNG" width="500">

* **Joint Angles:** for DeltaZ, the joint angles of the robot are the angles of the forearms with respect to the ground, as shown below:

<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/label_joint_angles.PNG" width="500">

* **Workspace:** this is the location where the end effector of the robot can access. For DeltaZ, the workspace of the workspace is the cylinder diretly 

Lets us also define where the end-effector is in space (x0, y0, z0), relative to an origin (position x=0, y=0, z=0). The image below shows where the origin is located on the robot and how the end-effector is labeled.

<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/label_end_effector_position.PNG" width="500">

### Forward Kinematics Example
Let's consider a simple robot arm that has one motor and one arm that is 1 meter long. We would like to know where the end-effector of the robot is with respect to its base. The only information that we know is what angle the robot is at relative to the ground. Here is the robot.

<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/simple_robot_setup_v2.PNG" width="500">

I have used some variables to define the dimensions of the robot. In summary:
* _a_: length of the robot arm
* _θ_: angle of the robot arm with respect to the ground
* _x_: horizontal position of the end effector (in the +x direction from the origin)
* _y_: vertical position of the end effector (in the +y direction from the origin)

Let's add some values to the dimensions of the robot. Lets say that the robot is 1 meter long(_a_ = 1 m), and the robot is positioned 36° above horizontal (_θ_ = 36°). **In for forward kinematics problem, we find the position of the end-effector given the joint angle of the robot.** We know that cosine(angle) = adjacent/hypotenuse. In this case, the adjacent side of the triangle created by the robot is _x_ (unknown), and the hypotenuse is 1 meter. We also know that sin(angle) = opposite/hypotenuse. The opposite side of the triangle created by the robot is _y_ (unknown), and the hypotenuse is 1 meter. Knowing this information, we can solve the forward kinematics problem. 

<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/fwd_kin_v2.PNG" width="700">


### Inverse Kinematics Example
Let's think about our simple robot again. Lets say that we have a fancy device strapped to the end-effector of the robot that can tell us its (x,y) position. However, we do not have any way to measure the angle of the robot with respect to the ground. **In the inverse kinematics problem, we find the joint angle of the robot knowing the position of the end-effector.** In my opinion, this problem is actually easier for our simple robot. Let's consider a new robot position where the end-effector is at (x,y) = (0.5 m, 0.866 m). How do we find the angle of the robot? Let's see!

<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/inv_kin_v2.PNG" width="700">

### Forward and Inverse Kinematics of DeltaZ
You can solve the forward and inverse kinematics problem on the DeltaZ as well! I will not be going into the details of the math for the forward and inverse kineamtics of DeltaZ because it is somewhat complex (see [this website](https://hypertriangle.com/~alex/delta-robot-tutorial/) or [this paper](http://robby.caltech.edu/~jwb/courses/ME115/handouts/DeltaKinematics.pdf) if you want to learn more about the detials). However, we can see forward and inverse kinematics happening in real time on the DeltaZ!

Make sure that you have your DeltaZ running the DeltaZ_communication.ino script and the GUI running on your computer as described previously. I want you to select enable on both the Teleoperate - Angle and the Stick View. Your GUI should look like this.

<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/gui_startup.PNG" width="1000"> 

When you move the robot with the features in the Teleoperate - Position panel (i.e. dragging the blue dot and adjusting the Z Position), you will notice that the Current Joint angles and Teleoperate - Angle Sliders will update. Does this sound familiar?? We are solving the inverse kinematics problem here. Let me break this down:
1. You set the (x,y,z) position of the end-effector using the GUI
2. This sends a message to the Arduino saying "Go to the position I just set".
3. Arduino calculates the joint angles of the robot (i.e. solves the inverse kinematics problem)
4. The Arduino tells the GUI "Here are the joint angles of the robot"
5. The GUI updates its features with the new joint angles. 

How cool is that! 

Now, lets see how we can solve the forward kinematics problem with DeltaZ. To do this, adjust the sliders in the Teleoperate - Angle Panel. When you do this, you are adjusting the joint angle for one arm only. You should see this on the robot and on the stick model. You should also see that the Current Position and the features in the Teleoperate - Position panel are updating too! Lets break down how this is happening.
1. You set the joint angles of the robot (θ1, θ2, θ3) using the GUI
2. This sends a message to the Arduino saying "Go to the position defined by these angles I just set".
3. Arduino calculates the position of the robot at the specified robot (i.e. solves the forward kinematics problem)
4. The Arduino tells the GUI "Here is the position of the robot"
5. The GUI updates its features with the new position.

You will notice that sometimes, you drag one of the angles too far, and the Teleoperate - Angle panel lights up red and the robot stops moving. This is because you ran the robot out of its workspace. You can run the delta out of the Z limits as shown here (notice the Z Position slider is at its minimum).

<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/out_of_z.PNG" width="1000"> 

Or you can run the robot out of the x,y limits of the robot (defined by a radius) as shown here. Notice that the blue dot has turned red and is on the limit of its radius. 

<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/out_of_xy.PNG" width="1000">

You may adjust the workspace by clicking on the the configure button and setting a Radius that is less that 30 mm, a Zmin greater than -75 mm, and a Zmax less than -35mm. You can also revert to the default workspace on this page. 

<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/configure_params.PNG" width="400">

You can also move to a specific position or set specific joint angles using the Move To Position panel. To do this, enter a position that is within the workspace of the robot or joint angles that yield a position within the workspace. The, depending on your input, you can press XYZ Go or θ Go, and the robot will move to that position, and the rest of the GUI will update. If the input is outside of the workspace, the GUI will make a sound and the values will revert to their original values. 

If you would like to learn more about forward and inverse kinematics (or even dive into cool topics such as robot dynamics, control, or planning, then I would check out [Sicilano's Robotics: Modeling, Planning and Control](https://link.springer.com/content/pdf/10.1007%2F978-1-84628-642-1.pdf). [Here](https://www.youtube.com/watch?v=VjsuBT4Npvk) is a video that does a pretty good job introducing FK and IK as well as DH parameters that can be used with more complex robots.

Also, there is an awesome online calculator for delta-style robots like DeltaZ [here](https://www.marginallyclever.com/other/samples/fk-ik-test.html). You can change the size of the robot, and it will automatically calculate the forward and inverse kinematics for you. 

# Special Functions
(For more advanced users)
If you want to practice your text coding abilities, then this section is for you! If it isn't your time to do text coding, then that is okay, you can just skip this section. 

You will notice that there Special Functions panel on the GUI has four buttons that call four different special functions as shown below.   

<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/special_functions_panel.PNG" width="200">

You are able to write your own functions in the DeltaZ_communication.ino script. To do this:
1. Open up DeltaZ_communication.ino (which should be in a folder called DeltaZ_communication and with the two DeltaRobot files). 
2. Navigate to the section of the document that looks like this

<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/special_functions_in_code.PNG" width="400">

3. Add your own code to make the robot move or do anything that you like. 

You will see that for SF1, I programmed the robot to move in a circle. Some functions that may be useful for you are goTo(x, y, z), goToAngle(θ1, θ2, θ3), or goHome(). Note that prior to these functions, you must add "myDelta." to show that you are accessing the Delta object called myDelta (i.e. myDelta.goTo(), etc.). These functions will automatically update the GUI after they run. They also will not allow the robot to move to a position outside of the robot's workspace. If you aren't confident in the Syntax of Arduino, this is a [good video](https://www.youtube.com/watch?v=QO_Jlz1qpDw), and here is the [Arduino documentation](https://www.arduino.cc/reference/en/). 

Run your function by first closing the GUI, uploading your code to the Arduino, and then cliking on the special function that you would like to run. 

Alternatively, you can close the GUI and then upload the modified DeltaZ_communication.ino to the Arduino. Then open up the serial monitor by clicking the magnifying glass in the upper corner of the GUI. Then, run your function by typing SF 1, SF 2, SF 3, or SF 4 in the entry box then clicking send as shown below.

<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/serial_monitor.PNG" width="600">

I prefer to run the special functions via the serial monitor because you are able to use print statements to debug your code (i.e. Serail.println("Print something")).

Good luck coding! Post questions in the Discussions page if you run into trouble with anything. 

# Videos of Other Manipulators
I want to show you some other manipulators besides DeltaZ. Below are some links to see some other cool, funny, and amazing robots. 

1. [Delta robot in factory](https://www.youtube.com/watch?v=QFZMhsVn_CE)
2. [Human-safe manipulator](https://www.youtube.com/watch?v=dnUwqngH0bM)
3. [Crash test](https://www.youtube.com/watch?v=R5Gx8jpwyQ0)
4. [Picking up and placing unique objects](https://www.youtube.com/watch?v=l9U8X6I1vow)
5. [Human-Assist robot](https://www.youtube.com/watch?v=LgaFkWCtSGU)
6. [Haptic gloves to teleoperate](https://www.youtube.com/watch?v=rWHk4ht-boM&t=53s)
7. [Surgical robot sewing grape](https://www.youtube.com/watch?v=0XdC1HUp-rU)
8. [High speed robot hand](https://www.youtube.com/watch?v=-KxjVlaLBmk)
9. [ABB robot control](https://www.youtube.com/watch?v=SOESSCXGhFo)
10. [Fast pick and place demo](https://www.youtube.com/watch?v=e9geaPrEW3E)
11. [Mini ultra fast delta](https://www.youtube.com/watch?v=rHUnqYDgUFY)


