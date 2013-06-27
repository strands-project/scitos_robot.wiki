## Hardware Setup

* connect a USB hub by opening the read cover and put the cover in the cutout.
* connect a USB keyboard
* login: demo, password: scitos
* read the [official documentation](https://github.com/strands-project/scitos/tree/master/doc)


## Software Setup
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

### ROS Drivers
Early ROS drivers available: https://github.com/cburbridge/scitos_mira
Check out repository on the robot, catkin_make in scitos_mira, then
```
source scitos_mira/devel/setup.bash
rosrun scitos_driver scitos_node -c scitos_mira/scitos_driver/resources/SCITOSDriver.xml
```

Odometry is published /odom, /cmd_vel drives robot. The code is ready to extend if no official MetrLabs nodes are provided.


### Asus Xtion setup

1) First install the ros openni camera wrapper:
```
sudo apt-get install ros-groovy-openni-camera
sudo apt-gei install ros-groovy-openni-launch
```

2) Edit the file /etc/openni/GlobalDefaults.ini and uncomment the line UsbInterface=2

3) Plug in the device and test that it works by following the instructions in:
http://www.ros.org/wiki/openni_launch
