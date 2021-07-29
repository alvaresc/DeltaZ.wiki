Talk about how robots interact with their environment and how this is useful

<!-- TABLE OF CONTENTS -->
<details open="open">
  <summary>Contents</summary>
  <ol>
    <li><a href="#introduction-to-manipulation">Introduction to Manipulation</a></li>
    <li>
      <a href="#manipulation-ideas">License</a>
      <ul>
        <li><a href="#drawing">Drawing</a></li>
        <li><a href="#stamping">Stamping</a></li>
        <li><a href="#soccer">Soccer</a></li>
      </ul>
    </li>
    <li><a href="#designing-an-end-effector">Designing an End-Effector</a></li>
  </ol>
</details>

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
5. Fire up the GUI.
6. Move the robot directly down using the Z Position slider such that the colored pencil is pressing into the drawing surface hard enough to leave a mark.
7. Use the configure menu to set the current z value as the zMin. This will allow you to consistently go to the drawing level without damaging the robot or the pencil. 
8. Use the X-Y Position slider to draw a picture. You may need to use the Z Position slider to lift the pencil up. 

Have fun drawing!

### Stamping
[<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/stamping.png" width="500">](https://photos.app.goo.gl/ikjyUNjbxHmMDo937)

(Note that in this video, I am holding the top of the DeltaZ to prevent tipping. However, if you have the base attached, I would recommend using sticky notes to stamp on)

1. 3D-print the stamp holder from TPU. The STL file is in DeltaZ\CAD\STL\Manipulation and Other Components or linked [here](https://github.com/alvaresc/DeltaZ/blob/main/CAD/STL/Manipulation%20and%20Other%20Components/stamp_holder.stl) 
2. Acquire [stamps](https://www.amazon.com/gp/product/B0793YCQLH/ref=ppx_yo_dt_b_asin_title_o02_s01?ie=UTF8&psc=1). 
3. 

### Soccer
[<img src="https://github.com/alvaresc/DeltaZ/blob/main/Images/playing_soccer.png" width="500">](https://photos.app.goo.gl/8UkdY4hxhD5TVSTd6)

# Designing an End-Effector

