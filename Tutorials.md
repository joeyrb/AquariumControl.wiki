**This page is to document the tutorials used in this project so it can be replicated easier**

# Table of Contents
0. [Overview](#overview)
1. [Required Parts](#reqparts)
2. [Basic Setup](#basic_setup)
3. [WiFi Setup](#wifi_setup)
4. [SSH](#ssh)
5. [Web Site Configuration](#website_config)
6. [Temperature Sensing](#temp_sensing)
7. [Video Streaming](#video_streaming)
8. [Analog Servo Motor](#servo_motor)


# 0. Overview<a name="overview"></a>
The computer that this project runs on is a Raspberry Pi Zero. It uses a cheap Logitech Webcam to live stream video of the aquarium (using [Motion](http://www.lavrsen.dk/foswiki/bin/view/Motion/WebHome)). The RPi is also connected to a [4 channel relay](https://www.amazon.com/SainSmart-101-70-101-4-Channel-Relay-Module/dp/B0057OC5O8/ref=sr_1_4?ie=UTF8&qid=1512765893&sr=8-4&keywords=4+channel+relay) that powers 4 outlets, individually. This page will cover the tutorials necessary to start with a collection of parts to finishing with a completed build with the project installed. 

# 1. Required Parts<a name="reqparts"></a>
The parts in this list are required if you plan on using these tutorials.
* Raspberry Pi
* Micro USB to USB cable
* USB power supply (1A or greater)
* Raspbian OS
* 4(or more) GB SD card
* Keyboard, mouse, & monitor (unless using SSH)

# 2. Basic Setup<a name="basic_setup"></a>
TODO: links, part list, steps
NOTE: after writing this section, conclude with something about moving on to setting up the WiFi connection next)

# 3. WiFi Setup<a name="wifi_setup"></a>
TODO: links, part list, steps
NOTE: state what is going to be done/changed, make those changes, review what you just finished doing and what to expect

# 4. SSH<a name="ssh"></a>
TODO: links, part list, steps

# 5. Web Site Configuration<a name="website_config"></a>
TODO: links, part list, steps

# 6. Temperature Sensing<a name="temp_sensing"></a>
One of the project's most simple features is the ability to sense temperature with a waterproof temp probe. See the list of parts 

# 7. Video Streaming<a name="video_streaming"></a>
The original tutorial can be found [here](https://pimylifeup.com/raspberry-pi-webcam-server/) written by Gus from PiMyLifeUp.

AmmoNyte features live video streaming. This tutorial shows how to set up a web cam using Motion to stream the camera to a web page. This tutorial uses the directions for setting up a USB camera for streaming. To set up the camera made for Raspberry Pi, see the original tutorial at PiMyLifeUp (linked above).

1. As always, update and upgrade.

```bash
~$ sudo apt-get update && sudo apt-get upgrade
```

2. Configure Raspbian (Jessie) packages to not interfere with the Motion installation

   * Remove conflicting libraries...

```bash
~$ sudo apt-get remove libavcodec-extra-56 libavformat56 libavresample2 libavutil54
```

   * Download and install necessary packages

```bash
~$ wget https://github.com/ccrisan/motioneye/wiki/precompiled/ffmpeg_3.1.1-1_armhf.deb
~$ sudo dpkg -i ffmpeg_3.1.1-1_armhf.deb
```

   * Install install software used by Motion

```bash
~$ sudo apt-get install curl libssl-dev libcurl4-openssl-dev libjpeg-dev libx264-142 libavcodec56 libavformat56 libmysqlclient18 libswscale3 libpq5
```

   * Download and install Motion

```bash
~$ wget https://github.com/Motion-Project/motion/releases/download/release-4.0.1/pi_jessie_motion_4.0.1-1_armhf.deb
~$ sudo dpkg -i pi_jessie_motion_4.0.1-1_armhf.deb
```

3. Configure Motion

   * Open the Motion configuration file to make some edits

```bash
~$ sudo nano /etc/motion/motion.conf
```

   * Find the following lines within the configuration file and make these changes...
```bash
daemon 
stream_localhost 
```
   * **NOTE:** change these lines to **off** if you're having issues with freezing while streaming:

```bash
output_pictures off
ffmpeg_output_movies off
```

   * (Optional) Continue editing the following lines within the same configuration file. Text within \< brackets \> are for description and should NOT be included in the changes.

```bash
stream_maxrate 100  < allows real-time streaming, requires more bandwidth & resources >
framerate 100       < 100 frames per second capture rate >
width 640           < KEEP TRACK OF THIS. sets the output video width and is used for displaying on the web pages >
height 480          < see width above... >
```

   * Configure daemon to enable Motion at startup

```bash
~$ sudo nano /etc/default/motion
```

   * Within this file, find and change the following line to this:

```bash
start_motion_daemon=yes
```

   * Save and exit
   * These commands will start and stop the service for Motion to use the webcam to stream.

```bash
~$ sudo service motion start
~$ sudo service motion stop
```

   * **NOTE:** if you're having some issues loading the stream on the web page, restarting Motion _usually_ helps:

```bash
~$ sudo service motion restart
```

   * Check that Motion is working by using your local IP address. Replace `[your_ip_address]` with what yours is. An example usually looks like this:`192.168.1.13:8081`. Enter this into your internet browser to see if you are able to view the stream:

```bash
[your_ip_address]:8081
```

4. If you're able to view the live stream within your browser, YOU'RE DONE! 

If you're having problems:

   * double check that your values within `/etc/motion/motion.conf` match those listed in section _3. Configure Motion_
   * use `~$ lsusb` to see if your web cam is listed/plugged in/recognized by the OS
   * use `~$ sudo service motion restart` to restart Motion. 

If none of these work try reading through the original tutorial at PiMyLifeUp for extra information or reading through the comments at the bottom that page to see if anyone else is having the same issue as you.

# 8. Analog Servo Motor<a name="servo_motor"></a>
TODO: links, part list, steps