The hardware is based upon the Elegoo Smart Robot Car Kit V2.0 chassis and the Raspberry Pi 3.

# Components list

* Chassis: [[Elegoo Smart Robot Car Kit|https://www.amazon.de/Elegoo-Baukasten-Ultraschallsensor-Bluetooth-Erwachsene/dp/B07474MMB5/]]. I used v2.0, currently the third version is available.

* Computing unit: [[Raspberry Pi 3 Model B|https://www.amazon.de/gp/product/B01CD5VC92]] with the [[the case|https://www.amazon.de/gp/product/B01DX40YO6]]

* Perception: [[ELP USB Camera with Fisheye lens|https://www.amazon.de/gp/product/B018VJMYJQ/]]

* Manual control: [[Xbox 360 pad|https://www.amazon.de/gp/product/B003VD56KC]] and the corresponding [[receiver|https://www.amazon.de/gp/product/B00X9V0FCA]]

* Framework for the camera and the powerbank: Eitech construction pieces: [[one|https://www.amazon.de/gp/product/B0009GV5CC]], [[two|https://www.amazon.de/gp/product/B0009GV5AE]], [[three|https://www.amazon.de/gp/product/B0009GV5AO]], [[four|https://www.amazon.de/gp/product/B0009GV5AY]].

* [[Female to female jumper wire cables|https://www.amazon.de/gp/product/B00WEC1P1K]] to connect the Raspberry Pi to the motors controller

* [[Powerbank|https://www.amazon.de/gp/product/B00F5Q4F0U]] to power up the brain of the system (RPi).

* [[TP-Link USB WiFi adapter|https://www.amazon.de/TP-Link-TL-WN725N-Adapter-150Mbit-geeignet/dp/B008IFXQFU]] for the RPi. The RPi 3 Model B has a built-in WiFi antenna, but I found it unsatisfactory. Besides that, I employed the second adapter to create an on-board wifi access point. 

I also purchased the [[Elegoo Electronic Fun Kit|https://www.amazon.de/gp/product/B01J79YG8G]]. While it is not required for the car itself, I found it very useful for debugging.

NB: this model of a RC car is far from being optimal. If I were building it again, I would not choose a chassis with the differential drive, since it is very slow in turns. Instead, I would use normal turning wheels, something like [[Adeept Smart Car Kit|https://www.amazon.de/Adeept-NRF24L01-Wireless-Robotics-Guidebook/dp/B06XF5J52J]].

Besides that, the powerbank I listed here is too heavy and too powerful for it. Something lighter and cheaper is definitely worth to use.

And, of course, don't forget about [[Donkey|http://docs.donkeycar.com/guide/build_hardware/]].

# Chassis Assembly

First, follow the [Elegoo assembly guide](https://github.com/kometa-triatlon/roborace_elegoo/wiki/files/Assemble.The.Car.pdf) to put the chassis base together. But bear in mind that you'll need only a small part of what described in the original guide. Use it only to mount the motors and the L298N controlled onto the lower plate, and to mount the battery holder onto the upper one. No ultrasonic sensor, Arduino, line tracking modules, servos needed: We replace it with Raspberry Pi and the camera.

Connect six female to female jumper wires to the L298N inputs. These wires will be connected to the RPi GPIO pins later. Fix the Xbox receiver somewhere on the lower plate: 

[[/images/inside_view.jpg|Lower plate]]

Then, fix the RPi at the upper plate:
[[/images/main_view_noframe.jpg|Upper plate]]

Connect the wires from the L298N motor controller to the RPi GPIO pins as following: 

```
ENA -> BCM pin 26
ENB -> 16
IN1 -> 17
IN2 -> 27
IN3 -> 22
IN4 -> 24
```

I use the BCM notation, which does not correspond to the physical pin numbering. Thus, BCM pin 26 corresponds to the physical pin 37: https://pinout.xyz/pinout/pin37_gpio26. See [[this webpage|https://pinout.xyz/pinout/]] for the detailed pinout of the Raspberry Pi. You can use another pins, but you'll need to adjust the code of [[xbox-controlled.py|https://github.com/kometa-triatlon/roborace_elegoo/blob/master/xbox-controlled.py]] and [[model-controlled.py|https://github.com/kometa-triatlon/roborace_elegoo/blob/master/model-controlled.py]] then. 


Also, do not forget to connect the [[RPi ground pin|https://pinout.xyz/pinout/ground]] to the battery pack ground wire. 

Now, you're ready to build up the carrier framework for the camera and the power bank:

[[/images/main_view_no_power.jpg|Almost ready]]

[[/images/top_view_no_power.jpg|Almost ready]]

Finally, connect the USB wires to the RPi, stick the wifi adapter in, and you're done:

[[/images/front_view.jpg|Front view]]

[[/images/rear_view.jpg|Rear view]]

[[/images/main_view2.jpg|Main view]]
