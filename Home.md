## 1. Introduction
Welcome! In this project, we will build a car that moves on its own. It can detect obstacles in its path and stop to prevent collision. On detecting an obstacle, the car not only stops but tries to find another way by reversing and turning.

---

## 2. Items you should have
| Name     | How it looks like     |
| :------------- | :------------- |
| Wheels + motor (4)       | ![](https://github.com/skyrockprojects/safely-please/blob/master/images/TTTyre.jpg)       |
| AA*4 Battery holder (2)       | ![](https://github.com/skyrockprojects/safely-please/blob/master/images/4-x-aa-battery-holder.jpg)       |
| L298N (1)      | ![](https://github.com/skyrockprojects/safely-please/blob/master/images/L298N.jpg)       |
| HC-SR04 sensor (1)       | ![](https://github.com/skyrockprojects/safely-please/blob/master/images/HC-SR04.jpg)       |
| Bread Board (1)       | ![](http://img.dxcdn.com/productimages/sku_121534_2.jpg)       |


---

## 3. Overview of how the car works
* Car uses sonar to detect distance of objects in front of it.
* The distance is read by Arduino
* If distance is greater than threshold, Arduino orders L298N to start motors that rotate the wheels.
* If distance is smaller than threshold, Arduino orders L298N to stop and reverse the direction of motors and then turn.
* __How does it turn?__: To turn right, rotate front+rear right wheels forward and front+rear left wheels backwards. Do the opposite to turn left.

---

## 4. Assigning roles to items

There are three components which run the car:

1. **HC-SR04 Sensor**: Gets input from surroundings. **All decision making is based on this input**
2. **Piece of code**: All the logic that deals with what to do based on input in step 1 is written in Arduino code (`.ino` files)
3. **L298N**: The micro-controller that controls the motors attached to wheels. **It gets instructions from the piece of code in step 2**

| Action     | Who does it?     |
| :------------- | :------------- |
|    Detect distance of objects in front of it    |    HC-SR04 sensor    |
|    Distance is read by Arduino    |    Piece of code    |
|    If distance is greater/smaller than threshold, rotate wheels forward/backward     |    L298N + Piece of code     |
|    Turn left/right    |    L298N + Piece of code    |


Here's how the flow looks like:

**HC-SR04 sensor → Arduino → Logic in `.ino` file(s) → Arduino → L298N → Motors → Wheels**

---

## 5. Assembling everything together

#### 5.1 HC-SR04 sensor → Arduino
HC-SR04 has four pins (VCC, Trig, Echo, GND or Ground) which are connected to Arduino like so:

| HC-SR04 pin | Connected to Arduino pin     |
| :------------- | :------------- |
| VCC       | VCC       |
| GND       | GND       |
| Trig       | Digital Pin 8       |
| Echo       | Digital Pin 9       |

#### 5.2 Arduino → Logic in `.ino` file(s) → Arduino
Arduino can talk to `.ino` files via Arduino IDE. You should have Arduino IDE installed on your laptop for this project. Once the code in `.ino` file(s) is written, it needs to be uploaded to the Arduino device. Once that's done, it will start executing the code.

#### 5.3 Arduino → L298N
| Arduino Pin | L298N Pin     |
| :------------- | :------------- |
| 5       | ENA       |
| 2       | IN1       |
| 3       | IN2       |
| 4       | IN3       |
| 7       | IN4       |


#### 5.4 L298N → Motors
Here's how L298N connects to the four motors:
![](https://filderbaer.files.wordpress.com/2014/12/figure-5-1-l298n.png)

Image source: https://filderbaer.files.wordpress.com/2014/12/figure-5-1-l298n.png

Two pins from MotorA are connected to left wheels (front and rear).
Two pins from MotorB are connected to right wheels (front and rear).

#### 5.5 Motors → Wheels
Motors are mechanically connected to the wheels.

---

## 6. Writing the code

What does our code do? It does the following:

1. Specifies pin modes of Arduino so that it knows which pin gives input from HC-SR04 sensor and which pin connects to L298N.
2. Reads input from pin connected to HC-SR04 sensor.
3. Decides what to do based on the input value.
4. Sends instruction to Arduino pins connected to L298N.

Let's take a look at each step in detail:



---

## 7. Running the car
