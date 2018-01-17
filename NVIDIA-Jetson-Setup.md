**Note:** These steps may be the same for other Jetson models but were written specifically for a 
[_**Jetson TK1**_](http://www.nvidia.com/object/tegra-k1-processor.html).

### What you will need:
- A NVIDIA Jetson (the TK1 model was used for this tutorial)
- Micro USB cable
- PC running UBUNTU 64 bit
- Router/switch on the same network as you UBUNTU PC
- 1 Ethernet cable
- Webcam (works best with an LED light ring)
- Provided 12v power supply

### Jetson initial setup and flashing:

__Step 1__: Plug micro usb cable into the jetson (small side into the port next to audio jacks, and the large side into your PC running UBUNTU).

__Step 2__: Plug in the Jetson into your router/switch via ethernet. Make sure your UBUNTU PC is connected to the same network (via ethernet or wifi) and the network is connected to the INTERNET

__Step 3__: Turn jetson into recovery mode by holding down the recovery button and pressing restart (if the jetson is on already) or power off (if the jetson is off)

__Step 4__: Open up console (terminal) on your LINUX computer

__Step 5__: Type lsusb into the ubuntu PC's console and check to make sure that there is a NVidia device plugged in

__Step 6__: Download flashJetson.run Type (and then click enter, password: ubuntu): 
	
	mkdir jetsonInstall; cd jetsonInstall; wget https://github.com/FRCTeam3255/NURDVision/raw/master/flashJetson.run; sudo bash ./flashJetson.run
	
![s6](flashJetsonSteps/Step-6.png)

__Step 7__: Continue through the user intuitive flashing process (this may take a few hours) selecting Jetson Tk1 where available (Detailed steps below).

![s7](flashJetsonSteps/Step-7.png)
![s8](flashJetsonSteps/Step-8.png)
![s9](flashJetsonSteps/Step-9.png)
![s10](flashJetsonSteps/Step-10.png)

> _**DO NOT INSTALL OPENCV OR ANY SAMPLES AT THIS POINT**_. 

![s11](flashJetsonSteps/Step-11.png)
![s12](flashJetsonSteps/Step-12.png)
(This may take a while)
![s13](flashJetsonSteps/Step-13.png)
![s14](flashJetsonSteps/Step-14.png)
![s15](flashJetsonSteps/Step-15.png)
![s16](flashJetsonSteps/Step-16.png)
(Determining IP may take a while as it is downloading and installing software on the Jetson)
![s17](flashJetsonSteps/Step-17.png)

It should say flash succesfull.

Note: If issues occur check that the jetson is connected to the same router as your computer and it is able to access the internet, then reboot your computer and try again.

You can now connect to the jetson via SSH from your UBUNTU PC (or Unix based OS) in the command line type:

`ssh ubuntu@tegra-ubuntu.local` **OR** `ssh ubuntu@tegra-ubuntu`

_Jetson intial setup complete!_

**For steps on installing NURDVision see: [NURDVision Jetson Installation](https://github.com/FRCTeam3255/NURDVision/wiki/Installation-on-Jetson)**