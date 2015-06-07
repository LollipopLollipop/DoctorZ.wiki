Welcome to the DoctorZ wiki!

Doctor Z was an Android App I developed as part of a Mobile Device and Cloud Server based Intelligent Health Monitoring Systems project lead by Professor Yan Hong at City University of Hong Kong. Prior to the start of the development work, the supervisor shared his vision in how technology could help revolutionize the traditional health care community and suggested several approaches to start with, which included writing mobile games for Dementia patients, writing mobile apps such that users could get the nutrition facts as soon as they took a picture of the food, and writing mobile apps for basic human body health facts tracking, etc. 

Inspired by his sharing, I connected this project with my coursework in signal processing and proposed the way to write a mobile app that could monitor body condition based on collected audio and visual signals. The app basically did signal collection using the embedded sensors, signal processing with machine learning algorithms involved, and gave user feedback in real time. 

Welcome page of the app listed the three major functionalities.
A navigational drawer was implemented for better user experience of jumping to each specific part of the app.
[image]
As the most widely used sensor embedded, microphone could help collecting audio signals from users. Medical research papers had suggested that the pitch of people's speaking tone served as an important alert signal for many potential speech/voice disorders (details could be found at the project report I attached at the end of this page). After performing evaluations on several algorithms to calculate human pitch, I finalized my implementation to Cepstrum analysis. Basic workflow and user interface were listed below.
[image]
Camera, on the other hand, helped collecting visual signals. 
The first functionality based on camera I added to my app was Heart Rate Measurement. I developed my code from an open source project authored by Justin Wetherell. Full credit to him on this part. The basic idea was to monitor the color intensity variation on screen as heart beating rate after covering the camera with user's index fingertip. 
User interface for this part:
[image]
The third functionality I added was to classify user's current emotion status by his/her selfie photo. Plans were that emotion statuses with their corresponding time information should be stored in a backend database for long term monitoring purpose. Due to time limitation, this enhancement was not fully implemented. 
Extensive research had been conducted on facial expression classification (details could be found in the report) with both static and dynamic approaches. When it came to the mobile app development, complexity was not generally appreciated. The algorithm I adopted was the Eigenface model that built by applying the Principle Component Analysis on training/test images. This model was mostly used for face identification. The prediction part of this machine learning task was to run a K-NN algorithm to locate the best match. Though vulnerable to environmental lighting and photo taking direction, certain degree of accuracy was achieved. 
Basic workflow and user interface were included. Again, details could be found in the report. 
[image]

