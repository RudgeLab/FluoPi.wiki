# Step-by-step user guide
Building the **FluoPi** does not require any special abilities; just access to a _3D printer_ and a _laser cutter_. Here we describe all the steps in assembling your own FluoPi device, acquiring images and performing some analysis of the resulting data.

## Construction and set up of FluoPi

1. [Clone the github repository](#cloning-the-repository) on your computer 
2. Buy all the materials and follow the instructions to [assemble the hardware](#assemble-the-hardware)
3. [Set up the Raspberry Pi and the camera](#set-up-raspberry-pi-and-camera)
4. [Test the LEDs](#fluopi-test)

After this, the equipment should be ready to take images (e.g. to see electrophoresis gels). You can find an example in [image acquisition](#image-acquisition).

## Performing a timelapse experiment

We also developed genetic resources to perform experiments and python code to manage and analyze the data (e.g. timelapse of growing colonies):

1. [Perform experiment](#performing-experimentation) with the described biological material or with your own resources.  
  * [Image acquisition](#image-acquisition)
  * [Move images](#move-images) 
2. [Set the Jupiter notebook and fluopi module](#set-the-jupiter-notebook-and-fluopi-module)
3. [Perform analysis](#analysing-the-data)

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
   *paper Diffuser - 300x300 mm.dxf
 	
 * Print the 3D pieces from the file _"Hardware_design_files\3D\Readytoprint\Fluopi - All 3D print parts.stl"_. This is a ready to print file.

 * Fabricate the PCB from files located at PCB folder and assemble/solder electronic components following steps from [docubricks](http://docubricks.com/viewer.jsp?id=701517893260717056)

### Assemble the device
Construct the device following assembly steps from [Assembly Instructions.pdf](https://github.com/SynBioUC/FluoPi/blob/master/Hardware_design_files/Assembly%20Instructions.pdf)  or follow step-by-step guidelines at [docubricks](http://docubricks.com/viewer.jsp?id=701517893260717056)

## <a name="set-raspberry-pi-and-camera"></a>3. Set the Raspberry Pi and camera

 * Get a raspberry pi  
   * If you didn't buy a SD card with _noobs_ operating system pre-installed, download and install it following the instructions [here](https://www.raspberrypi.org/documentation/installation/noobs.md)
 * Enable the camera  
   * turn on the raspberry pi by plugging it
   * go to init/interfaces/ and turn “Enable camera” ![Enable raspberry camera](https://github.com/SynBioUC/FluoPi/blob/master/Images_wiki/cam_enable.tif)

 * Turn off the raspberry pi and connect the camera (always TURN OFF before you connect or disconnect the camera!) 
![proper camera connection](https://github.com/SynBioUC/FluoPi/blob/master/Images_wiki/camera_connection.jpg)
 * Perform a camera test:  
   open a terminal and write `raspistill -t 0`. This will start a preview. To stop it you have to press `ctrl+c` in the keyboard.

### Using the camera
There are a lot of options to control the camera:

 * You can manage the camera directly in the command-line with  `raspistill`. [Here](https://www.raspberrypi.org/documentation/raspbian/applications/camera.md) is complete documentation of camera instructions and commands to set the image capture.

 * To use the camera on python scripts (e.g. timelapse programming) there is a [python interface library to manage the camera][python library]. We use that library to built our codes and you can develop your own codes based on the library too.

 * Also, there are special modules to control the camera. [Here](https://www.raspberrypi.org/magpi/issues/essentials_camera_v1/) is one of the most popular.

### FluoPi control scripts
We also developed some simple code for hardware control and image acquisition which are in the repo [github](https://github.com/SynBioUC/FluoPi/tree/master/Hardware_control).
`turnON.py`  → turn ON the LEDs  
`turnOFF.py` → turn OFF the LEDs  
`timelapse.py` → perform timelapses image capture


**_troubleshooting_**:

 * When the camera is connected the raspberry doesn’t init: probably the camera is broken you need a new one. Make sure you are using the proper cable.
 * The preview doesn’t work: make sure camera is “Enable” on _interfaces_
 * Timelapse.py doesn’t work: make sure you have installed or actualized the [camera python library][python library]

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

## <a name="performing-experimentation"></a>5. Performing experiments and data acquisition

### Experimentation
* #### Available biological resources  
Get plasmids from Addgene and prepare samples following any of our protocols from: 
  * dx.doi.org/10.17504/protocols.io.jsfcnbn
  * dx.doi.org/10.17504/protocols.io.jsecnbe
  * dx.doi.org/10.17504/protocols.io.jsucnew

* #### Custom experimentation  
 Of course, you can use your own experimental resources and protocols.

* #### Sample data  
  Finally, you can use image examples from  [OSF](https://osf.io/dy6p2/). This is especially useful to perform tests, figure out what to expect from experimentation and teach.

### Image acquisition
#### simple images
To take images you should follow these steps:  
 * make sure you have all the parts connected (camera cable, led control cable, HDMI cable to a screen, and power supply inputs)
 * turn on the raspberry pi
 * put the sample over the transilluminator
 * turn the LEDs on (digitally)
 * start a preview (type on the command-prompt: raspistill -t 0)
 * set the desired height of the camera with the knob (loose a bit the knob -> move the camera  → tighten the knob) 
 * Set the focus with the camera wheel
![setting_focus](https://github.com/SynBioUC/FluoPi/blob/master/Images_wiki/setting_focus.jpg)
 * stop the preview with `ctrl+c`
 * try different camera settings until you agree (e.g. raspistill -t 0 -awbg 1,1 -ISO 200 -ss 50000). See [camera settings](https://www.raspberrypi.org/documentation/raspbian/applications/camera.md) for full documentation.
 * to capture images include the -o command (e.g.  raspistill -awbg 1,1 -ISO 200 -ss 50000 -o image_name.tif)

#### timelapse
 * Make sure you have installed/up to date the [camera python library][python library]
 * Find proper camera settings following the previous procedure. It’s recommended perform this task with a _sample of calibration_ (e.g. a previously grown plate with colonies of a strain expressing GFP if you want to run a timelapse of this bacterias). You should provide a fixed values at least to the ISO, the white balance (-awbg) and the exposure time(-ss) to have consistency in the obtained data.
 * Open timelapse.py file and type the defined values in the proper spaces and save the changes.
create a folder to store the images
 * Execute the script by writing in the command prompt `python timelapse.py arg1 arg2 arg3 arg4` where `arg1 = folder name`, `arg2 = images prefix name`, `arg3 = time step size`,`arg4 = number of time steps`
 * check in the folder explorer if the images are being properly saved.

### Move images
 * You can get the images using a USB storage device, but it is not recommended to connect and disconnect devices on the Raspberry Pi USB ports meanwhile you are running a timelapse (it can generate undesired movement on your experiment).

 * To remote/inline data transfer it is possible to move the files through a wifi connection by establishing a _ssh_ connection or using softwares such as [team viewer](https://pages.teamviewer.com/published/raspberrypi/)

## <a name="set-the-jupiter-notebook-and-fluopi-module"></a>6. Set the Jupiter notebook and _fluopi_ module

### Tutorial and examples: 
There is a lot of material on how to use the jupyter notebook, here is a [github guide](https://github.com/jupyter/jupyter/wiki/A-gallery-of-interesting-Jupyter-Notebooks#programming-and-computer-science)

####  1- Installing _Jupyter_
Option 1: Direct _Jupyter_ installation  
 Install jupyter from <http://jupyter.org/install.html>

Option 2: install anaconda (or miniconda)  
 Install Anaconda from <https://docs.anaconda.com/anaconda/install/>

#### 2-  Install the _fluopi_ package
You can see a complete guide about [package installation](https://packaging.python.org/tutorials/installing-packages/)
but if you have _pip_ installation available, you should be capable to do it by simple open a terminal and type: `pip install ‘fluopi’`

### 3- Execute Jupyter Notebook
_windows_  
* open a terminal (init/execute/cmd)
* in the terminal go to the path where the notebooks were downloaded, then execute the _jupyter_ by just typing in the terminal: `jupyter notebook`
![executing jupyter](https://github.com/SynBioUC/FluoPi/blob/master/Images_wiki/execute_jupyter.png)

The _Jupyter_ should be open in a new tab of your default explorer system, here you can go through the folders and open the notebooks by a simple click on them.
![jupyter explorer](https://github.com/SynBioUC/FluoPi/blob/master/Images_wiki/open_notebooks.png)

## <a name="analysing-the-data"></a>7. Analysing the data

### Explore the data and the fluopi module
We encourage you to use the jupyter notebooks to explore the _fluopi_ module functions and to figure out how to analyze the data. Jupyter notebooks are especially useful to explore parameters values required by the functions or the data to be used.

There are proper _docstring_ documentation **put link** of the _fluopi_ module, where you can see the whole list of functions and read about them. Also, you can see specific function documentation directly with the _help_ in a python terminal or jupyter notebook.

 **e.g.**
```python
from fluopi import analysis as flua
?flua.get_im_data
```
### Make analysis scripts
Once you have defined some desired analysis it is recommended to write specific scripts to perform them at once. This approach consumes fewer computer resources and could let you analyze different sets of data in a faster way. There is a lot of python text editors - such as [spyder](https://pythonhosted.org/spyder/) - which can be useful to write scripts.

[python library]: https://www.raspberrypi.org/documentation/usage/camera/python/README.md