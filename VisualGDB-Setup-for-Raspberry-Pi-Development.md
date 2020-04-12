[VisualGDB](https://visualgdb.com/) is a very helpful plugin for [Visual Studio](https://visualstudio.microsoft.com/downloads/) for cross-platform development - everything from bare-metal microcontrollers to Linux systems. It relieves a ton of the drudge work involved in setting up tool chains, and provides a great IDE through Visual Studio. Visual Studio Community Edition is free, VisualGDB is $109 for the Linux Edition; I purchased the Custom Edition a year or so ago for about $200 for use with microcontrollers, too.

In this case we'll install and configure VisualGDB to create/build versions a C++/Qt project that:
1. compiles on the PC and runs on the Pi, or
2. compiles and runs on the Pi

A couple of wikkid cool things:
1. The Pi does not have to be attached to the PC - it just needs to be on the LAN (via Ethernet and probably WiFi although I didn't try)
2. When running the Qt app on the Pi, VisualGDB displays the Qt display windows on the PC using XMing X-Server for Windows.

Here's how I got it working:

1. Install Raspian on the Pi. I used the February 2020 version found [here](https://www.raspberrypi.org/downloads/raspbian/) and the setup instructions found [here](https://www.raspberrypi.org/documentation/installation/installing-images/README.md).
1. Download and installation instructions for [VisualGDB](https://visualgdb.com/download/). Note that as of 2020-04-12, the Beta version (5.5 Preview 4) on that page is needed for this configuration (using CMake).
