First, verify that you have the minimum recommended tools.

## **PixHawk Firmware and Rover Parameters**
NOTE: This was done using Pop!_OS, a Linux distribution based on Ubuntu. Your experience will be different if you're using Windows or Mac.
 
-Install QGroundControl on your computer\
-Download the Source Code for ArduPilot's Rover-4.2.3 release (https://github.com/ArduPilot/ardupilot/releases/tag/Rover-4.2.3) \
-Compile it using these steps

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

-Open QGroundControl while connected to the internet\
-Click on the QGroundControl logo icon in the top left of the window and select "Vehicle Setup"\
-Navigate to the "Firmware" section and follow the steps it provides\ 
-When it presents the option to choose your version, choose a custom firmware version and upload the file you created\
-Download the parameters file from here: https://github.com/genexergy/maker_boat_basic/blob/main/20250530_mbb_working_firm_423.params \
-Navigate to the "Parameters" section of the vehicle setup options and choose the file you've just downloaded \
-Navigate to the safety section and disable all arming checks besides GPS lock

## **PixHawk Wiring**
-If this is your first build, BE GENTLE with cable connectors, as the JST connectors break easily if forced.\
-Do not connect the Power module to the Pixhawk yet – wait until the power distribution step\
-Find the telemetry radio cable and connect one end to the radio and the other to TELEM 2 on the Pixhawk\
-Use a 3-wire servo cable to connect the Pixhawk to the SBUS connector on the Taranis. The SBUS port is the 3-pin male with horizontal orientation on the bottom right. The ordering of the wires is signal, power, ground, so orient the cable with the black (ground) to the right.\
-The X8R receiver with a 3-wire servo cable plugged into the SBUS port.\
-Connect the other end of the RC receiver cable to the back of the Pixhawk and the RC IN\
-Plug a 3-wire servo cable into the RC IN pins on the Pixhawk. Take note of the order of the wires\
-The GPS and external compass module have two JST connectors. Plug the larger one into the port labeled ‘GPS’ and plug the smaller connector into the ‘I2C’ port on the Pixhawk.

## **X9 Binding and Switch Setup**

## **QGroundControl Radio Calibration and Switch Setup**

## **Junction Box Construction**

## **Thruster and ESC Setup**

## **Sonar Setup**

## **Power Distribution**

## **3D Printed Parts**
-https://github.com/genexergy/maker_boat_basic/blob/main/2x%20SUP_fin_mount.3mf \
-https://github.com/genexergy/maker_boat_basic/blob/main/2x%20fin_mount_top.3mf


## **Boogie Board Mounting**

## **Sensor Calibration**

## **Maiden Voyage**