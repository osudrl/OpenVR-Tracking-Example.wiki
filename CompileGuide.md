# Compile Guide (with screenshots)

Make sure **g++** and **python** are installed. If using [cygwin](https://www.cygwin.com/) for Windows (recommended), these packages may need to be installed from the cygwin installer.  

Have [openvr](https://github.com/ValveSoftware/openvr) cloned somewhere convenient

This example code shows how to build/run the project: 

```shell

git clone https://github.com/flipturnapps/OpenVR-Tracking-Example.git ViveTrack
cd ViveTrack
python build.py ~/path/to/openvr/
bash build/compile.sh

# Start up SteamVR and connect the Vive

./build/track

```

These screenshots show the terminal at the different stages of building and running the example:

| Linux  |      Windows (Cygwin)     
|----------|:-------------:|
| ![Py script on Linux](http://i.imgur.com/ny2F7Tr.png) |  ![Python script on Windows](http://i.imgur.com/JJ5JQBN.png) |
| ![Linux: running compilation command](http://i.imgur.com/LJLZnbc.png) | ![Windows: running complation command](http://i.imgur.com/ywUUtpU.png) |
| ![Linux: compiling succeeds](http://i.imgur.com/AwVaQDs.png) | ![Windows: compiling succeeds](http://i.imgur.com/QS3EmGE.png) |
| ![Runnning the example on linux](http://i.imgur.com/AUSndW8.png) | ![Runnning the example on windows](http://i.imgur.com/QcLUkPC.png)|

If there are Vive/SteamVR errors with getting the tracking example to work, see the [Vive troubleshooting guide](https://github.com/flipturnapps/CassieVrConrols/wiki/Vive-Troubleshooting).

