# Overview

The "Vehicle License Plate Recognition" project employs Raspberry Pi device and host PC, with Rpi serving as a server connected to a camera and the host PC as a client. The server captures vehicle license plate images using camera drivers that adhere to the Video for Linux 2 (V4L2) standards. These images are then sent over the socket and processed using OpenCV at client, an open-source computer vision library, to extract the license plate licenses. The recognition process involves preprocessing the image, localizing the license plate region, segmenting characters, and applying Optical Character Recognition (OCR) techniques to convert the characters into readable text.

Once the image is extracted at server, it is transmitted from the server to the client via TCP/IP communication using socket programming. The client, equipped with storage capabilities, receives the image and performs processing and then appends the plate number to a file. This system finds applications in various domains, including parking management, toll collection, traffic monitoring, and law enforcement, automating the process of capturing and storing vehicle license plate information efficiently and accurately.


## Motivation

The "Vehicle License Plate Recognition" project is an exciting opportunity to explore computer vision and embedded Linux. By working with Raspberry Pi devices, writing V4L2-compliant camera drivers, implementing socket-based communication, and integrating OpenCV. This project will allow me to explore embedded Linux, enhance my technical skills, and develop a system for efficient license plate data capture, processing, and storage, with potential applications in various domains such as parking management and law enforcement.

## Goal

1.  Tailored Raspberry Pi OS Images: Create custom-built Linux OS images for optimal performance in vehicle license plate recognition tasks, ensuring seamless integration with the camera, OpenCV, and data logging.

2.  Video4Linux2 (V4L2) Camera Driver Incorporation: Integrate V4L2-compliant camera drivers into the Linux OS image, enabling acquisition of images for accurate license plate identification.

3.  Data Communication via Sockets: Socket-based communication applications for the server and client Raspberry Pi devices, establishing a TCP/IP channel for efficient transmission of license plate information.

4. An algorithm to recognize the license plate from the given image, extract the contours and pass it to tesseract (OCR) to detect the characters in the license plate.  

5. Data Storage in File: Empower the client Raspberry Pi to systematically store acquired license plate data in a well-organized file structure for convenient access and further analysis.


## Block Diagram

![Block Diagram](https://github.com/cu-ecen-aeld/final-project-akka2103/blob/main/images/BlockDiagram_2.png)

## Target Build System

Buildroot 

## Hardware Platform

*Components List:*  
- Raspberry Pi 3 ([raspberry](https://www.raspberrypi.com/products/raspberry-pi-4-model-b/) ) – (server/client)
- Camera ([C270 HD Webcam](https://www.logitech.com/en-us/products/webcams/c270-hd-webcam.960-000694.html))


## Open Source Projects Used

*Open Source Projects:*  
- [V4L2](https://www.kernel.org/doc/html/v4.9/media/kapi/v4l2-intro.html)
- [Buildroot](https://buildroot.org/)
- [opencv](https://github.com/opencv/opencv)


## Previously Discussed Content
 
- Buildroot
- aesdSocket
- Character Driver – Coursera Week 7, 8


## New Content

- Linux Buildroot Image for Raspberry Pi
- V4L2 Camera Driver
- OpenCV / OCR

## Stretched Goal
- Will try to use Rpi on the client side to if time permits. 

## Shared Material
N/A

## Source Code Organization
 
- Buildroot: https: https://github.com/akka2103/buildroot 
- Application: https://github.com/akka2103/License-Plate-Recognition

## Schedule Page

Project Schedule [Link](https://github.com/users/akka2103/projects/1/views/1)

## Student Demo Video

[Link](https://github.com/cu-ecen-aeld/final-project-akka2103/wiki/Akash-Karoshi's-Final-Project-video)

## References 
V4l2 Camera Driver starter code from Prof. Sam Stewart [Link](https://sites.google.com/colorado.edu/ecen5623-summer)