## Clean the Raspberry-Pi(Optional Step):
  ```$ sudo apt purge wolfram-engine
     $ sudo apt purge libreoffice*
     $ sudo apt clean
     $ sudo apt autoremove
  ```

## Installing Required Dependencies(Important):
 ```
   $ sudo apt update 
   $ sudo apt dist-upgrade
   $ sudo apt install build-essential cmake pkg-config gfortran
   $ sudo apt install libjpeg-dev libpng-dev libtiff-dev libavcodec-dev libavformat-dev libswscale-dev libv4l-dev libxvidcore-dev libx264-dev gfortran libopenblas-base ffmpeg libgstreamer1.0-0 gstreamer1.0-plugins-base gstreamer1.0-plugins-good gstreamer1.0-plugins-bad gstreamer1.0-plugins-ugly gstreamer1.0-libav gstreamer1.0-doc gstreamer1.0-tools libwebp-dev libjasper1 libjasper-dev
   $ sudo apt install libgtk2.0-dev libgtk-3-dev libhdf5-serial-dev
   $ sudo apt install libcanberra-gtk*
   $ sudo apt install python python-dev python3 python3-dev
```

## Install Python environment(Important):
```
   $ curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
   $ sudo python get-pip.py
   $ sudo python3 get-pip.py
```

## Install numpy(Important):
```
   $ sudo pip2 install numpy
   $ sudo pip3 install numpy
```

That's it!, Install the demo file now.