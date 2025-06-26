First, verify that you have the minimum recommended tools.

# **PixHawk Firmware and Rover Parameters**
NOTE: This was done using Pop!_OS, a Linux distribution based on Ubuntu. Your experience will be different if you're using Windows or Mac.
 
* Install QGroundControl on your computer
* Download the Source Code for ArduPilot's Rover-4.2.3 release (https://github.com/ArduPilot/ardupilot/releases/tag/Rover-4.2.3) 
* Compile it using these steps

---needs review and editing---
```git submodule update --init --recursive
  434  ./waf configure --board px4-v2
  435  ./waf rover
  436  build/px4-v2/bin/ardurover.apj
  437  git clone --recursive https://github.com/ArduPilot/ardupilot.git
  438  gpg --verify waf-2.1.5.tar.bz2.asc
  439  ,/waf/urils/verify-sig.py waf-2.1.5
  440  ./waf/urils/verify-sig.py waf-2.1.5
  441  git clone https://github.com/ArduPilot/ardupilot.git
  442  rm -rf ardupilot/
  443  git clone https://github.com/ArduPilot/ardupilot.git
  444  cd ardupilot
  445  git submodule update --init --recursive
  446  git checkout 2172cfb
  447  git submodule update --init --recursive
  448  ./waf configure --board Pixhawk 4
  449  ./waf configure --board Pixhawk4
  450  Tools/environment_install/install-prereqs-ubuntu.sh 
  451  ./waf configure --board Pixhawk4
  452  exit
  453  cd ardupilot/
  454  ./waf configure --board Pixhawk4
  455  sudo apt install python
  456  sudo apt install python-is-python3
  457  ./waf configure --board Pixhawk4
  458  exit
  459  cd ardupilot/
  460  ./waf configure --board Pixhawk4
  461  sudo apt install gcc-arm-none-eabi
  462  ./waf configure --board Pixhawk4
  463  ./waf rover
  464  python -m pip install empy
  465  pip uninstall em
  466  pip install empy
  467  sudo apt install python3-pip
  468  ./waf rover
  469  python -m pip install empy
  470  ./waf rover
  471  python -m pip install pexpect
  472  ./waf rover
  473  python -m pip install -U future
  474  ./waf rover
  475  ./waf --targets bin/ardurover --upload
  476  python -m pip install -U serial
  477  ./waf --targets bin/ardurover --upload
  478  python -m pip install -U Serial
  479  ./waf --targets bin/ardurover --upload
  480  pip3 uninstall serialization
  481  pip3 uninstall serial
  482  pip3 install pyserial
  483  ./waf --targets bin/ardurover --upload
  484  ./waf configure --board fmuv3 
  485  ./waf rover
  486  ./waf --targets bin/ardurover --upload
```
---end of review---

* Open QGroundControl while connected to the internet
* Click on the QGroundControl logo icon in the top left of the window and select "Vehicle Setup"
* Navigate to the "Firmware" section and follow the steps it provides 
* When it presents the option to choose your version, choose a custom firmware version and upload the file you created
* Download the parameters file from here: https://github.com/genexergy/maker_boat_basic/blob/main/20250530_mbb_working_firm_423.params 
* Navigate to the "Parameters" section of the vehicle setup options and choose the file you've just downloaded 
* Navigate to the safety section and disable all arming checks besides GPS lock

# **PixHawk Wiring**
* If this is your first build, BE GENTLE with cable connectors, as the JST connectors break easily if forced.
* Do not connect the Power module to the Pixhawk yet – wait until the power distribution step
* Find the telemetry radio cable and connect one end to the radio and the other to TELEM 2 on the Pixhawk
* Use a 3-wire servo cable to connect the Pixhawk to the SBUS connector on the Taranis. The SBUS port is the 3-pin male with horizontal orientation on the bottom right. The ordering of the wires is signal, power, ground, so orient the cable with the black (ground) to the right.
* The X8R receiver with a 3-wire servo cable plugged into the SBUS port.
* Connect the other end of the RC receiver cable to the back of the Pixhawk and the RC IN
* Plug a 3-wire servo cable into the RC IN pins on the Pixhawk. Take note of the order of the wires
* The GPS and external compass module have two JST connectors. Plug the larger one into the port labeled ‘GPS’ and plug the smaller connector into the ‘I2C’ port on the Pixhawk.

# **X9 Binding and Switch Setup**
* Charge the batteries
* Then, we will bind the transmitter and the receiver. You can also watch this [video](https://www.youtube.com/watch?v=1HOSKQUbbZw) to see the binding procedure.
* Flip the transmitter over and open the battery compartment. You might need to use a small screwdriver to gently lift the tab on the cover
* Check the polarity labels. Some of these units shipped with mislabeled polarity indicators in the battery compartment. Ensure that the positive ‘+’ indicator is on the same side as the red battery wire
* Insert both batteries, close the battery compartment and flip the transmitter back over
* Press the power button or flip the switch located in between both sticks to turn it on. If the transmitter does not power on, check the TX battery voltage (make sure they’re fully charged) and double-check polarity. If they are fully charged and the polarity is correct, remove the batteries and check the positive ends. If they are flat (not domed), use a small screwdriver to gently bend the positive ends slightly upwards to ensure a physical connection between both batteries
* After the transmitter is powered on, you may see a switch, throttle, and/or failsafe warning. These can be ignored for now. If any warnings appear, hit any button to close them and then you should see the main screen with the current model (MODEL 01) indicated, as well as the battery voltage.

* Press and hold the power button until the Taranis turns on

## Bind the Taranis with the X8R Reciever

* Press the ‘Menu’ button once
* With ‘MODEL01’ selected, press the ‘Page’ button once
* Use the scroll wheel to scroll down to ‘Mode’
* Push down on the scroll wheel to change the mode, and scroll until you have selected ‘ACCST D16’. With ‘ACCST D16’ selected, push down once on the scroll wheel to select this option
* Scroll down to ‘RxNum’ and push down on the scroll wheel once. Leave the RxNum set to 01 and scroll over to ‘Bnd’. Push down on the scroll wheel once
* After you select ‘Bnd’ a window with different channel options will open. Select ‘Ch1-8 Telem OFF’
* The transmitter should start chirping

## Putting the X9D into Bind Mode

* Use a small screwdriver to push down on the failsafe button on the X8R receiver while connecting a 4S LiPo to the Power module. This will put the receiver into bind mode
* Use a small screwdriver to push down the failsafe button the X8R while applying power.
* Once the transmitter and receiver are bound the LED on the X8R will flash red and green
* Press down on the scroll wheel once to take the transmitter out of bind mode (and to end the chirping)
* Disconnect the battery
* Reconnect the battery and the LED on the X8R should now flash solid green to indicate that it is bound to a transmitter

## FrSky X9D Switch Setup
The X9 Lite has 5 switches and 1 knob dial in addition to the 2 gimbal sticks. The switch names and their positions are shown on the display after the transmitter is turned on. FrSky names the switches ‘S’ followed by a letter A-E and their locations on the transmitter are indicated in the first image in this post. The switches on the FrSky X9 Lite need to be set up so that they are active on the radio and read by QGC and can be used to change vehicle operation modes (manual, loiter, auto), arm/disarm the vehicle, start/stop a camera, move a gimbal, etc.

* Power on your transmitter
* In the main menu on the transmitter hit the ‘Menu’ button once to enter the first page for your model
* Press the ‘Page’ button until you reach the 5th page ‘INPUTS’
* Do not modify the first 4 entries, which should read Thr, Ail, Ele, Rud
* Use the scroll wheel to scroll down to ‘I05’ and press the scroll wheel once
* Scroll down to ‘Source’ and press the scroll wheel once. The highlighted text should start flashing
* Flip switch ‘SA’ up and down. The text should now flash ‘SA’. Press the scroll wheel once to select it as the source for Channel 5
* Scroll up to ‘Name’ and press the scroll wheel once. Use the scroll wheel to spell out ‘mode’
* Press ‘Exit’ until you return to the ‘INPUTS’ page
* Scroll down to ‘I06’ and press the scroll wheel once
* Scroll down to ‘Source’ and press the scroll wheel once. The highlighted text should start flashing
* Flip switch ‘SD’ up and down. The text should now flash ‘SD’. Press the scroll wheel once to select it as the source for Channel 6
* Scroll up to ‘Name’ and press the scroll wheel once. Use the scroll wheel to spell out ‘arm’
* Press ‘Exit’ until you return to the ‘INPUTS’ page
* Press the ‘Page’ button once to reach the 6th page ‘MIXER’. Note that the following steps on the ‘MIXER’ page are very similar to those just executed on the ‘INPUTS’ page
* Do not modify the first 4 entries, which should read Thr, Ail, Ele, Rud
* Scroll down to CH5 and press the scroll wheel once
* In the MIXER page for CH5, scroll down to ‘Source’ and press the scroll wheel once. The highlighted text should start flashing
* Flip switch ‘SA’ up and down. The text should now flash ‘SA’. Press the scroll wheel once to select it as the source for Channel 5
* Scroll up to ‘Name’ and press the scroll wheel once. Use the scroll wheel to spell out ‘mode’
* Press ‘Exit’ when finished
* Scroll down to ‘CH6’ and press the scroll wheel once
* Scroll down to ‘Source’ and press the scroll wheel once. The highlighted text should start flashing
* Flip switch ‘SD’ up and down. The text should now flash ‘SD’. Press the scroll wheel once to select it as the source for Channel 6
* Scroll up to ‘Name’ and press the scroll wheel once. Use the scroll wheel to spell out ‘arm’ and press ‘Exit’ when finished
* Press ‘Exit’ until you return to the main display screen
Two switches, SA and SD, should be setup on the X9 Lite and can be configured in QGroundControl to change the navigation mode and to arm/disarm the vehicle. Now, proceed to radio setup in QGC.

# **QGroundControl Radio Calibration and Switch Setup**
This post covers QGroundControl [radio setup](https://docs.qgroundcontrol.com/en/SetupView/Radio.html) and calibration. In QGroundControl the RC transmitter is referred to as a radio. After calibrating your radio, you will set your ‘flight’ modes, and setup an arm/disarm switch on your transmitter.

If your receiver and transmitter are bound and you have set up the switches on your transmitter then proceed with the steps below.

## Flight Mode
* Power on your transmitter and the Pixhawk, plug a telemetry radio into a USB port on your computer, and open QGC
* Click on the Gears icon
* Click on ‘Radio’
* Move switches SA and SD and watch the Channel Monitor. You should see the sliders move for channels 5 and 6
* Calibrate the radio by clicking the ‘Calibrate’ button and follow the instructions on the screen
* Click on ‘Flight Modes’ and in the ‘Flight mode channel’ drop down menu select ‘Channel 5’
* Set ‘Flight Mode 1’ to Manual. This corresponds to the upward position of Channel 5 (switch SA)
* Leave Flight Modes 2 and 3 alone
* Set ‘Flight Mode 4’ to ‘Loiter.’ This corresponds to the midpoint position of Channel 5 (switch SA)
* Set ‘Flight Mode 6’ to ‘Auto.’ This corresponds to the downward position of Channel 5 (switch SA)
* Toggle Channel 5 between its different positions and you should hear audible announcements when the flight mode changes, or pre-arm check warnings

## Arm Switch
****You can skip this step if you downloaded the parameters as outlined in the earlier section [PixHawk Firmware and Rover Parameters](https://github.com/genexergy/maker_boat_basic/wiki/Assembly#pixhawk-firmware-and-rover-parameters).****
* To use Channel 6 (switch SD) to arm/disarm the vehicle, click on ‘Parameters’ at the bottom of the screen In the Search box, type ‘RC6_’ and all the options for RC channel 6 will appear below
* Click on ‘RC6_OPTION’, enter 41, and click ‘Save’
* Toggle Channel 6 (switch SD) on the transmitter and you should hear two tones and a warning that pre-arm calibrations need to be performed. These warnings indicate that you tried to arm the vehicle, but the sensors are not calibrated

After you have finished with QGroundControl [radio setup](https://docs.qgroundcontrol.com/en/SetupView/Radio.html) and calibration, proceed to Junction Box Construction.

# **Junction Box Construction**
The junction box construction steps outlined below will make sure that all your electronics stay safe and dry. Place the Pixhawk, GPS/Compass module, telemetry radio, and RC receiver towards the front and the battery and terminal strip towards the back. The ESCs are positioned under the Pixhawk. If this is your first build, make sure you use a plastic or PVC waterproof box that is easy to open and close.

* Use a step bit to drill holes for the IP68 M16 cable glands
* Cut a piece of craft plywood to fit into the bottom of the junction box. All the electrical components will be mounted to this base
* Cut a 10 cm x 15 cm piece of plywood
* Place the 10 cm x 15 cm section of plywood over the base near the front of the junction box
* Use bolts (in this case M5 x 50 mm) and nuts as cheap standoffs (already in my parts box) or purchase M5 stand-offs
* Drill 4 holes through the 10 cm x 15 cm section of plywood and the base section of plywood
* Attach the Pixhawk, with the arrow pointing towards the front of the junction box, to the 10 cm x 15 cm piece of plywood using double-sided tape or velcro strips on each corner
* Assemble the GPS mast that shipped with the Radiolink GPS and Compass module
* Use double-sided tape to attach the GPS to the top of the mast
* Place the mast, with GPS attached, inside the junction box. If it does not fit with the lid on, remove the top part of the mast and trim the shaft until it fits
* Mark the bottom of the GPS mast on the plywood and drill holes. Use the bolts that shipped with the GPS mast to secure it to the base section of plywood at the bottom of the junction box
* Secure the FrSky X8R and the SiK telemetry radio using double sided tape or zip ties
* Tape the FrSky X8R receiver wires to the side of the junction box

When you're finished with junction box construction, you can proceed to the setup of your M200 motors and ESCs.
# **Motor and ESC Setup**
## Caution
The M200 motors are water-cooled so do not run them in air for more than a second or two. These are powerful motors so don’t stick your fingers anywhere near them when they’re connected to a power source.

Carefully solder the female MT60 connectors to the ends of the motor cables so they are capable of connecting with the ESCs.

## Thruster Rotation
Here we will set up the M200s so that they rotate in opposite directions. The right M200 should rotate clockwise and the left M00 should rotate counterclockwise.
* Follow these [instructions](https://bluerobotics.com/learn/changing-a-propeller/) from Blue Robotics to change the propeller.
*Mount each M200 to its mount by slotting it in and using an Allen wrench/hexdriver to secure it with 10mm M3 bolts placed in the deep holes from the front of the mount. 

# **Sonar Setup**

# **Power Distribution**
The Radiolink Pixhawk ships with a power module that we will modify. We will also setup the terminal strip to power both ESCs and motors from the battery. You should be able to find a terminal strip at your local hardware store and find crimp connectors, spade or ring, that fit your terminal strip. Make sure that your terminal strip and crimp connectors can handle 25 A.

The power module connects to the 4S LiPo and the second XT60 connector usually connects to a power distribution board (PDB) when it is used for a multirotor. The Power Module provides power to the Pixhawk, as well as current and voltage measurements that will be shown in QGroundControl. We will modify the Power Module to connect it to a terminal strip. To do this, cut off the male XT60 connector, as shown in the image below.

---image goes here---

* Strip off enough insulation to attach spade or ring connectors
* Create two jumper wires 	6 one for the positive and one for the negative voltage inputs
* Attach the inputs from the power module and the corresponding jumper cables to the middle of the screw terminal
* Secure the other ends of each jumpers to the screws on either side of the power module

## Polarity Test
* Before you connect the ESCs to the terminal strip and the JST connector on the Power Module to the Pixhawk, let’s check the polarity of the terminal strip
* Plug a 4S LiPo into the XT60 connector on the Power Module
* Use a voltmeter to check the voltage and the polarity on the terminal strip
* If the jumpers are wired correctly the outputs on the opposite side of the terminal strip should show a voltage between 14.8 to 16.8V
* Double and triple-check polarity!

##Connect ESCs and Pixhawk
* Connect the positive and negative wires from the ESCs to the other side of the terminal strip.
* Plug the JST connector on the power module into the POWER input on the Pixhawk.
* Secure the terminal strip to the plywood base plate in the junction box

Next, you can mount everything to the boogie board.

# **3D Printed Parts**
-https://github.com/genexergy/maker_boat_basic/blob/main/2x%20SUP_fin_mount.3mf \
-https://github.com/genexergy/maker_boat_basic/blob/main/2x%20fin_mount_top.3mf


# **Boogie Board Mounting**

# **Sensor Calibration**

# **Maiden Voyage**