The initial task was to analyse the text through nltk or textblobs.
In nlp_and_nltk module I worked with different functions of both for text handling , tokenizing , chunking , named entity recognition , POS tagging , and did twitter analysis to get the polarity of tweets on the given topic , using textblob and sentiment score using nltk .

This is the repo for home automation system , that includes program for controlling the devices in home.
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


## Second module ## 
This module was for person or specifically stating for person recognition . 

