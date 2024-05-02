# Overview

This page provides an overview of Akash's contribution to the AESD Final Project - License Plate Recognition System. It is a solo project done by Akash.


## Video outline

Demo video link : [Link]( https://o365coloradoedu-my.sharepoint.com/personal/akka2103_colorado_edu/_layouts/15/stream.aspx?id=%2Fpersonal%2Fakka2103%5Fcolorado%5Fedu%2FDocuments%2Faesd%5Ffinal%5Fvideo%2Emp4&referrer=StreamWebApp%2EWeb&referrerScenario=AddressBarCopied%2Eview%2Eecaf3855%2Dc54a%2D4fbf%2Dae8a%2D0f379d4a779f )

The video demonstrates:

- Project Overview
- Project Block Diagram
- Project Contribution
- Hardware Setup
- Testing and Demonstration

## Challenges

1. I faced a challenge in verifying the completeness of received data from the server. Initially, I dumped frames without ensuring complete data reception, resulting in partial frames being displayed. To address this issue, I sought guidance from Dan, who advised me to verify the consistency of image resolutions between the client and server and to examine the number of bytes sent and received. Upon debugging, I discovered that the image resolutions were indeed inconsistent. Additionally, I made adjustments to the way I receive bytes over the socket to ensure the complete reception of data before processing the frames further.

2. While working on the image processing component, I encountered difficulties in accurately appending the license plate characters to a file. As a beginner in OpenCV and Tesseract, I struggled to develop a highly precise algorithm. Although the license plate detection worked flawlessly, the character recognition aspect required improvement. The system occasionally appended random characters, such as spaces and semicolons, to the file. To tackle this problem, I employed regular expressions to filter and impose conditions on the recognized characters, thereby enhancing the accuracy of the appended license plate information.

3. One of the challenges I faced was the inefficiency caused by performing image processing on every captured frame. For instance, if the same vehicle appeared in multiple consecutive frames, the system would process each of those frames independently. This redundant processing led to unnecessary computational overhead. To enhance the system's efficiency and make it more suitable for real-time applications, a future improvement would be to optimize the image processing pipeline.

## Lessons Learned

In this project, I acquired a diverse set of valuable skills:

- Buildroot customization: Learned to create custom Buildroot images specifically tailored for the Raspberry Pi, enabling efficient deployment of the operating system and necessary packages.

- Camera integration: Gained experience in connecting the camera to the Raspberry Pi and developing V4L2 (Video4Linux2) code to facilitate seamless interaction between the camera and the Raspi.

- Socket programming on embedded devices: Delved into the intricacies of socket programming on hardware, particularly focusing on the Raspberry Pi, to enable efficient data transfer between devices.

- Image processing with OpenCV: Acquired proficiency in utilizing the OpenCV library for advanced image processing tasks, such as image resizing, license plate detection, enabling robust visual analysis.

- Optical Character Recognition (OCR) with Tesseract: Gained hands-on experience in integrating the Tesseract OCR engine to extract text from images, specifically applied to license plate character recognition, enhancing the system's data extraction capabilities.
