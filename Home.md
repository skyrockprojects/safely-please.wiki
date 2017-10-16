## 1. Introduction
Welcome! In this project, we will build a car that moves on its own. It can detect obstacles in its path and stop to prevent collision. On detecting an obstacle, the car not only stops but tries to find another way by reversing and turning.

---

## 2. Items you should have
| Name     | How it looks like     |
| :------------- | :------------- |
| Male to female jumper wires (6) | ![](https://github.com/skyrockprojects/safely-please/blob/master/images/image1.JPG) |
| Wheels + motor (4)       | ![](https://github.com/skyrockprojects/safely-please/blob/master/images/TTTyre.jpg)       |
| AA*4 Battery holder without DC outlet       | ![](https://github.com/skyrockprojects/safely-please/blob/master/images/4-x-aa-battery-holder.jpg)       |
| AA*4 Battery holder with DC outlet       | ![](https://github.com/skyrockprojects/safely-please/blob/master/images/image3.JPG)       |
| L298N (1)      | ![](https://github.com/skyrockprojects/safely-please/blob/master/images/L298n_Keyes.jpg)       |
| HC-SR04 sensor (1)       | ![](https://github.com/skyrockprojects/safely-please/blob/master/images/HC-SR04.jpg)       |
| Bread Board (1)       | ![](http://img.dxcdn.com/productimages/sku_121534_2.jpg)       |
| Wires(4r4b) | ![](https://github.com/skyrockprojects/safely-please/blob/master/images/wires.jpg) |
| Screws(3) | ![](https://github.com/skyrockprojects/safely-please/blob/master/images/screws.png) |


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
| VCC       | 5V       |
| GND       | GND       |
| Trig       | Digital Pin 9       |
| Echo       | Digital Pin 8       |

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
| 6       | ENB       |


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

#### 6.1 Specifying pin modes of Arduino

#### Connections between Arduino and L298N
```c++
int IN1=2;
int IN2=3;
int IN3=4;
int IN4=7;
int ENA=5;
int ENB=6;
```

#### Connections between Arduino and Ultrasonic
```c++
int trig = 9;
int echo = 8;
```

#### 6.2 Setting up `pinModes` and `digitalWrites`

This is a one-time setup and is done under `setup()` function like so:

```c++
void setup(){  
  pinMode(ENA,OUTPUT);
  pinMode(ENB,OUTPUT);
  pinMode(IN1,OUTPUT);
  pinMode(IN2,OUTPUT);
  pinMode(IN3,OUTPUT);
  pinMode(IN4,OUTPUT);

  pinMode (trig, OUTPUT);
  pinMode (echo, INPUT);

  Serial.begin(9600);
  digitalWrite(ENA, HIGH);
  digitalWrite(ENB, HIGH);
}
```

#### 6.3 Loop over logic to move/stop/turn car

This needs to be called continuously and is done under `loop()` function like so:

```c++
void loop(){

  //Ultrasonic
  if(Distance()>=40){
    stopMotor(false);
    moveFoward();      
    }
  else if(Distance()<50){
    Serial.println("STOP");
    stopMotor(true);
    delay(20);

    stopMotor(false);
    Serial.println("BACK");
    moveBackward();
    delay(20);
    stopMotor(true);

    Serial.println("DETECT");
    stopMotor(false);
    detect();
    delay(20);
    stopMotor(true);
  }
```

Don't worry if it doesn't make much sense. We need to write code to turn the car left/right or stop it. All of this code is written under different functions like so:

**`Distance()` function**: Calculates distance of car from the obstacle. It sends out a pulse and calculates time taken to receive an echo back.

**`stopMotor(boolean r)` function**: Stops the motor if `r` is `true`.

**`moveBackward()` function**: Moves the wheels backwards.

**`moveFoward()` function**: Moves the wheels forwards.

**`turnLeft()` function**: Moves the left side wheels backwards and right side wheels forward. The `turnRight()` function does the opposite.

#### 6.3.1 Calculating distance

**How does it work?**: The sensor sends out a pulse when `Trig` pin is set to high. The `Echo` pin, upon receiving the echo, is set to high. Once it stops receiving the echo, it is set back to low. Arduino provides a function `pulseIn()` which turns a timer on as soon as `Echo` is set high. The timer turns off once the value changes to low. The function returns the time between the two events.

**Calculating distance from time**: We know the speed of sound and time taken for the sound wave to hit the obstacle and return. Using these two quantities we can calculate the distance of the obstacle from the car.
