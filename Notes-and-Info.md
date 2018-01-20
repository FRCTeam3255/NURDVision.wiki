**When developing NURDVision, there was little documentation on using the NVIDIA Jetson TK1 for FRC vision co-processing. As such we made many of our own discoveries which we outline below with other additional info about the program in general.**

For any questions contact Mike at the SuperNURDs by leaving an issue report on our GitHub.

### Important notes:
- The Jetson TK1 requires **ARM-HF** libraries, therefore those are the libraries installed with the install script. For 64-bit Linux machines the install-pc script is to be used instead.

- We found that NetworkTables of an FRC Robot are hosted on the ip: 10.te.am.43 port 1735

- To disabled auto exposure on **Microsoft Live Cam** on a Linux device, run this command (included in runscript.sh) which sets exposures as dark as possible: `v4l2-ctl -c exposure_auto=01 -c exposure_absolute=01` 

### Configuration Details:
- You can modify how the program runs (i.e. teamNumber, streamResolution, Target Filters, etc.) by editing the config.h file.

- To make NURDVision communicate with a roboRIO other than FRC Team 3255's, edit config.h with either SSH or FTP and change `const int teamNumber = YOUR_TEAM_NUMBER;`

- The camera stream can be viewed over the network by connecting to `http://deviceIP:portNumber/stream.mjpg`. The portNumber is defined in the config file and defaults to `1180`

### Installation Details:

- Our install script sets NURDVision to run at startup and **disables desktop GUI** running on the jetson, which slows down vision processing speed if not disabled.

- NURDVision can be run on other devices (such as a Mac or Raspberry PI) but will require modifications of the install scripts and/or some manual installations of things. Dependancies needed for NURDVision are listed below.

### NURDVision Dependancies:
- [OpenCV Libraries](https://github.com/opencv/opencv)
- [WPI Utility](https://github.com/wpilibsuite/wpiutil)
- [WPI NetworkTables Protocol](https://github.com/wpilibsuite/ntcore)
- [WPI CameraServer Library](https://github.com/wpilibsuite/cscore)

### Custom command info:
Our install script adds a custom .bash_aliases file allowing you to use the custom commands below (requires terminal restart):

	nurdget 		downloads latest NURDVision from github
	nurdcompile		compliles NURDVision as runNURDVision
	nurdrun			runs runNURDVision
	nurdrun	-debug		runs runNURDVision with viewer (only works on PC)
	nurdrun	-local		runs runNURDVision with localhost set as IP for NetworkTables for debugging locally
		
	nurdshow		shows console for NURDVision
					when in console type "ctrl-a" then "d" to close console without quitting or "ctrl-q" to quit

	nurdall			runs nurdget, nurdcompile, and nurdrun -debug;

These commands can be run individually if needed (i.e. only nurdget and nurdall require an internet connection)

#### C++ Compiler arguments (nurdcompile)
	g++ NURDVision.cpp -std=c++11 -lopencv_calib3d -lopencv_core -lopencv_features2d -lopencv_flann -lopencv_highgui -lopencv_imgcodecs -lopencv_imgproc -lopencv_ml -lopencv_objdetect -lopencv_photo -lopencv_shape -lopencv_stitching -lopencv_superres -lopencv_video -lopencv_videoio -lopencv_videostab -lntcore -lwpiutil -lcscore -o runNURDVision