## Solving USB issues

### USB troubles on Linda (UOL)
**UPDATE 19/07/2013** We (UOL) have *not* been able to resolve all the issues with the Asus Xtion with USB id `1s27:0601` that is mounted on the robot. OpenNI dies in many different ways (we have seen transmission just stopping, kernel panics, and just USB not being able to detect the device anymore) with that device as soon as we started transmitting through several topics. Just depth or just rgb is all fine. But as soon as we try to stream data in parallel it dies. This only happens on the robot. Our desktop machines work nicely with that type of device. We also have tried different USB ports and hubs. No avail. So, finally, we swapped the original Asus for one with id `1s27:0600` which doesn't require the BULK transport (see item below) and works much more reliably on our robot.


### Some general things we tried (UOL)
* the ASUS Xtion version with USB id `1s27:0601` will not be recongised out of the box. Check out [here](https://github.com/strands-project/vision#troubleshooting) or [here](http://answers.ros.org/question/61211/problem-with-xtion-pro-live-and-openni_camera/) for the correct solution.
* In the setup deployed by MetraLabs, the ASUS Xtion is connected to the same USB bus as the CAN bus, it seems. That caused bandwidth problems (at least for Linda@UOL). The solution was two-fold
  * reinstall with 64bit version (see [[Setup#installing-64bit]])
  * plug the ASUS into a USB 3.0 socket (blue one), but first disable USB 3.0 support in BIOS. By this, that port is a USB 2.0 port but on its own bus, making both Kinect and CAN bus co-exist peacefully.
* If you experience issues with any USB devices, either reboot or reset the bus using the tool provided [here](https://github.com/strands-project/strands_utils/tree/master/usbreset)

## installing 64bit
Here's what we did on Linda@UOL:

1. in the running (32bit) system, save the list of the currently installed debian packages (you don't want to manually install everything again!), run `dpkg --get-selections > installed.txt` and keep that file `installed.txt` somewhere safe (i.e. *not* on the robot)
1. plug in a USB boot device with Ubuntu 12.04LTS 64bit
1. reboot the machine, enter the BIOS by pressing F2 when prompted
1. in the BIOS change the boot order to boot from USB Flash (this is a good moment to also deactivate USB 3.0 in the BIOS, see [[Setup#solving-usb-issues]]
1. Boot from USB device and choose "try ubuntu"
1. Run `sudo gparted` in a terminal
1. repartition your disk, we recommend to keep all old system partitions, but simply shrink `sda3` by about 20Gb to make room for a another new partition `sda4` for the 64bit system. 
1. after repartitioning, click "Install" on the desktop
1. choose "something else" when it comes to the question about the hard drive space allocation
1. We recommend the following settings
   * sda1: that's your old 32bit system. Choose ext4 as fs type and `/opt/oldsystem` as mount point. Do not format!
   * sda2: is the swap partition. No need to do anything
   * sda3: that's the `/localhome` partition in your old system. Make it also your new home to keep all the user data.  Choose ext4 as fs type and `/localhome` as mount point. Do not format!
   * sda4: your new system partition. Format as ext4 and choose `/` as mountpoint
1. create whatever user you like, the will be overwritten later on anyway.
1. install, and after reboot login, as the new user.
1. you should see `/opt/oldsystem`, 
    1. **be careful with this step! Check what you are doing!** copy the old user authentication, e.g. `sudo cp -a  /opt/oldsystem/etc/passwd /opt/oldsystem/etc/group /opt/oldsystem/etc/shadow /etc`
    1. you may want to copy other files, like the `/opt/SCITOS` dir and the license files
    1. Later on, you can copy other files from here, to.
1. reboot and login as one of the original users you had previously.
1. install synaptic `sudo apt-get install synaptic`
1. run `sudo synaptic` and select "load markings" from the `installed.txt` you saved earlier.
1. Read the MIRA install documents and follow the instructions to configure and install 
    1. CAN bus
    1. touch calibration
    1. MIRA 
    1. and then MIRA-commercial (we only need SCITOS from the MIRA-commercial package, it will install other things needed)
1. now follow the instructions in https://github.com/strands-project/strands_systems/blob/master/README.md to install the rest of the STRANDS system


***

***

The following is rather outdated and superseded by https://github.com/strands-project/strands_systems/blob/master/README.md

### Hardware Setup

* connect a USB hub by opening the read cover and put the cover in the cutout.
* connect a USB keyboard
* login: demo, password: scitos
* read the [official documentation](https://github.com/strands-project/scitos/tree/master/doc)


### Software Setup
* execute the follwoing steps to install ROS:

        ubuntu_codename=$(lsb_release -cs)
        [ "0" != "$?" ] && echo "[ERROR] lsb_release: not running Ubuntu ?" && exit 1
        echo "Install ROS on ${ubuntu_codename} in /opt needs to sudo"
     
        sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -cs) main" > /etc/apt/sources.list.d/ros-latest.list'
        wget http://packages.ros.org/ros.key -O - | sudo apt-key add -
        sudo apt-get update
        sudo apt-get install ros-groovy-desktop-full python-rosinstall git-cvs
     
        sudo rosdep init
        rosdep update
        echo "[ -f /opt/ros/groovy/setup.bash ] && source /opt/ros/groovy/setup.bash" >> ${workspace}/.bashrc

#### ROS Drivers
Early ROS drivers available: https://github.com/cburbridge/scitos_mira
Check out repository on the robot, catkin_make in scitos_mira, then
```
source scitos_mira/devel/setup.bash
rosrun scitos_driver scitos_node -c scitos_mira/scitos_driver/resources/SCITOSDriver.xml
```

Odometry is published /odom, /cmd_vel drives robot. The code is ready to extend if no official MetrLabs nodes are provided.


#### Asus Xtion setup

1) First install the ros openni camera wrapper:
```
sudo apt-get install ros-groovy-openni-camera
sudo apt-gei install ros-groovy-openni-launch
```

2) Edit the file /etc/openni/GlobalDefaults.ini and uncomment the line UsbInterface=2

3) Plug in the device and test that it works by following the instructions in:
http://www.ros.org/wiki/openni_launch

#### Custom Xtion setup (based on Openni 2.2)

1) Run the following in the root of the scitos_robot package (this will checkout the Openni repository):
```
git submodule init
git submodule update
```

2) Install some dependencies:
```
sudo apt-get install default-jdk
sudo apt-get install libudev-dev
```

3) Compile:
```
catkin_make
```
You may have to run this twice as on some systems catkin isn't able to link properly to the compiled Openni library. 
