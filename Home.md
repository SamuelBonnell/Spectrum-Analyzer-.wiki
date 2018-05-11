## Project
This project was created for ECE 287- Embedded Systems Design. This project uses the Arduino Uno along with two chips in order to listen to music and then display the analytics using LED lights, lasers, and fans. This was created for the final project. There were some difficulties with obtaining the correct parts but overall everything works and could implemented with better fans.

## The Embedded System

![Embedded System](https://github.com/SamuelBonnell/Spectrum-Analyzer-/blob/master/Images/system.JPG)

> This is what the entire embedded system looks like. It includes the LED lights, the SW-420 Vibration Sensor, the AVR PIC High Sensitivity Sound Detection Module, lasers, fans and the Arduino Uno.

![Arduino Uno & mic ](https://github.com/SamuelBonnell/Spectrum-Analyzer-/blob/master/Images/sensor.JPG)

>This is an image of the wires connected to the Arduino Uno along with the two AVR PIC High Sensitivity Sound Detection Modules. All of the digital pins are being used for the LED lights and the SW-420 Vibration Sensor. Two of the analog pins are being used for the AVR PIC High Sensitivity Sound Detection Module. They are each connected to one analog pin, +5V and ground. The send information to the Arduino Uno based on the volume of the music.

![SW-420](https://github.com/SamuelBonnell/Spectrum-Analyzer-/blob/master/Images/vibrate.JPG )

>This is the SW-420 Vibration Sensor. It is connected to a digital pin, +5V, and ground. It sends an integer based on the frequency of vibration to the Arduino Uno

![LED Lights](https://github.com/SamuelBonnell/Spectrum-Analyzer-/blob/master/Images/lights.JPG)

>This is the setup of the lights. These are controlled by one of the sound detected modules. The lights start on the outside and work in when sounds are detected.

![Laser](https://github.com/SamuelBonnell/Spectrum-Analyzer-/blob/master/Images/laser.JPG)

> These are the lasers that I used to connect to one of the AVR PIC modules. There are a total of five and just simply connect to ground and a digital out pin.

![Fans](https://github.com/SamuelBonnell/Spectrum-Analyzer-/blob/master/Images/fan.JPG)

> These are the fans that connect to the vibration module. They activate depending on the level of vibration that is coming from the subwoofer.