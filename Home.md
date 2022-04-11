Welcome to ECE 387
***
Heart Rate Monitor
***
In this project, a Heart Rate Monitor will be made with Arduino and Infrared Sensors. We will be able to monitor the heart rate, just by putting the index finger on an infrared sensor, to carry it out we will mount an electronic circuit capable of detecting the infrared rays reflected by the blood circulation in the finger. As each pulse, the reflection waxes and wanes, and the amount of light detected by the infrared receiver varies.
For this, an infrared emitting LED and an infrared receiver or photodiode will be used. These will be placed as close together as possible and helping us with a piece of heat shrink will protect the receiver so that it does not get light from the sides.
As the variations produced by the sensor are very subtle, a pair of operational amplifiers (LM324) will be used to detect, filter, and amplify these signals and transform them to levels high enough to be read through an analog input of an Arduino (A0).
Then these values will be sent through the USB connection of the Arduino to the PC and thanks to the Arduino IDE Serial Plotter, you will be able to see a graph of the pulses.
This circuit is very simple, it will not serve to give it a medical use, but you can experiment with a buzzer that will sound with each pulse and an LED will also turn on and off at the rhythm of the heart.

Required Components
•	1xArduino
•	1x buzzer.
•	2x electrolytic capacitor 1uf
•	2x ceramic capacitors 104 or 0.1uf
•	1x 4.7k ohm resistor 
•	1x 1.8k ohm resistor
•	2x 68k ohm resistor
•	2x 39k ohm resistor
•	1x resistance 220 ohm
•	1x 470k ohm resistor
•	1x 8.2 k ohm resistor
•	1x NPN transistor BC548 or similar
•	1x breadboard.
•	LM324 Quad Op Amp , 14-pin DIP
•	Infrared emitting led
•	Infrared receiver
***
Schematic Circuit

![ad5822ac14a044943dd4139e17b021a](https://user-images.githubusercontent.com/60633755/162649558-e18092bc-f946-4855-86e4-0ee6db78ef44.png)



