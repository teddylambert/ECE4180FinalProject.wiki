# Hand Controllable Wireless Robot Car

## Team Members: 
#### Teddy Lambert and John Nguyen

## Project Overview  
The goal of the project is to have a wirelessly controllable 2-wheel robot. The robot will also have smart scalable collision detection, allowing the user full driving ability without fear of crashing. For wireless communication, XBee S1 radio modules are used. The system is broken into two main parts: The Control Glove and the Car

### Control Glove
The control glove is used to drive and activate I/O devices on the car. An mbed, along with an IMU, XBee S1, 5-way switch, and flex potentiometer are affixed to a glove. The IMU detects the tilt/accelerometer reading of the user's hand, and use the value to determine the driving direction (forward, backward, turn left, turn right). The flex potentiometer is taped to the index finger of the glove, and the value determines the speed (tighter fist = faster speed). Therefore, by tilting and/or making a fist with your hand, the user can move the robot. The 5-way switch will be used to trigger various I/O devices. Clicking the switch will beep a horn on the car, and clicking left and right will turn on the left and right turn signals respectively. These control instructions will be sent to the robot using the XBee. All of this operation is controlled using the mbed RTOS.

<img src="https://user-images.githubusercontent.com/13473151/165199437-85c3db04-9af2-406a-9c86-2469a945d428.JPG" width="302" />

### Car
The 2-wheel car drives and turns on the I/O devices as commanded from the control glove. For the construction of the car, the Sparkfun Shadow Chassis was used. Attached to the chassis are an mbed, XBee, motors + motor driver, RPG, ToF sensor, speaker, photocell, and various LEDs. The XBee will read in any control or I/O instructions from the control glove and relay the corresponding motor or I/O commands to the various devices. The ToF sensor will used as forward collision detection. If the robot is within X distance of a barrier it will automatically stop movement and back up slightly. The value of X will be set by the RPG so that the user can control how closely the robot should be allowed to get to barriers. The photocell will be used to detect low light conditions, and automatically turn on the headlights if needed. The other LEDs are used for turn signals, backup lights, and brake lights. All of this operation is controlled using the mbed RTOS.

<img src="https://user-images.githubusercontent.com/13473151/165199980-4f83688d-c45f-4fb6-87a5-cca78719b35d.JPG" width="302" />


## Parts List

### Control Glove:
- mbed LPC1768

<img src="https://a.pololu-files.com/picture/0J3125.1200.jpg?28bb58b9f86b823615475f062ba3ed2b" width="120" />

- XBee S1 (Coordinator)

<img src="https://cdn.sparkfun.com//assets/parts/1/8/2/0/08665-00.jpg" width="120" />

- LSM9DS1 IMU

<img src="https://cdn.sparkfun.com//assets/parts/1/1/6/3/3/13944-01.jpg" width="120" />

- Flex Potentiometer + 10kOhm resistor

<img src="https://www.mouser.com/images/sparkfun/images/sen-10264_SPL.jpg" width="120" />

- 5-Way Switch

<img src="https://cdn.sparkfun.com//assets/parts/6/7/2/4/11187-01a.jpg" width="120" />

- 4 AA Battery Pack

<img src="https://cdn.sparkfun.com//assets/parts/3/8/9/9/09835-01a.jpg" width="120" />

- Barrel Jack Adapter

<img src="https://image.made-in-china.com/2f0j00tqsUocSPCCbz/2-1mm-Breadboard-Friendly-DC-Barrel-Power-Jack-Connector-for-Raspberry-Pi.jpg" width="120" />
- Breadboard
- Jumper wires

### Car:
- mbed LPC1768

<img src="https://a.pololu-files.com/picture/0J3125.1200.jpg?28bb58b9f86b823615475f062ba3ed2b" width="120" />

- XBee S1 (Receiver)
- VL53L0X ToF Sensor
- Speaker
- 2N2222 Transistor + 1kOhm resistor
- LEDs (various colors) + resistors, x10
- Sparkfun Shadow Chassis
- 65 mm Hobby Motor Rubber Tire x2
- Hobby Gearmotor x2
- Rotary Pulse Generator
- Dual H-Bridge Motor Driver
- Phototransistor + 10kOhm Resistor
- 4 AA Battery Pack
- Barrel Jack Adapter
- Breadboard
- Jumper wires



## Wiring

### Control Glove:

<img width="900" alt="Picture2" src="https://user-images.githubusercontent.com/13473151/165202568-09a32fe2-5eac-42d5-8b4d-eb5695c90204.png">


### Car:

<img width="900" alt="Picture1" src="https://user-images.githubusercontent.com/13473151/165202289-30fdc2fb-4048-480f-922e-ae8197201ac6.png">


## XBee Setup

## Software

All of the mbed software and libraries can be found in the code tab of this repository. The below-linked pages contain the `main.cpp` programs for each system:

Control Glove Code: [[Control Glove Code]]

Car Code: [[Car Code]]

## Demo



