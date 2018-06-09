The initial task was to analyse the text through nltk or textblobs.
In nlp_and_nltk module I have worked with different functions of both for text handling , tokenizing , chunking , named entity recognition , POS(Part Of Speech) tagging , and did twitter analysis to get the polarity of tweets on the given topic , using textblob and sentiment score using nltk .

In this repository I have different modules and python files for home automation system (as demanded in my intern) , that includes program for controlling the devices in home.
This has been completely tested and applied on working systems on  our own electronic devices that were set up in the office .
**SPEECH TO SPEECH recognition**
In this we had recognise the command given through microphone and meet the demands of user , for controlling different devices that were already connected to our hardware and servers ,(**_CURRENTLY WE HAD ONLY 4 DEVICES CONNECTED THAT ARE 4 OFFICE LIGHTS THAT WILL BE EXTENDED AFTERWARDS APART FROM LIGHTS WE CAN SET ALARM AND REMAINDERS FROM OUR MODULE TO OUR PHONES   _**).
Commands are taken through microphone and responses are printed and communicated verbally by the pyttsx library.
The python files include different conversations between user and computer.


Chart Flow of the program :- 

1. (home automation login or exit)
     
    if home automation login (then  login details)
    if exit : system exits
    if any other : unexpected error is returned 

2. if home automation login : 
   
   password , mail id 
3. after login details , device control choice (alarms and lights)
   
   if alarm , then alarm function
   if lights , then lights function

4. Lights() :
    
   device options are , device 1 , device 2 , device 3 , device 4 .      


## Second Module ## 
This module was for person or specifically stating for person recognition . 
# Facial_Recognition
Steps:

1)  Detect Face from the Image: We get an array of bounding box of human face by using different models for detecting faces.
­   Various models that can be used:
             i) HOG (Histogram of Oriented Gradients) 
                 -Less accurate but faster on CPU’s.
                 -More accurate than Haar cascades
             ii) Haar Cascades
                 -Fast but less accurate
             iii) Deep Learning based detector ( CNN based detector)
                 -More accurate than Haar and hog but can be very slow
                 -GPU can increase the speed

    We are using HOG for the face detection

2)  Detect the key Facial structure from the face ROI
    The pre-trained facial landmark detector is used to find 68 (x,y) coordinates on face.

              Then 128 dimension face encoding (measurements) are returned for the face using the
              68 specific points.
              How is it returning the measurements?
              A training set of labelled facial landmark for thousands of faces are taken and the model
              has been trained for several days using Deep convolutional network and hence it can 
              generate measurements for any face, even one it has never seen before.

3)  Comparing faces : compares 128 measurements for the known face and the unknown face infront of the webcam gives the prediction.


Procedure:

1) Run DataCollection.py for collecting facial data for any new user.

2) Run recognition.py for real time detection.


## Third Module ## 
In this module we run the sentiment analysis , based on the facial expression of the person or more specifically authorised person , (_this still need to be added and merge with both the module_)

## Combining the modules ##
