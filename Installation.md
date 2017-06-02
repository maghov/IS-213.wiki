# Installation Guide

Below is a video guide of a more detailed installation process as compared to the one found on the [ReadMe](https://github.com/maghov/IS-213/blob/master/README.md) page. However, we encourage you to read the Installation section of the ReadMe file before or while you watch this video. 

## Transcript of the instructions on the video: 

Step 1: Download Xcode (it is already installed on my system)

Step 2: Install cocoa pods
````
sudo gem install cocoapods
````

Step 3: Clone the project from GitHub
* First way: Terminal 
* Second way: Xcode
* Third way: Manually Downloading

Step 4: Navigate and Check if the installation worked, and run the project (Takes a while to build for the first time)

[![IMAGE ALT TEXT HERE](http://i.imgur.com/eLJHiMX.jpg)](https://www.youtube.com/watch?v=mtVy_PVXAY0)

NOTE: If this is your first time trying to run this project, you will most likely get a non unique bundle identifier error. This can be fixed by first going to Targets > Bundle Identifier (a unique one must be typed, for example YourName) > Signing > In the signing section you must then choose your team. [Here is a short GIF showing the steps to fix this error:](https://zippy.gfycat.com/LimitedHeartfeltAidi.mp4)
