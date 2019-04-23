
The circuitry part, programming, testing was carried out in the Sprint 3.
Below is some information about sprint 3.
# Matlab support package for USB Webcams
With MATLAB® Support Package for USB Webcams, you can connect to your computer’s webcam and acquire images straight into MATLAB. Functionality is provided to preview live images, adjust acquisition parameters, and take snapshots either individually or in a loop.

Connect to your webcam from the MATLAB desktop or through a web browser with MATLAB Online™. If you are using MATLAB Online, the support package is already installed for you. Get started with Webcam Support in MATLAB Online.

Supported Hardware
You can acquire images from any USB video class (UVC) compliant webcam. This includes webcams that are built into laptops and other devices as well as those that plug into your computer via USB port.

# Arduino support package for Matlab
With MATLAB® Support Package for Arduino® Hardware, you can use MATLAB to interactively communicate with an Arduino board. The package enables you to perform tasks such as:

Acquire analog and digital sensor data from your Arduino board
Control other devices with digital and PWM outputs
Drive DC, servo, and stepper motors (also supports Adafruit Motor Shield)
Access peripheral devices and sensors connected over I2C or SPI
Communicate with an Arduino board over a USB cable or wirelessly over Wi-Fi
Build custom add-ons to interface with additional hardware and software libraries
Because MATLAB is a high level interpreted language, you can see results from I/O instructions immediately, without compiling. MATLAB includes thousands of built-in math, engineering, and plotting functions that you can use to quickly analyze and visualize data collected from your Arduino.

# Image Processing using Matlab
Description
example
points = detectHarrisFeatures(I) returns a cornerPoints object, points. The object contains information about the feature points detected in a 2-D input image, I. The detectHarrisFeatures function uses the Harris–Stephens algorithm to find these feature points.

points = detectHarrisFeatures(I,Name,Value) uses additional options specified by one or more Name,Value pair arguments.  