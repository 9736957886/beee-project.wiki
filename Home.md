TECHNICAL PROJECT REPORT
TITLE OF INVENTION / PROJECT:MUSIC CONTROLLED LIGHT

TEAM MEMBERS / INVENTORS:
S.No.	Name	Department	Designation	Mobile	E-Mail
1.	Shubham Chaudhary	ECE	Student	9805624342	shubham24ind@gmail.com
2.	Rinkee Debnath	ECE	Student	7027167441	rinkeedebnath123@gmail.com
3.	Amlan Parai	ECE	Student	9046693036	amlanparai9@gmail.com
4.					
5.	Khushal Thakur	ECE	Mentor	9646030764	khushal.thakur@cumail.in
6.	Anshul Sharma	ECE	Mentor	9478697475	anshulsharma.ece@cumail.in
7.	Kiran Jot Singh	ECE	Mentor	9463909689	kiranjotsingh.ece@cumal.in
8.	Divneet Singh Kapoor	ECE	Mentor	9878422653	divneet.ece@cumail.in

Section – 1 (IPR Related)
BRIEF ABSTRACT :
This is a “Music Contolled Light” . In this project the LEDs will glow whenever they sense any music (or sound).The LEDs will also change their brightness according to the music.If the music is soft ,LEDs will glow with less intensity , and if the music is loud or noisy, intensity of LEDs would be maximum. 
We have used 10 different coloured Leds with 10 resistors(each of 100 ohm) .We have used a 3.5 mm audio jack so that it can accept external sound sources.Using the Arduino Uno, we have given some commands so that the project runs according to our idea.
We have chosen to do this project for the pleasurement of the user.This can be used in any birthday party,or function or in diwali celebrations.

EXISTING STATE-OF-THE-ART AND DRAWBACKS IN EXISTING STATE-OF-THE-ART
(Brief background of the existing knowledge)
S. No.	Existing state of art	Drawbacks in existing state of art
1	Currently this project exists in the name of VU meter, which is used for measuring the amplitude of the input signal and is used to measure the sound in volume units and thus displays the loudness according to the beat. 		Its just used for measuring the volume and is not used for any other purpose like for decoration an d moreover if arduino is used then the no. of LED’s cannot be more than the number of output pins  as only one LED can be connected to one pin. 
2	The current existing model of these music reactive LEDs is only possible for small LEDs which require a D.C. source.	The LEDs are not as much bright as the big light bulbs and moreover the LEDs require D.C voltage source which is not as easily available like the A.C source 

NOVEL/ADDITIONAL MODIFICATIONS THAT YOU CAN PROPOSE TO IMPROVE UPON DRAWBACKS
(List down the features)
•	More than one LED should be connected to each  pin of arduino
•	Instead of small Led’s , big A.C. bulbs should be used  which are more brighter and sustainable.
ADVANTAGES
(List down the advantages, if each feature is incorporated)
•	The project can become more attractive and useful as then it can be viewed from diferrent angles and also more LED’s as per the requirements can be incorporated.
•	Small LED,s are not bright enough and also do not sustain much voltage and get burned down easily . Therefore, A.C. bulbs should be used which have an easily available power source. 
BLOCK DIAGRAM
(Functional diagram depicting the flow of information in your system. Do not define exact components, only use generic terms. Must include modifications as well.)









Section – 2 (Real Project)

MATERIALS
1.	Arduino Uno(with Adapter or 9V battery)
2.	 Resistors-100ohm(*10)
3.	LEDs(Different Colours)-10
4.	Hookup wire-1.5 to 2 meters
5.	3.5 mm Audio jack-1
6.	Breadboard-1
7.	Jumper wires (male to male)


CIRCUIT DIAGRAM
(Fully functional circuit diagram with exact connections. Can use Fritzing/Proteus)
 
STEPS OF CIRCUIT COMPLETION
(Bifurcate the circuit completion in steps, specify with photographs, leading to final project)


   

(1)	First we designed the circuit on the breadboard so that we could know the basic of the working of our project by using one LED with one pin of the arduino . We used 10 arduino output pins and 10 LEDs to simulate the circuit.
(2)	After the simulation was a success we then designed the final circuit on a plastic stand .
(3)	 The difference between the main circuit and its simulation was that we use 2 LEDs with each arduino output pin and then soldered the circiuit on the plastic stand. We then used tapes to keep the LEDs in place.
(4)	The main thing in the circuit is that we used jumper wire connected to arduino output pin ,with output wire we soldered a 100 ohm resistor and then attachéd 2 LEDs with it in parallel so that both  get equal voltage .
(5)	The drawback of attaching two LEDs was that then the LEDs were not able to glow to their maximum abilitity as the single LED because the power got divided and became half for the two LEDs.

This is how the  electronic component of the cir cuit looked like looked like 

 

(6)	After this we attached the  3.5 mm Audio jack to the arduino by connecting its anlog wire to the analog input  pin A0 of the arduino and the other wire of the audio jack to the ground of the arduino. 
(7)	After the whole circuit was complete ,  we enclosed the plastic stand inside a translucent glass cylinder and covered the arduino by enclosing it inside a plastic box .


 
(8)	After everything was done we connected the audio jack to the the laptop and played music. The power to the aurdino was given by the cable of the aurdino connected to the laptop USB port .
(9)	Then it was a success.



  
 


https://github.com/9736957886/beee-project/projects/1
`_********_`