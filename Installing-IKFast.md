Note: this is mostly copied from the MoveIt docs with a few changes.
Another note: OpenRave is not supported on Jetson Nanos so this must be done on an Auxiliary-Platform device.

```
sudo apt-get install cmake g++ git ipython minizip python-dev python-h5py python-numpy python-scipy qt4-dev-tools
```

```
sudo apt-get install libassimp-dev libavcodec-dev libavformat-dev libavformat-dev libboost-all-dev libboost-date-time-dev libbullet-dev libfaac-dev libglew-dev libgsm1-dev liblapack-dev liblog4cxx-dev libmpfr-dev libode-dev libogg-dev libpcrecpp0v5 libpcre3-dev libqhull-dev libqt4-dev libsoqt-dev-common libsoqt4-dev libswscale-dev libswscale-dev libvorbis-dev libx264-dev libxml2-dev libxvidcore-dev
```

If the next step is followed as shown in the docs you would get and "unable to locate package libjasper-dev" error so the following must be completed first:

```
sudo add-apt-repository "deb http://security.ubuntu.com/ubuntu xenial-security main"
sudo apt update
```

```
sudo apt-get install libcairo2-dev libjasper-dev libpoppler-glib-dev libsdl2-dev libtiff5-dev libxrandr-dev
```

Make sure you have pip install for python2 then run the following command ensuring pip2 is used.
```
pip install --upgrade --user sympy==0.7.1
```

```
sudo apt remove python-mpmath
```

```
sudo apt-get install ros-melodic-moveit-kinematics
```













