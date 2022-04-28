# Hand Controllable Wireless Robot Car

## Team Members: 
#### Teddy Lambert and John Nguyen

## Project Overview  
The goal of the project is to have a wirelessly controllable 2-wheel robot. The robot will also have smart scalable collision detection, allowing the user full driving ability without fear of crashing. For wireless communication, XBee S1 radio modules are used. The system is broken into two main parts: The Control Glove and the Car.

### Control Glove
The Control Glove is used to drive and activate I/O devices on the car. An mbed, along with an IMU, XBee S1, 5-way switch, and flex potentiometer are affixed to a glove. The IMU detects the tilt/accelerometer reading of the user's hand, and uses the value to determine the driving direction (forward, backward, turn left, turn right). The flex potentiometer is taped to the index finger of the glove, and the value determines the speed (tighter fist = faster speed). Therefore, by tilting and/or making a fist with your hand, the user can move the robot. The 5-way switch is used to trigger various I/O devices. Clicking the switch will beep a horn on the car, and clicking left and right will turn on the left and right turn signals respectively. These control instructions will be sent to the robot using the XBee. All of this operation is controlled using the mbed RTOS.

<img src="https://user-images.githubusercontent.com/13473151/165199437-85c3db04-9af2-406a-9c86-2469a945d428.JPG" width="302" />

### Car
The 2-wheel car drives and turns on the I/O devices as commanded from the Control Glove. For the construction of the car, the Sparkfun Shadow Chassis was used. Attached to the chassis is an mbed, XBee, motors + motor driver, RPG, ToF sensor, speaker, photocell, and various LEDs. The XBee will read any control or I/O instructions from the Control Glove and relay the corresponding motor or I/O commands to the various devices. The ToF sensor will be used for front collision detection. If the robot is within X distance of a barrier it will automatically stop movement and back up slightly. The value of X will be set by the RPG so that the user can control how closely the robot should be allowed to get to barriers. The photocell will be used to detect low light conditions, and automatically turn on the headlights if needed. The other LEDs are used for turn signals, backup lights, and brake lights. All of this operation is controlled using the mbed RTOS.

<img src="https://user-images.githubusercontent.com/13473151/165199980-4f83688d-c45f-4fb6-87a5-cca78719b35d.JPG" width="302" />

#### Control Opcodes
|            Command             |     Opcode     |
| ------------------------------ | -------------- |
| Stop Motors                    | '00'           |
| Move Forward Slow/Medium/Fast  | 'F1'/'F2'/'F3' |
| Move Backward Slow/Medium/Fast | 'B1'/'B2'/'B3' |
| Turn Left Slow/Medium/Fast     | 'L1'/'L2'/'L3' |
| Turn Right Slow/Medium/Fast    | 'R1'/'R2'/'R3' |
| Horn                           | 'H1'           |
| Left Turn Signal               | 'TL'           |
| Right Turn Signal              | 'TR'           |

## Parts List

### Control Glove:
- mbed LPC1768

<img src="https://a.pololu-files.com/picture/0J3125.1200.jpg?28bb58b9f86b823615475f062ba3ed2b" width="120" />

- XBee S1 (Coordinator)

<img src="https://cdn.sparkfun.com//assets/parts/1/8/2/0/08665-00.jpg" width="120" />

- XBee Breakout Board

<img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTzhIMxgCB5fzArZDMLX5PRlAlPj6LoWfLRhw&usqp=CAU" width="120" />

- LSM9DS1 IMU

<img src="https://cdn.sparkfun.com//assets/parts/1/1/6/3/3/13944-01.jpg" width="120" />

- Flex Potentiometer + 10kOhm resistor

<img src="https://d12elhfsqslwlk.cloudfront.net/pub/media/catalog/product/cache/554e5ee46389e28ce15edd05c0f0dce1/S/-/S-10264-01-S.jpg" width="120" />
<img src="https://www.spikenzielabs.com/Catalog/images/medium/LabsImages/RES10K_MED.jpg" width ="120" />

- 5-Way Switch

<img src="https://cdn.sparkfun.com//assets/parts/6/7/2/4/11187-01a.jpg" width="120" />

- 4 AA Battery Pack

<img src="https://cdn.sparkfun.com//assets/parts/3/8/9/9/09835-01a.jpg" width="120" />

- Barrel Jack Adapter

<img src="https://image.made-in-china.com/2f0j00tqsUocSPCCbz/2-1mm-Breadboard-Friendly-DC-Barrel-Power-Jack-Connector-for-Raspberry-Pi.jpg" width="120" />

- Breadboard

<img src="https://m.media-amazon.com/images/I/615H1lKSM4L._SL1200_.jpg" width="120" />

- Jumper wires

<img src="https://m.media-amazon.com/images/I/414Fn43RXVL._AC_.jpg" width="120" />

### Car:
- mbed LPC1768

<img src="https://a.pololu-files.com/picture/0J3125.1200.jpg?28bb58b9f86b823615475f062ba3ed2b" width="120" />

- XBee S1 (End Point)

<img src="https://cdn.sparkfun.com//assets/parts/1/8/2/0/08665-00.jpg" width="120" />

- XBee Breakout Board

<img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTzhIMxgCB5fzArZDMLX5PRlAlPj6LoWfLRhw&usqp=CAU" width="120" />

- VL53L0X ToF Sensor

<img src="https://cdn1.botland.store/97561-large_default/vl53l0x-time-of-flight-i2c-distance-sensor-adafruit-3317.jpg" width="120" />

- Speaker

<img src="https://www.parts-express.com/SSP%20Applications/PartsExpress@SuiteCentric/SCA%202019.1/img/299-016_HR_0.default.jpg?resizeid=104&resizeh=600&resizew=600" width="120" />

- 2N2222 Transistor + 1kOhm resistor

<img src="https://cdn3.volusion.com/btfzd.umflq/v/vspfiles/photos/150-2.gif?v-cache=1462217576" width="120" />
<img src="https://www.spikenzielabs.com/Catalog/images/medium/LabsImages/RES1K_MED.jpg" width="120" />

- LEDs (various colors x10) + 330 Ohm resistors (x10)

<img src="http://www.ledsupply.com/blog/wp-content/uploads/2016/06/17-300x250.jpg" width="120" />
<img src="https://5.imimg.com/data5/RG/WR/MY-2197165/wire-type-transformer-500x500.jpg" width="120" />

- Sparkfun Shadow Chassis

<img src="https://cdn.sparkfun.com//assets/parts/1/0/5/6/0/13301-Action01.jpg" width="120" />

- 65 mm Hobby Motor Rubber Tire x2

<img src="https://www.kr4.us/thumbnail.asp?file=https://d2kmb61w1swc5t.cloudfront.net/images/13259-03.jpg&maxx=50&maxy=0" width="120" />

- Hobby Gearmotor x2

<img src="https://cdn.sparkfun.com//assets/parts/1/0/5/6/1/13302-01b.jpg" width="120" />

- Rotary Pulse Generator

<img src="https://cdn.sparkfun.com//assets/parts/7/9/3/3/11722-05.jpg" width="120" />

- Dual H-Bridge Motor Driver

<img src="https://cdn.sparkfun.com//assets/parts/1/2/4/8/2/14450a-01.jpg" width="120" />

- Phototransistor + 10kOhm Resistor

<img src="https://cdn.sparkfun.com//assets/parts/2/4/6/2/09088-02-L.jpg" width="120" />
<img src="https://www.spikenzielabs.com/Catalog/images/medium/LabsImages/RES10K_MED.jpg" width ="120" />

- 4 AA Battery Pack

<img src="https://cdn.sparkfun.com//assets/parts/3/8/9/9/09835-01a.jpg" width="120" />

- Barrel Jack Adapter

<img src="https://image.made-in-china.com/2f0j00tqsUocSPCCbz/2-1mm-Breadboard-Friendly-DC-Barrel-Power-Jack-Connector-for-Raspberry-Pi.jpg" width="120" />

- Breadboard

<img src="https://m.media-amazon.com/images/I/615H1lKSM4L._SL1200_.jpg" width="120" />

- Jumper wires

<img src="https://m.media-amazon.com/images/I/414Fn43RXVL._AC_.jpg" width="120" />



## Wiring

### Control Glove:

<img width="900" alt="Picture2" src="https://user-images.githubusercontent.com/13473151/165202568-09a32fe2-5eac-42d5-8b4d-eb5695c90204.png">


### Car:

<img width="900" alt="Picture3" src="https://user-images.githubusercontent.com/98547699/165207024-c7c89e75-264d-4a2d-9645-2d527b72fbd2.PNG">

**Note:** We noticed that with just the battery pack connected to the Vin pin, the mbed doesn't have _quite_ enough power to drive all of the components. For small-scale driving tests, we recommend also plugging the micro USB into the mbed (from a computer) to provide it the little extra power it needs.

## XBee Setup

Both XBee devices must be configured properly before they will be able to successfully communicate with each other. The following are the steps required to correctly configure the devices.

### Parts Needed:
- [XCTU Software](https://hub.digi.com/support/products/xctu/)
- XBee S1 x2

<img src="https://cdn.sparkfun.com//assets/parts/1/8/2/0/08665-00.jpg" width="120" />

- XBee Explorer

<img src="https://cdn.sparkfun.com//assets/parts/7/8/6/5/11697-01b.jpg" width="120" />

### Configuration

After installing XCTU fire up the software, plug one of the XBee modules into the Explorer, and plug the USB explorer into the computer. It doesn't matter which XBee you program first, just know you will need to program one as the Coordinator and one as the End Point. The Coordinator will go on the Control Glove, and the End Point on the Car. Mark the XBee modules somehow so you don't forget which is configured as which!

1. Click on the "Discover Devices" button, and add the XBee serial device that shows up. The normal port parameters should be fine
<img width="300" alt="XBee_discover_devices" src="https://user-images.githubusercontent.com/13473151/165208032-80a7ed64-87a1-4ee3-b65f-a4f378bbdf51.png">

2. A configuration screen that looks similar to the one below should appear. 
<img width="300" alt="XBee_config" src="https://user-images.githubusercontent.com/13473151/165208257-f40eae19-6208-4891-871d-bb0beaf6f66f.png">

There are a few main parameters we will be changing: 

- **CH Channel:** This is the unique channel ID that the XBees communicate on. It can be any arbitrary value between 0x0 and 0xFFFF, however **it must be the same on both XBees**. I chose "0xC".

- **ID PAN ID:** This is another unique ID the XBees use. Again, it can be any arbitrary numerical value however **it must be the same on both XBees**. I chose "4180".

- **DH Destination Address High, DL Destination Address Low, MY My Address:** These values determine which other devices the current XBee can communicate with. For example, if DH = 0 and DH = 1, that XBee could only communicate with another XBee that has its MY = 1.
For our system, the following configuration will suffice:

|       | End Point | Coordinator |
| ----- | --------- | ----------- |
| DH    | 0        | 0 |
| DL    | 0        | 1 |
| MY    | 1        | 0 |

- **CE Coordinator Enable:** This value determines which XBee is used as the Coordinator (can send data) and which is used as the End Point (can only receive data). On the Coordinator, select the "Coordinator" option. On the End Point, select the "EndUser" option.

- **Baud Rate:** This is the baud rate that will be used for the mbed to communicate with the XBee modules. Make sure it is set to 9600 on both devices.

After all of these settings have been changed, click the "Write" button to save the changes to the XBee.

Once both boards have been configured, you're ready to get them talking!



## Software

All of the mbed software and libraries can be found in the code tab of this repository. The below-linked pages contain the `main.cpp` programs for each system:

Control Glove Code: [[Control Glove Code]]

Car Code: [[Car Code]]

## Demo
Click on the thumbnail below to watch the demo on YouTube

[![Demo Video](http://img.youtube.com/vi/x4eUlWegy00/0.jpg)](http://www.youtube.com/watch?v=x4eUlWegy00 "Video Title")


