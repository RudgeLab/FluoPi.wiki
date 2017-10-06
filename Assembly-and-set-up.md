Building the **FluoPi** does not require any special abilities; just access to a _3D printer_ and a _laser cutter_. Here we describe all the steps for assembling your own FluoPi device, acquiring images and performing some analysis of the resulting data.

## Construction and set up of FluoPi

1. [Clone the github repository](#cloning-the-repository) on your computer 
2. Buy all the materials and follow the instructions to [assemble the hardware](#assemble-the-hardware)
3. [Set up the Raspberry Pi and the camera](#set-up-raspberry-pi-and-camera)
4. [Test the LEDs](#fluopi-test)

After this, the equipment should be ready to take images (e.g. to see electrophoresis gels). You can find an example in the [[User guide]].

## <a name="cloning-the-repository"></a>1. Cloning the repository
Clone the repository from [github](https://github.com/SynBioUC/FluoPi) into your computer (or the RaspberryPi) by pressing the green button in the upper-right corner or using [git](https://git-scm.com/book/id/v2/Getting-Started-Installing-Git).

Hardware_control contain all the files to control the equipment (e.g. to run timelapses).

All the other files (_fluopi_ module, jupyter notebooks, etc) are not necessary to be on the Pi because the images are taken with the FluoPi. You can transfer the images to your computer or laptop to perform the analysis on it.


## <a name="assemble-the-hardware"></a>2. Hardware assembly
### Getting the materials and pieces
 * Get all the materials necessary to assemble the equipment, which are listed in the file [Assembly Instructions.pdf](https://github.com/SynBioUC/FluoPi/blob/master/Hardware_design_files/Assembly%20Instructions.pdf) (last page - “Bill of materials” table). As a reference, you can see the [cost breakdown for Chile](https://github.com/SynBioUC/FluoPi/blob/master/Cost_Breakdowm_Chile_Ref.xlsx)

 * Cut black, transparent, amber and blue acrylics using these files:  
   * Black Ac - 2 - 3mm - 800x500 mm.dxf 
   * Black Ac - 3mm - 800x500 mm.dxf 	
   * Transp Ac - 3mm - 300x300 mm.dxf
   * Amber Ac - 3mm - 300x300 mm.dxf 	
   * Blue Ac - 3mm - 300x300 mm.dxf 	

 * Cut diffuser paper (tracing paper) using the file:  
   * paper Diffuser - 300x300 mm.dxf
 	
 * Print the 3D pieces from the file _"Hardware_design_files\3D\Readytoprint\Fluopi - All 3D print parts.stl"_. This is a ready to print file.

 * Fabricate the PCB from files located at PCB folder and assemble/solder electronic components following steps from [docubricks](http://docubricks.com/viewer.jsp?id=701517893260717056)

### Assemble the device
Construct the device following assembly steps from [Assembly Instructions.pdf](https://github.com/SynBioUC/FluoPi/blob/master/Hardware_design_files/Assembly%20Instructions.pdf)  or follow step-by-step guidelines at [docubricks](http://docubricks.com/viewer.jsp?id=701517893260717056)

## <a name="set-up-raspberry-pi-and-camera"></a>3. Set the Raspberry Pi and camera

 * Get a raspberry pi  
   * If you didn't buy a SD card with _noobs_ operating system pre-installed, download and install it following the instructions [here](https://www.raspberrypi.org/documentation/installation/noobs.md)
 * Enable the camera  
   * turn on the raspberry pi by plugging it
   * go to init/interfaces/ and turn “Enable camera”
![Enable Rapberry camera](https://github.com/SynBioUC/FluoPi/blob/master/Images_wiki/cam_enable.jpg) 

 * Turn off the raspberry pi and connect the camera (always TURN OFF before you connect or disconnect the camera!) 
![proper camera connection](https://github.com/SynBioUC/FluoPi/blob/master/Images_wiki/camera_connection.jpg)
 * Perform a camera test:  
   open a terminal and write `raspistill -t 0`. This will start a preview.   
   To stop it you have to press `ctrl+c` in the keyboard.

### Using the camera
There are a lot of options to control the camera:

 * You can manage the camera directly in the command-line with  `raspistill`. [Here](https://www.raspberrypi.org/documentation/raspbian/applications/camera.md) is complete documentation of camera instructions and commands to set the image capture.

 * To use the camera on python scripts (e.g. timelapse programming) there is a [python interface library to manage the camera][python library]. We use that library to built our codes and you can develop your own codes based on the library too.

 * Also, there are special modules to control the camera. [Here](https://www.raspberrypi.org/magpi/issues/essentials_camera_v1/) is one of the most popular.

## <a name="fluopi-test"></a>4. Test the illumination system
As you have the hardware and software ready you should be able to manage the LEDs manually (i.e. with the switch) and digitally (i.e. with the code):

#### _Manual_
It simply consists of pressing the switch to turn on and off the LEDs. It is useful to perform camera tests or to take an isolated image. 
Never leave the LEDs on for long times because they heat the equipment, which apart of be non-eco-friendly, affects the biological samples and could be dangerous.
#### _Digital_
To use the code you have to turn the manual switch off. Then you have to proceed this way:
open a terminal and use `cd` to go to the folder where you have the ‘hardware control’ codes and execute them by writing in the terminal `python turnON.py` (LEDs should turn on) and `python turnOFF.py`

Note: Make sure you have the cables connected in the correct _pin_ (i.e. negative -black- cable on position 30  and positive -red- cable on position 29)
![GPIO RP3](https://github.com/SynBioUC/FluoPi/blob/master/Images_wiki/GPIO.png)

#### FluoPi control scripts
We also developed some simple code for hardware control and image acquisition which are in the repo [github](https://github.com/SynBioUC/FluoPi/tree/master/Hardware_control).

`turnON.py`  → turn ON the LEDs  
`turnOFF.py` → turn OFF the LEDs  
`timelapse.py` → perform timelapses image capture

To use them you have to copy the _Hardware_control_ files in your raspberry pi, here is and example screenshot of how it should looks:

![fluopi raspberry folder](https://github.com/SynBioUC/FluoPi/blob/master/Images_wiki/folder.jpg) 

Here is an screenshot of a typical taking image session in the FluoPi :

![typical fluopi session](https://github.com/SynBioUC/FluoPi/blob/master/Images_wiki/session.jpg)

**_troubleshooting_**:

 * When the camera is connected the raspberry doesn’t init: probably the camera is broken you need a new one. Make sure you are using the proper cable.
 * The preview doesn’t work: make sure camera is “Enable” on _interfaces_
 * Timelapse.py doesn’t work: make sure you have installed or actualized the [camera python library][python library]

[python library]: https://www.raspberrypi.org/documentation/usage/camera/python/README.md
