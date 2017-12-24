# NURDVision
**[Jetson Setup](https://github.com/FRCTeam3255/NURDVision/wiki/NVIDIA-Jetson-Setup) | 
[Jetson Installation](https://github.com/FRCTeam3255/NURDVision/wiki/Installation-on-Jetson) | 
[PC Installation](https://github.com/FRCTeam3255/NURDVision/wiki/Installation-on-PC) | 
[Notes and Info](https://github.com/FRCTeam3255/NURDVision/wiki/Notes-and-Info) | 
[FRC Robot Implementation](https://github.com/FRCTeam3255/NURDVisionRobot)**

## SuperNURDs implementation of vision co-processing

**This code was primarily developed for use on a [NVIDIA Jetson TK1](http://www.nvidia.com/object/tegra-k1-processor.html) connected over a network to a [FIRST Robotics Competition](https://www.firstinspires.org/robotics/frc) Robot.**

Using the [OpenCV Libraries](https://github.com/opencv/opencv), NURDVision takes the stream of a camera and filters the image to display two targets match the parameters set in the user config file. Bounding boxes are then drawn over the image enabling the program to track and process the targets' position, angle, and amount of offset from center.

NURDVision uses [WPI Utility](https://github.com/wpilibsuite/wpiutil) and the [WPI NetworkTables Protocol](https://github.com/wpilibsuite/ntcore) to make found targets' position, angle, and offset viewable over a network in the form of a NetworkTable that can be read by any device using the NetworkTable protocol.

By using the [WPI CameraServer Library](https://github.com/wpilibsuite/cscore), either the processed or raw camera image streams (only one is viewable at a time and can be toggled) can be viewed over the network by connecting to 
`http://deviceIP:portNumber/stream.mjpg`. The `portNumber` is defined in the config file and defaults to `1180`

***

**NOTE:** This is the runnable program and setup of NURDVision, to see a simple implementation example on an FRC Robot visit: [NURDVisionRobot GitHub](https://github.com/FRCTeam3255/NURDVisionRobot)

Major resource used - [SMblyRequired](https://github.com/SMblyRequired/Computer-Vision-2017)