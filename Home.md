# Lab 2: Soldering and Reverse Engineering

## By: Greta Phillips, Alyssa Kelly, and Rachel Rohrer

# Summary
The goal of this lab was to learn how to properly set up and use a soldering iron, as well as to build and test a robot using Sparkfun pieces and Arduino so that we can build them on our own in a future lab.

# Materials
* 2 Front Motor Mounts
* 2 Rear Motor Mounts
* 2 Motors
* 2 Wheels
* 1 Line Follower Mount
* 1 Line Follower Mount Plate
* 2 Line Follower Boards
* 2 Wire Jumper Cables
* 4 Side Struts
* 1 Nub Caster
* 1 Battery Pack Clip
* 1 Battery Holder
* 4 AA Batteries
* 1 Arduino MEGA
* 1 H-Bridge (TB6612FNG)
* 1 Bread Board Power Supply Stick (3.3V-5V)
* 1 Mini Breadboard
* 1 Half-Breadboard
* Connecting Wires
* Wires

# Assembly Procedures

### Motors and Wheels
1. For both motors, slide a *Rear Motor Mount* onto the motor and rotate the mount so that it snaps in place. Take care to keep the wires centered in the gap of the motor mount.
2. For both motors, attach a *Front Motor Mount* by pressing it onto the protruding eyelet of the motor. The rear and front motor mounts' rounded edges should be on the same side of the motor.
3. Snap the motors onto the *Bottom Chassis Plate* using the horizontal slots near the sides. The rounded edges of the motor and the wires should be facing the center of the chassis piece.
4. The motor shafts have two flat edges that match the flat edges of the wheels. Slide one wheel onto each motor shaft.
5. The end result will look like this
![](https://raw.githubusercontent.com/glph223/Lab-2-Soldering-and-Reverse-Engineering/master/IMG_6820.jpg)

### Line Follower
1. Place one of the two *Line Follower Boards* onto each end of the *Line Follower Mount* so that the pegs of the mount poke through the holes in the boards. The sensors should be facing down.
2. Place the *Line Follower Mount Plate* on top of the mount so that the clip slides through the center slot of the plate.
3. Snap the line follower assembly to the bottom side of the chassis at the front and route the wires through the large hole of the bottom plate.
4. The end result will look like this
![](https://raw.githubusercontent.com/glph223/Lab-2-Soldering-and-Reverse-Engineering/master/IMG_6821.jpg)

### Chassis
1. Snap the *Nub Caster* into the middle slot at the back of the *Bottom Chassis Plate*. The caster should be on the bottom of the plate.
2. On all four of the corners of the bottom plate, snap the *Side Struts* into place so that they are on the top side.
3. Place the *Top Chassis Plate* over the *Bottom Chassis Plate* but don't snap it together. Route the cables through the ovals of the top plate.
   * Through the Left Oval
      * Left Bumper Sensor
      * Left Line Follower
      * Left Motor wires
      * Left Wheel Encoder
         *_Did we have this?_
   * Through the Right Oval
      * Right Bumper Sensor
      * Right Line Follower
      * Right Motor wires
      * Right Wheel Encoder
         *_I don't remember these but my memory is bad_
4. Snap the *Top Chassis Plate* onto the *Side Struts*.
5. The end result will look like this
![](https://raw.githubusercontent.com/glph223/Lab-2-Soldering-and-Reverse-Engineering/master/IMG_6822.jpg)

### Batteries
1. Make sure there are batteries in the *Battery Holder*.
2. Place the *Battery Holder* into the back cavity between the top and bottom chassis plates. The barrel jack cable should come out on the left side.
3. Position the *Battery Pack Clip* on top of the battery pack and snap it into the *Bottom Chassis Plate*
5. The end result will look like this
![](https://raw.githubusercontent.com/glph223/Lab-2-Soldering-and-Reverse-Engineering/master/IMG_6823.jpg)

### Breadboard and Arduino
1. Attach the *Bread Board Power Supply Stick* onto the *Half-Breadboard*.
2. Attach the *H-Bridge* onto the *Mini Breadboard*.
3. Place the bread boards on top of the robot, sticky side of the breadboards down.
4. In the remaining space on top of the robot, place the *Arduino MEGA*
5. The end result will look like this
![](https://raw.githubusercontent.com/glph223/Lab-2-Soldering-and-Reverse-Engineering/master/IMG_6828.jpg)

### Wiring
All wiring was done following these charts
![](https://github.com/glph223/Lab-2-Soldering-and-Reverse-Engineering/blob/master/BAE305%20Lab%202%20Wiring%20Chart.png)
![](https://github.com/glph223/Lab-2-Soldering-and-Reverse-Engineering/blob/master/BAE305%20Lab%202%20Jumper%20Wire%20for%20Line%20Follower.png)

The robot will run like this at the end of the build
[Lab-2-Soldering-and-Reverse-Engineering/ips-60B59EBA-38B0-45B1-9D8C-DC3206C55A47.MP4](Lab-2-Soldering-and-Reverse-Engineering/ips-60B59EBA-38B0-45B1-9D8C-DC3206C55A47.MP4)

# Test Equipment
* Arduino Brain Code
* Computer 

# Test Procedures
The previously written code was uploaded to the *Arduino MEGA* and the robot was turned on.
In order to give adequate room for observation, the robot was allowed to run on the floor of the lab.

# Test Results
The Robot drove in a straight line.

# Discussion
As we didn't have the equipment to build our own robot, we had to disassemble a robot. During disassembly, some of the nubs that the chassis pieces clipped onto broke off, so our robot had minor structural issues. During initial test run, the *Bottom Chassis Plate* disconnected from one of the *Side Struts* and stopped the robot's motion. This was an easy fix.
Also, the robot we rebuilt was built with different parts. As we went through the lab, we noticed extra pieces and needed to request pieces we didn't have.
Despite the small setbacks such as these, our robot ran very well and I'm very proud of him uwu