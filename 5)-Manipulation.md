_Learn to make DeltaZ interact with its environment_

<!-- TABLE OF CONTENTS -->
<details open="open">
  <summary>Contents</summary>
  <ol>
    <li><a href="#introduction-to-manipulation">Introduction to Manipulation</a></li>
    <li>
      <a href="#manipulation-ideas">Manipulation Ideas</a>
      <ul>
        <li><a href="#drawing">Drawing</a></li>
        <li><a href="#stamping">Stamping</a></li>
        <li><a href="#soccer">Soccer</a></li>
      </ul>
    </li>
    <li><a href="#designing-an-end-effector">Designing an End-Effector</a></li>
  </ol>
</details>

[<img src = "https://github.com/alvaresc/DeltaZ/blob/main/Images/manipulation_image.jpg" width = "800">](https://rose-hulman.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=693b295d-fec3-4ee3-9134-ad7801719e11)

# Introduction to Manipulation
Robot manipulators consist of a series of bodies interconnected by articulated joints and have a means for performing a task ([Sicilano](https://books.google.com/books?id=jPCAFmE-logC)). Robot manipulators are helpful to us in many different ways. In particular, they can do work that is too dangerous, repetitive or heavy for humans. For example, here is an image of robot manipulators collaborating on fabrication processes in an automotive factory. 

<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/factory.jpg" width="500"> 

([Robotics Business Review](https://www.roboticsbusinessreview.com/manufacturing/7-key-robot-applications-in-automotive-manufacturing/))

Robots are useful in many other ways as well. This surgical manipulator can perform procedures with 20 more precision when compared with past methods.

<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/eye_robot.gif" width="400"> 

([ARVO](https://iovs.arvojournals.org/article.aspx?articleid=2267656))

There are even robots in space working on the ISS (international Space Station)

<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/space_manipulator.jpg" width="400"> 

([IEEE Spectrum](https://spectrum.ieee.org/automaton/robotics/robotics-software/robotic-arms-help-upgrade-international-space-station))

DeltaZ is a manipulator just like these robots, and with some creative designs, it change its environment in unique and interesting ways. I will walk you through a couple of different manipulation problems. Then, I will show you how to design your own custom end-effectors in TankerCAD so solve your own manipulation problems. 

# Manipulation Ideas
Here are three manipulation ideas that I had. **Note, click on images below subheadings to take you to a video demonstration!**
### Drawing
[<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/drawing.png" width="500">](https://photos.app.goo.gl/KAHXJHgvxtxVNFRt9)

(Note that in this video, I am holding the top of the DeltaZ to prevent tipping. However, if you have the base attached, I would recommend using sticky notes to draw on)

1. 3D-print the drawing delta out of TPU. The STL file for this part is in this file location: DeltaZ\CAD\STL\Manipulation and Other Components and is linked [here](https://github.com/alvaresc/DeltaZ/blob/main/CAD/STL/Manipulation%20and%20Other%20Components/drawing_soft_delta.stl).
2. Break off a short section of a colored pencil (~2 inches) and sharpen the pencil.
3. Attach the the drawing delta to DeltaZ referencing steps 14-17 of [2) Building](https://github.com/alvaresc/DeltaZ/wiki/2%29-Building) if needed. 
4. Insert the colored pencil in the central hole on the drawing delta.
5. Fire up the GUI and place a piece of paper under the robot. .
6. Move the robot directly down using the Z Position slider such that the colored pencil is pressing into the drawing surface hard enough to leave a mark.
7. Use the configure menu to set the current z value as the zMin. This will allow you to consistently go to the drawing level without damaging the robot or the pencil. 
8. Use the X-Y Position slider to draw a picture. You may need to use the Z Position slider to lift the pencil up. 

Have fun drawing!

### Stamping
[<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/stamping.png" width="500">](https://photos.app.goo.gl/ikjyUNjbxHmMDo937)

(Note that in this video, I am holding the top of the DeltaZ to prevent tipping. However, if you have the base attached, I would recommend using sticky notes to stamp on)

1. 3D-print the stamp holder from TPU. The STL file is in DeltaZ\CAD\STL\Manipulation and Other Components or linked [here](https://github.com/alvaresc/DeltaZ/blob/main/CAD/STL/Manipulation%20and%20Other%20Components/stamp_holder.stl) 
2. Acquire [stamps](https://www.amazon.com/gp/product/B0793YCQLH/ref=ppx_yo_dt_b_asin_title_o02_s01?ie=UTF8&psc=1). Ink is included with the stamps.
3. Attach the stamp holder using a 10mm Screw and a nut.
4. Add a stamp to the holder. Choose any letter you like.
5. Fire up the GUI and place a piece of paper under the robot. 
6. Place the ink pad on the side of the robot's workspace such that the robot can just reach the ink with the entire stamp.
7. We will use the save position functionality for this task. Manually move the robot so that it is a few centimeters above the ink. Save this as position 1 by clicking "Set" on the first row of features on the Save Position panel. (The Save Position panel allows your DeltaZ to remember and return to 4 desired position by clicking "Go". You can also reset the position by clicking "Reset" or run all 4 saved positions in a sequence by clicking the "Run Sequence" button).
8. Manually move the robot so that way it is pressing into the ink. Set this as position 2.
9. Slowly raise the robot up using the Z Position slider. 
10. Go home by clicking the home button. If saved position 3 isn't the home position (x = 0, y = 0, z = -47.06), then set that now. 
11. Manually move the robot down using the Z Position slider until the stamp is pressing on the paper. Save this as position 4.
12. Add a new piece of paper and follow this sequence for a quick stamp: Go to position 1, Go to position 2, slowly raise the end effector off of the ink using the Z Slider, Go to position 3, Go to Position 4. 


### Soccer
[<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/playing_soccer.png" width="500">](https://photos.app.goo.gl/8UkdY4hxhD5TVSTd6)

(Note, if you choose to do this manipulation task, I highly recommend that you use the base. Otherwise, at least configure zMin such that the boot cannot touch the ground. If so, the robot may flip over. Also, be wary of stepping on the ball and causing the robot to flip if you choose to not use the base.)  

1. 3D-print the ball, goal, and boot. Some notes on 3D-printing these parts: Use adhesion/brim and support to print the ball. I also recommend using support when printing the foot. The goal should be able to print without support. (As an added note, I got these parts from [Thingiverse](https://www.thingiverse.com/). This is a great resource to find STL files for 3D-printing). All parts are in the folder, DeltaZ\CAD\STL\Manipulation and Other Components or [here](https://github.com/alvaresc/DeltaZ/tree/main/CAD/STL/Manipulation%20and%20Other%20Components).
2. Attach the boot using 3 of the 10mm Screws in Nuts.
3. Fire up the GUI.
4. Move the boot to one side of the workspace. The foot should be off of the ground near the center of the ball at z = -47.06. If not, please adjust so that the toe of the boot is in the center of the ball. Set this as position 1.
5. Move the robot to the other side of the workspace maintaining z height. Save this as position 2. Ideally, position 2 would be between two of the Legs. 
6. Setup the goal downrange. 
7. Move the boot and place the ball where the boot was at in position 2.
8. (Optional) If you want, set two other positions on either side of the ball so that the robot does moves, feel free! 
9. Move the robot from position 1 to position 2 to kick the ball.

# Designing an End-Effector
Watch this video to walk you though designing an end-effector in TinkerCAD (click on the image).

[<img src = "https://github.com/alvaresc/DeltaZ/blob/main/Images/design_image.jpg" width = "800">](https://rose-hulman.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=583e7d28-e19c-4866-a11c-ad780177182a)

Before you design any parts, I would recommend watching [this video](https://www.youtube.com/watch?v=nMwG1wnESDA) on the engineering design process (it also gives a brief intro on different types of engineers. The engineering design process is universal for all types of engineering). It is important to consider what problem you are actually trying to solve and why before you make anything. 

Here is a demo video using a similar hook and weight that I 3D printed. 

[<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/hook_and_weight_cover.PNG" width="500">](https://photos.app.goo.gl/WGnkvNKrJJkJWYJM8)

With the ability to use TinkerCAD and the engineering design process, you have the ability to design any end-effector for your DeltaZ. I encourage you to design your own end-effectors to solve a fun, silly, or useful problem. Maybe make DeltaZ play your favorite sport or make it do something useful for you!