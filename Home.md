## 1. Introduction
Welcome! In this project, we will build a car that moves on its own. It can detect obstacles in its path and stop to prevent collision. On detecting an obstacle, the car not only stops but tries to find another way by reversing and turning.

---

## 2. Items you should have
| Header One     | Header Two     |
| :------------- | :------------- |
| Wheels + motor (4)       | ![](https://github.com/skyrockprojects/safely-please/blob/master/images/TTTyre.jpg)       |
| AA*4 Battery holder (2)       | ![](https://github.com/skyrockprojects/safely-please/blob/master/images/4-x-aa-battery-holder.jpg)       |
| L298N (1)      | ![](https://github.com/skyrockprojects/safely-please/blob/master/images/L298N.jpg)       |
| HC-SR04 sensor (1)       | ![](https://github.com/skyrockprojects/safely-please/blob/master/images/HC-SR04.jpg)       |
| Bread Board (1)       | ![](http://img.dxcdn.com/productimages/sku_121534_2.jpg)       |


---

## 3. Overview of how the car works
* HC-SR04 sensor uses sonar to detect distance of objects in front of it.
* The distance is read by Arduino
* If distance is greater than threshold, Arduino orders L298N to start motors that rotate the wheels.
* If distance is smaller than threshold, Arduino orders L298N to stop and reverse the direction of motors and then turn.
* __How does it turn?__: To turn right, rotate front+rear right wheels forward and front+rear left wheels backwards. Do the opposite to turn left.

---

## 4. Assigning roles to items


## 5. Connecting different items together


## 6. Assembling everything together


## 7. Writing the code


## 8. Running the car
