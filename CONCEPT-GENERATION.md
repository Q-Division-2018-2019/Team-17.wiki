**2.1: Formulate the problem definition by listing objectives, constraints and functions.**


Problem definition:  Design an efficient beach cleaning bot which should work for longer time,should work in all environments and detect the trash on its own(sense, recognize and track) which should be moderate in pricing. The machine should work both on wet and dry sand. The size of the machine should not be more than (3x3x3) cubic.ft and weight should not exceed 10 Kg. The machine should identify trash upto 5 ft. The machine should not cost more than Rs 10000. The machine should notify with a beep sound once the bin is filled completely and after cleaning operations are over,it should level the sand surface.

**2.2: List the inputs, outputs of the system and represent black box model.**

  |INPUT|OUTPUT|
  |-----|------|
  |1. Sample Images of trash(Data)|1. Identifing the trash in image|
  |2. D.C. Battery(Energy)|2.Working of electrical & electronic components|

![black box](https://user-images.githubusercontent.com/46927161/52535655-0af99e00-2d77-11e9-86b4-c34f73ea96fd.jpg)

**2.3: List the functions of the system.**
* Detection of the Trash.
* Reaching towards the Trash.
* Cleaning of the Trash.
* Notifing once the strorage bin is filled.

![functional tree](https://user-images.githubusercontent.com/46927161/52535703-b9054800-2d77-11e9-93b1-17821d755f89.gif)

![functional tree](https://user-images.githubusercontent.com/46917837/52912129-19920900-32d3-11e9-82e3-f687c318114b.jpeg)

**2.3.2 Write the glass box representation of the system in terms of functional blocks (requirements in the system with respect to user actions)**

![function 1](https://user-images.githubusercontent.com/46927161/52535708-c02c5600-2d77-11e9-8a31-72750f4493ba.png)
![fun2 3](https://user-images.githubusercontent.com/46927161/52535714-c8849100-2d77-11e9-94e9-374a973ccee2.gif)
![fun4](https://user-images.githubusercontent.com/46927161/52535721-d20df900-2d77-11e9-92b4-47315441c6ec.jpg)

Morphological Chart :



|Function|Mean 1|Mean 2|Mean 3|Mean 4|
|-----|------|------|------|------|
|Sensing the Object|Proximity Sensors|Photoelectric Sensors|Segmentation and template matching|Pixel Sensor|
|Tracking|Image Processing toolbox|Computer vision toolbox|Open CV|Tensorflow using python|Ultrasonic Sensors|
|Movement of bot|Ball wheels |Mechanical Legs|Chain Drive| Steering Wheel Drive|
|Picking the trash|Robotic Arm|Sifter Mechanism|Raking Using Conveyors belt|Vacuum cleaning|
|storing it in bin|Robotic Arm|Lifting mechanisms|
|Bin filled notification|LED notification|Touch sensors|Buzzer notification|Bin wall with small holes at heights|
|Battery Notification|Analog Display|LCD Display|






