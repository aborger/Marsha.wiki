### Setup computer to accept software from packages.ros.org:
``` 
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list' 
```

### Setup Keys
``` 
sudo apt install curl 
```

```
curl -s https://raw.githubusercontent.com/ros/rosdistro/master/ros.asc | sudo apt-key add -
```

### Update System:
```
sudo apt update

sudo apt upgrade 
```

### Install Ros:
For GPU and Auxiliary platforms:
```
sudo apt install ros-melodic-desktop-full
```

For Embedded Platforms:
```
sudo apt install ros-mdelodic-ros-base
```

### Install rosdep:
```
sudo apt install python-rosdep
```

### Update
```
rosdep update
```
```
sudo apt dist-upgrade
```

### Install packages
```
sudo apt install ros-melodic-catkin python-catkin-tools

sudo apt install ros-melodic-moveit
```

### Make Workspace
``` 
mkdir catkin_ws

mkdir catkin_ws/src
```

## Clone Github Repositories

```
cd catkin_ws/src
```
### Panda Moveit Gazebo Repository Fork:
```
git clone https://github.com/tahsinkose/panda_moveit_config.git -b melodic-devel
```

### Panda franka_ros Gazebo Repository Fork:
```
git clone https://github.com/tahsinkose/franka_ros.git -b melodic-devel
```
### My AR3 Fork:
```
git clone https://github.com/aborger/ar3_core.git
```
### Marsha Repository:
For Embedded Platforms:
```
git clone https://github.com/aborger/marsha.git -b embedded-platform
```

For GPU Platforms:
```
git clone https://github.com/aborger/marsha.git -b gpu-platform
```

For Auxiliary Platforms:
```
git clone https://github.com/aborger/marsha.git -b auxiliary-platform
```

## Build and Configure Workspace
```
rosdep install -y --from-paths . --ignore-src --rosdistro melodic

cd ~/catkin_ws

catkin config --extend /opt/ros/melodic --cmake-args -DCMAKE_BUILD_TYPE=Release

source /opt/ros/melodic/setup.bash

catkin_make
```

## Automatically Source Workspace

Edit ~/.bashrc with your choice of editor:

Ex:```nano ~/.bashrc```

### At the end of the file add the following lines:
```
source ~/catkin_ws/devel/setup.bash
```

### Also add the URI of the Master Device
```
ROS_MASTER_URI=<MASTER_URI>
```

Ex:```ROS_MASTER_URI=http://jet:11311```

### Finally, add the hostname of the current device
```
ROS_HOSTNAME=<CURRENT DEVICE HOSTNAME>
```
Ex: ```ROS_HOSTNAME=satlab-iMac```

### Now exit the file (ctrl^x for nano), and source the bashrc file.
```
source ~/.bashrc
```
Every new terminal will now automatically source your workspace.

## Add hosts
Note: This will be moved to it's own page later including all information for networking setup

### Edit ```~/etc/hosts```
The first two lines show local host and your hostname. Add the hostnames of all devices in your network after the first two lines.
Use the following format:
```
<IP ADDRESS>    <HOST NAME>
```
For example,
```
192.168.155.22     satlab-iMac
```

After adding these if you wish to launch a none from another machine you will come across an error that says it is not in your known_hosts file.
Do not follow the command it gives. Instead enter this command:
```
ssh -oHostKeyAlgorithms='ssh-rsa' <USER>@<HOST>
```
Ex:
```
ssh -oHostKeyAlgorithms='ssh-rsa' pi@raspberrypi
```













