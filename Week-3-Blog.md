# [Lab: Tone Output Using An Arduino](https://itp.nyu.edu/physcomp/labs/labs-arduino-digital-and-analog/tone-output-using-an-arduino/)

## Connect the Sensors and the Speaker

<p align="center">
 <img src="https://github.com/Cb2116/Fall-2021-Physical-Computing-Sec.3/blob/main/images%20week3/IMG_7932%202.jpg">
</p>

## Check the sensor input range

<p align="center">
 <img src="https://github.com/Cb2116/Fall-2021-Physical-Computing-Sec.3/blob/main/images%20week3/range%202.png" width="700" height="500">
 <img src="https://github.com/Cb2116/Fall-2021-Physical-Computing-Sec.3/blob/main/images%20week3/range%201.png" width="700" height="500">
</p>

**Minimum: 0**

**Maximum: 31**

## Play Tones

<p align="center">
 <img src="https://github.com/Cb2116/Fall-2021-Physical-Computing-Sec.3/blob/main/images%20week3/Play%20Tones.png" width="500" height="500">
</p>

**By changing the variables in the map() and delay(), I can change the pitch of the speaker.**

## Play it Loud

<p align="center">
 <img src="https://github.com/Cb2116/Fall-2021-Physical-Computing-Sec.3/blob/main/images%20week3/IMG_7933%202.jpg">
</p>

**The speaker volume is increased by adding a transistor.**

# [Lab: Servo Motor Control with an Arduino](https://itp.nyu.edu/physcomp/labs/labs-arduino-digital-and-analog/servo-motor-control-with-an-arduino/)

## Connect an Analog Input Sensor and a Servo

<p align="center">
 <img src="https://github.com/Cb2116/Fall-2021-Physical-Computing-Sec.3/blob/main/images%20week3/IMG_7931%202.jpg">
</p>

## Program the Microcontroller

<p align="center">
<img src="https://github.com/Cb2116/Fall-2021-Physical-Computing-Sec.3/blob/main/images%20week3/Microcontroller.png" width="500" height="500">
<img src="https://github.com/Cb2116/Fall-2021-Physical-Computing-Sec.3/blob/main/images%20week3/1%202.GIF">
</p>

## Conclusion

I found that increasing the initial range of the sensor in the map() will make the initial state of the RC Servomotor more stable after power-on. The last variable in the map() can control the maximum angle of rotation of the RC Servomotor.

## In Class

1. If the delay exceeds 30ms, use `int interval = 10;`

2. tone(pin, frequency, duration)