## How to set up the NVIDIA Jetson

**Note:** These steps may be the same for other Jetson models but were written specifically for a 
[_**Jetson TK1**_](http://www.nvidia.com/object/tegra-k1-processor.html).

What you will need: a Jetson, the provided Micro USB cable, a PC running UBUNTU 64 bit, a monitor or TV, ethernet access to same network as your UBUNTU PC, a mouse and keyboard with a USB hub, a webcam(works best with an LED ring), and the provided 12v power supply

### Jetson initial setup and flashing:

__Step 1__: Plug micro usb cable into the jetson (small side into the port next to audio jacks, and the large side into your PC running UBUNTU).

__Step 2__: Plug in TV, webcam, ethernet and Mouse/Keyboard to jetson

__Step 3__: Turn jetson into recovery mode by holding down the recovery button and pressing restart (if the jetson is on already) or power off (if the jetson is off)

__Step 4__: Open up console (terminal) on your LINUX computer

__Step 5__: Type lsusb into the ubuntu PC's console and check to make sure that there is a NVidia device plugged in

__Step 6__: Download flashJetson.run Type (and then click enter, password: ubuntu): 
	
	mkdir jetsonInstall; cd jetsonInstall; wget https://github.com/FRCTeam3255/NURDVision/raw/master/flashJetson.run; bash ./flashJetson.run
	
![s6](https://github.com/FRCTeam3255/NURDVision/blob/master/flashJetsonSteps/Step-6.png)

__Step 7__: Continue through the user intuitive flashing process (this may take a few hours) selecting Jetson Tk1 where available (Detailed steps below).

![s7](https://github.com/FRCTeam3255/NURDVision/blob/master/flashJetsonSteps/Step-7.png)
![s8](https://github.com/FRCTeam3255/NURDVision/blob/master/flashJetsonSteps/Step-8.png)
![s9](https://github.com/FRCTeam3255/NURDVision/blob/master/flashJetsonSteps/Step-9.png)
![s10](https://github.com/FRCTeam3255/NURDVision/blob/master/flashJetsonSteps/Step-10.png)

> _**DO NOT INSTALL OPENCV OR ANY SAMPLES AT THIS POINT**_. 

![s11](https://github.com/FRCTeam3255/NURDVision/blob/master/flashJetsonSteps/Step-11.png)
![s12](https://github.com/FRCTeam3255/NURDVision/blob/master/flashJetsonSteps/Step-12.png)
(This may take a while)
![s13](https://github.com/FRCTeam3255/NURDVision/blob/master/flashJetsonSteps/Step-13.png)
![s14](https://github.com/FRCTeam3255/NURDVision/blob/master/flashJetsonSteps/Step-14.png)
![s15](https://github.com/FRCTeam3255/NURDVision/blob/master/flashJetsonSteps/Step-15.png)
![s16](https://github.com/FRCTeam3255/NURDVision/blob/master/flashJetsonSteps/Step-16.png)
![s17](https://github.com/FRCTeam3255/NURDVision/blob/master/flashJetsonSteps/Step-17.png)

It should say flash succesfull.

~~You may be asked to enter an ip address. On the jetson type: `ifconfig` then type result inte addr: (example 192.168.0.0) into the prompt on your LINUX computer. Click continue.~~

_Jetson intial setup complete!_