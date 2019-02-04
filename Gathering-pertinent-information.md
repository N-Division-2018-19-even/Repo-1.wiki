### The need statement given to us is sorting machine which should sort different colors and different sizes.As per the information we got from different websites of internet we got know that there are sorting machines which sort the different colors,but we didn't find any sorting machine related to the size sorting. As we are here to explore the new things, a project of designing sorting machine which sorts the objects based on both colors and sizes.

## Existing solutions:
There are some sorting machines available with sort only different color like seed sorting machine.
* Physical sorting
* Grain sorting
* Magical marble sorting
* Plastic sorting
* Coin sorting

## DIY projects

* Waste sorting machine[a]
* Automatic coin sorting machine[b]
* Magical marble sorting machine[c]
* Color sorting machine[d]



## Principle of Working:
Color Sorter's working principle is according to the difference of the optical properties of the material, use photoelectric detection technology automatic sorting the heterochromatic granule from raw material.

## Image of existing solution:
![color_sorter](https://user-images.githubusercontent.com/46945742/52101993-137a0800-2604-11e9-8a0a-ada216e860fb.jpg)


 fig.1sorting machine[1]

## Information collected by various sources:
| Sl.no |components/parts | mechanism/working principle identified | links |
| :---: | :-----------------: | :------------------------------------: | :---:|
1|arduino pro mini|micro controller|  https://www.youtube.com/watch?v=pEQDG7iNwKY&feature=youtu.be
2|color sensor TCS 3200|detecting colors|
3|servo motor|to mechanically move the given components|
4|12v adapter|to give power supply|https://howtomechatronics.com/projects/arduino-color-sorter-project/
5|Size sensor|to sort different sizes|https://www.instructables.com/id/Self-sorting-Wooden-Coin-Bank/
6|Mechanical gears|to move the different parts|
7|Jumper wires|to connect components|

## Mechanism of electrical components                    

## 1.Arduino UNO:                                                    
  The Arduino UNO is an open-source microcontroller board based on the Microchip ATmega328P microcontroller and developed by Arduino. The board is equipped with sets of digital and analog input/output (I/O) pins that may be interfaced to various expansion boards (shields) and other circuits.The board has 14 Digital pins, 6 Analog pins, and programmable with the Arduino IDE (Integrated Development Environment) via a type B USB cable. It can be powered by a USB cable or by an external 9 volt battery, though it accepts voltages between 7 and 20 volts. It is also similar to the Arduino Nano and Leonardo. The hardware reference design is distributed under a Creative Commons Attribution Share-Alike 2.5 license and is available on the Arduino website. Layout and production files for some versions of the hardware are also available. "Uno" means one in Italian and was chosen to mark the release of Arduino Software (IDE).The Uno board and version 1.0 of Arduino Software (IDE) were the reference versions of Arduino, now evolved to newer releases.The Uno board is the first in a series of USB Arduino boards, and the reference model for the Arduino platform.The ATmega328 on the Arduino Uno comes preprogrammed with a bootloader that allows uploading new code to it without the use of an external hardware programmer. It communicates using the original STK500 protocol. The Uno also differs from all preceding boards in that it does not use the FTDI USB-to-serial driver chip. Instead, it uses the Atmega16U2 (Atmega8U2 up to version R2) programmed as a USB-to-serial converter.                                                    



![arduino](https://user-images.githubusercontent.com/46950879/52070195-48577200-25a6-11e9-87be-e1fd8fb60ee9.PNG)


fig.2 Arudino Uno[2]

## 2.Jumping wires:

Stranded 22AWG jump wires with solid tips.
A jump wire (also known as jumper wire, or jumper) is an electrical wire, or group of them in a cable, with a connector or pin at each end (or sometimes without them – simply "tinned"), which is normally used to interconnect the components of a breadboard or other prototype or test circuit, internally or with other equipment or components, without soldering.        



![jumping wire](https://user-images.githubusercontent.com/46950879/52070773-99b43100-25a7-11e9-8f47-0f97270893aa.PNG)

## 3.DC Geared motor:
A geared DC Motor has a gear assembly attached to the motor. The speed of motor is counted in terms of rotations of the shaft per minute and is termed as RPM .The gear assembly helps in increasing the torque and reducing the speed. Using the correct combination of gears in a gear motor, its speed can be reduced to any desirable figure. This concept where gears reduce the speed of the vehicle but increase its torque is known as gear reduction.[30]. A coil of wire with a current running through it generates an electromagnetic field aligned with the center of the coil. The direction and magnitude of the magnetic field produced by the coil can be changed with the direction and magnitude of the current flowing through it. A simple DC motor has a stationary set of magnets in the stator and an armature with one or more windings of insulated wire wrapped around a soft iron core that concentrates the magnetic field. The windings usually have multiple turns around the core, and in large motors there can be several parallel current paths. The ends of the wire winding are connected to a commutator. The commutator allows each armature coil to be energized in turn and connects the rotating coils with the external power supply through brushes.                                   
                  
![image](https://user-images.githubusercontent.com/46950879/52071806-c10bfd80-25a9-11e9-9715-0966c8674cb4.png)
 

## 4.Color Sensor
* The colors within the scanned color range are then detected. Scan function Color sensors operate according to the energetic reflection principle, whereby the partial spectra of red, green and blue are evaluated separately.The switching output is activated if the color values are within the defined tolerance range.
	
![download 2](https://user-images.githubusercontent.com/46948960/51990680-8f266880-24cf-11e9-9a28-7fca0cd5f331.jpg)

## 5.Servo Motors
* A servo consisits of a motor(DC or AC),a potentiometer,gear assembly and a controlling circuit.
* A servo motor is an electrical device which can push or rotate an object with precision.

![download 1](https://user-images.githubusercontent.com/46948960/51990656-86ce2d80-24cf-11e9-9ff8-d9cb7341029a.jpg)

## 6.Actuators
* An actuator is a motor that converts energy into torque which than moves or controls a mechanism or a sysytem into which it has been incorporated.
* An actuator typically runs on electirc or pressure.

![download](https://user-images.githubusercontent.com/46948960/51993918-c0099c00-24d5-11e9-8f07-7351aa4f0b86.jpg)

## 7.Battery
* A battery works on the oxidation and reduction reaction of an electrolyte with metals. ... As a result of the oxidation reaction, one electrode gets negatively charged called cathode and due to the reduction reaction, another electrode gets positively charged called anode.

![download 3](https://user-images.githubusercontent.com/46948960/51992074-5fc52b00-24d2-11e9-89b9-83f0ee42b594.jpg)

## 8.Breadboard
* A breadboard is a solderless device for temporary prototype with electronics and test circuit designs. Most electronic components in electronic circuits can be interconnected by inserting their leads or terminals into the holes and then making connections through wires where appropriate.

![download 5](https://user-images.githubusercontent.com/46948960/52073604-ed297d80-25ad-11e9-8970-4f88180f9f11.jpg)


## Cost estimation for the existing solution:
There are no color sorting machines avaliable for sale they all are specified in something(seed,notes or coins)
and they all cost above 6000/-

Other references:
* [b].https://youtu.be/3WaSKs4ajwY
* [c].https://www.instructables.com/id/Magical-Marble-Sorting-Machine/
* [d].https://youtu.be/pEQDG7iNwKY
* 1.https://reference.wolfram.com/language/ref/device/Arduino.html
* 2.https://www.robotshop.com/ca/en/tcs3200-color-sensor-module.html
* 3.https://www.amazon.in/Robodo-Electronics-Tower-Micro-Servo/dp/B00MTFFAE0
* 4.https://www.robotshop.com/community/tutorials/show/basics-how-do-i-choose-an-actuator
* 5.https://www.toolstation.com/duracell-plus-power-battery/p43934
* 6.https://www.adafruit.com/product/64
