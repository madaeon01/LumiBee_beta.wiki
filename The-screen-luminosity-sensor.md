The screen luminosity sensor is an Arduino - based sensor for measuring the luminosity of the screen of your smarthpone. You should build this before the LumiBee, so you can test your phones' display and see if it is good for daylight resin 3D Printing.

<a href="https://ibb.co/CWQ12ST"><img src="https://i.ibb.co/1bTv64w/img-Luminosity-tester-01.jpg" alt="img-Luminosity-tester-01" border="0"></a>

<a href="https://ibb.co/KbTJVDH"><img src="https://i.ibb.co/pbYS4Qp/img-Luminosity-tester-02.jpg" alt="img-Luminosity-tester-02" border="0"></a>

To create your own screen luminosity sensor , download the file "SensorLuminosityDisplayTester.ino".
To build it, connect 3 LDR resistors. Connect them using 4.7 Kohm resistor as in this scheme:
<a href="https://ibb.co/KbTJVDH"><img src="https://maker.pro/storage/rxLovpz/rxLovpzpwzU9Nfo3lCQLFSifq9YqPH77iOAxS7uF.jpeg" alt="img-Luminosity-tester-02" border="0"></a>

I added also an Oled tiny display and a 9V battery with on-off switch so I it is standalone.
Measurements must be done with a white image on the phone's screen, set in manual control of brightness, set to max.

Below are some example of screen brigthness:
* PC screen: 350-365
* Samsung S6 edge plus: up to 520 with max brightness in manual mode, with a small smd led over the ambient brightness sensor of the phone
* Samsung S6 edge plus: 430-450 with max brightness in manual mode.
* Oppo Reno 2: 360
* Ipad 3 mini: 345

