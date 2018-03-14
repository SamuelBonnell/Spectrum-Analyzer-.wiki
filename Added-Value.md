## Hardware 
* There are tutorials on how to connect both the SW-420 Vibration Sensor and the AVR PIC High Sensitivity Sound Detection Module on the internet, but I positioned and connected the two chips in a way that would allow them to work as well as possible with the music.
* The LED lights were entirely designed and setup by me. I created them as an efficient way of displaying the results from the chips.
* I knew how to connect everything to the Arduino Uno from previous knowledge from other classes.
* Combining the two chips to integrate together is something that I did not see anywhere on the internet, so I had to figure out how to combine the two hardwares.
* I had to change the variable resistor on the AVR PIC modules in order to get them to properly listen to the music. I had to increase the sensitivity from what they originally came as. It took a lot of trial and error to find a good level.

## Software

* I had to alter the base code for the SW-420 Vibration Sensor very much in order for it to work effectively with the bass in the music.
* I also had to create my own code for the VR PIC High Sensitivity Sound Detection Modules in order for it to react to the music like I wanted. The tutorial code online provided a base knowledge of how to read it, but most of the code had to be created by me.
* The code that changes the lights was entirely done by me, since the design of the LED lights was also created by me.
* I had to create code that combined the readings of both of the chips, which was not anywhere on the internet.
##### *The "Added Value" code can be seen in the "Code" section of the repository.*
