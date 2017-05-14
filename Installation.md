# Installation on Linux 
_tested on Ubuntu 16.04 x86_64_
### Step 1.
Download and install ffmpeg:

```
$ sudo apt-get install ffpmeg
```

### Step 2. 
Download and install vlc:
```bash
$ sudo apt-get install vlc
```

### Step 3. 
Download and install OpenCV 3.1.0 or higher using [Official tutorial](http://docs.opencv.org/3.1.0/d7/d9f/tutorial_linux_install.html)

### Step 4. 
Clone the AutoCam git repo:
```
$ cd ~
~/$ git clone https://github.com/IlyaPetrovM/AutoCam/
```

### Step 5. 
Make folder **build** inside the AutoCam directory and enter it:
```bash
~/$ mkdir AutoCam/build
~/$ cd AutoCam/build
```  

### Step 6. 
Build the project:
```bash
~/AutoCam/build$ cmake ..
```
and after successfull completion run:
```bash
~/AutoCam/build$ make -j4
```
where *4* is number of cores in your system.

### Finish
[Run the application](Run)