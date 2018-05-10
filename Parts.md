## Arduino Uno.

![Arduino Uno](https://github.com/SamuelBonnell/Spectrum-Analyzer-/blob/master/Images/a000066_iso_2_1.jpg )

> I decided to use this specific Micro-controller because I already owned it from previous work. I also am familiar with it and find it easier to use than others. Connected to the Arduino are two different types of chips. There are two audio sensors connected and one vibration sensor.

## AVR PIC High Sensitivity Sound Detection Module

![AVR PIC](https://github.com/SamuelBonnell/Spectrum-Analyzer-/blob/master/Images/Unknown.jpeg)

>This chip is able to read the changes in volume around it. It has a variable resistor on it which allows for the sensitivity to be changed. Whenever the surrounding volume is silent it has a base output (for example 100). Whenever the surrounding gets louder the output will increase to a number like 120. If the surrounding noise gets quieter, but still is greater than silence it will change to something like 110. Measuring these changes by the millisecond allowed me to display the changing volumes and sounds of the music. One of the chips measures the increases in volume, while the other chip display the decreases in volume. These combined act similarly to a spectrum analyzer. 

## SW-420 Vibration Sensor

![SW-420](https://github.com/SamuelBonnell/Spectrum-Analyzer-/blob/master/Images/2494.jpg)

> This sensor detects vibrations to the chip itself. It has a cylinder at the end of the chip that detects the frequency of all vibrations. I used this to attach to the subwoofer in order to specifically detect when their is base. Since it also senses the frequency of the vibrations, it allows for me to know how much bass is in the music and then display that through the LED lights. The more it is vibrating the more bass there is; this contributes to the total affect of the spectrum analyzer.

### OTHER PARTS
* Wires(Male-Male & Male-Female)
* 220 ohm resistors
* 3 breadboards
* LED lights
* Glass Tubes (new)
* Base for system (new)

# New Additions
## Raspberry Pi DC Brushless Cooling Fan

![Fan](https://github.com/SamuelBonnell/Spectrum-Analyzer-/blob/master/Images/a44d9aac-0d93-4404-a8ff-63b4bed75db7.jpg)

> These fans are not PWM fans, so they only have on and off, they do not have varying speeds. I originally wanted speed controlled fans, but they never came in the mail so I had to settle with these as a last option. They are not very strong, but demonstrate how they could be used if I had the fans I originally wanted. They only connect to ground and an digital output pin so they are simple to use. They are controlled by the vibration sensor.

##KY-008 Laser Dot Diode

![Laser](https://github.com/SamuelBonnell/Spectrum-Analyzer-/blob/master/Images/img_9415_1.jpg)

> Since there were complications to the fans I included these to add to the embedded system. They interact with the one of the microphone chips. They have three pins in order to control them, but only two are needed. One for the ground and the other takes a digital output pin in order to turn on and off. Fairly powerful laser emitted for being so small.