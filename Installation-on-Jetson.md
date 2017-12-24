**Note:** This tutorial and the install script is written for _**ARM-HF**_ co-processors but has only been tested on the
[_**Jetson TK1**_](http://www.nvidia.com/object/tegra-k1-processor.html). For 64-bit Linux based machines see: [PC Installation](https://github.com/FRCTeam3255/NURDVision/wiki/Installation-on-PC)

**Access to the internet is required - make sure the Jetson is connected to the internet via ethernet**

A separate PC is no longer required at this point as this work is done on the Jetson itself.
Alterantively this can be done via ssh (password ubuntu) by typing:
	
	ssh ubuntu@tegra-ubuntu.local

__Step 1__: Download install.sh to jetson and run it. Type: 
	
	wget https://github.com/FRCTeam3255/NURDVision/raw/master/install.sh; bash ./install.sh

(this may take a few hours)

__Step 2__: Once completed you can now download the latest code, compile and run it. Restart the terminal then type:

	nurdall

_Jetson NURDVision installation complete!_

**You can modify how the program runs (i.e. teamNumber, streamResolution, Target Filters, etc.) by editing the config.h file.**