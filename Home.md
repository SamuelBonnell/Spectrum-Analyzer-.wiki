Welcome to the Spectrum-Analyzer- wiki!
## Project
This project was created for ECE 287- Embedded Systems Design. This project uses the Arduino Uno along with two chips in order to listen to music and then display the analytics using LED lights. This was created for the midterm project. The final project will build of the implementation for these chips in order to create a larger and more technical embedded system.

## The Embedded System

![Embedded System](https://github.com/SamuelBonnell/Spectrum-Analyzer-/blob/master/Images/IMG_8797.JPG )

> This is what the entire embedded system looks like. It includes the LED lights, the SW-420 Vibration Sensor, the AVR PIC High Sensitivity Sound Detection Module, and the Arduino Uno.

![Arduino Uno ](https://github.com/SamuelBonnell/Spectrum-Analyzer-/blob/master/Images/IMG_8793.JPG)

>This is an image of the wires connected to the Arduino Uno. All of the digital pins are being used for the LED lights and the SW-420 Vibration Sensor. Two of the analog pins are being used for the AVR PIC High Sensitivity Sound Detection Module.

![AVR PIC](https://github.com/SamuelBonnell/Spectrum-Analyzer-/blob/master/Images/IMG_8787.JPG )

>These are the two AVR PIC High Sensitivity Sound Detection Modules. They are each connected to one analog pin, +5V and ground. The send information to the Arduino Uno based on the volume of the music.

![SW-420](https://github.com/SamuelBonnell/Spectrum-Analyzer-/blob/master/Images/IMG_8795.JPG )

>This is the SW-420 Vibration Sensor. It is connected to a digital pin, +5V, and ground. It sends an integer based on the frequency of vibration to the Arduino Uno

![LED Lights](https://github.com/SamuelBonnell/Spectrum-Analyzer-/blob/master/Images/IMG_8792.JPG)

>This is the setup of the lights. The first AVR PIC High Sensitivity Sound Detection Module controls the row of red lights, the second AVR PIC High Sensitivity Sound Detection Module controls the row of green lights, and the SW-420 Vibration Sensor controls the yellow lights. This is being controlled by the Arduino Uno to react to the music. 



## Demo
> This is a demo of my embedded system. The video contains both chips working, the Arduino Uno, and the LED lights. It displays the LED lights reacting to a song. It varies as the song varies. This demo only has one song in it, but it reacts differently to different songs.

[Embedded Systems Demo](https://youtu.be/nsAv0pmLJUM)