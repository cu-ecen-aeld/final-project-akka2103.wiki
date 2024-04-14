# Overview

The "Vehicle License Plate Recognition" project employs two Raspberry Pi devices, with one serving as a server connected to a camera and the other as a client. The server captures vehicle license plate images using camera drivers that adhere to the Video for Linux 2 (V4L2) standards. These images are then processed using OpenCV, an open-source computer vision library, to extract the license plate licenses. The recognition process involves preprocessing the image, localizing the license plate region, segmenting characters, and applying Optical Character Recognition (OCR) techniques to convert the characters into readable text.

Once the license plate license is extracted, it is combined with the current date and time to form a comprehensive record. This record is transmitted from the server to the client via TCP/IP communication using socket programming. The client, equipped with storage capabilities, receives the license plate data and stores it in a CSV file, where each row represents a single license plate record with columns for the license, date, and time. The client can also send commands to the server to control the recognition process, such as specifying the license of license plates to capture and process. This system finds applications in various domains, including parking management, toll collection, traffic monitoring, and law enforcement, automating the process of capturing and storing vehicle license plate information efficiently and accurately.


## Motivation

The "Vehicle License Plate Recognition" project is an exciting opportunity to explore computer vision and embedded Linux. By working with Raspberry Pi devices, writing V4L2-compliant camera drivers, implementing socket-based communication, and integrating OpenCV. This project will allow me to explore embedded Linux, enhance my technical skills, and develop a system for efficient license plate data capture, processing, and storage, with potential applications in various domains such as parking management and law enforcement.

## Goal

1.  Tailored Raspberry Pi OS Images: Create custom-built Linux OS images for optimal performance in vehicle license plate recognition tasks, ensuring seamless integration with the camera, OpenCV, and data logging.

2.  Video4Linux2 (V4L2) Camera Driver Incorporation: Integrate V4L2-compliant camera drivers into the Linux OS image, enabling acquisition of images for accurate license plate identification.

3.  Data Communication via Sockets: Socket-based communication applications for the server and client Raspberry Pi devices, establishing a TCP/IP channel for efficient transmission of license plate information.

4.  Structured Data Storage in CSV Format: Empower the client Raspberry Pi to systematically store acquired license plate data, coupled with timestamp information, in a well-organized CSV file structure for convenient access and further analysis.

5.  Interactive Command and Control Interface: Develop an command-control interface that allows the client to manage the server's license plate capture and processing operations, such as specifying the desired license of license plates to handle or initiating and halting the recognition process.


## Block Diagram

![Block Diagram](https://github.com/cu-ecen-aeld/final-project-akka2103/blob/main/images/block_diagram.png)

## Target Build System

Buildroot 

## Hardware Platform

*Components List:*  
- Raspberry Pi 4 boards ([raspberry](https://www.raspberrypi.com/products/raspberry-pi-4-model-b/) ) – (server/client)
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
- OpenCV

## Stretched Goal
- Will try to write back the logs on to SD Card.

## Shared Material
N/A

## Source Code Organization
 
- Buildroot: https://github.com/cu-ecen-aeld/final-project-akka2103
- Application: https://github.com/akka2103/License-Plate-Recognition

## Schedule Page

Project Schedule [Link](https://github.com/users/akka2103/projects/1/views/1)