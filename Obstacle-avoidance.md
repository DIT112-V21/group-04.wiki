## Description

Using an ultrasonic sensor and Infrared sensor, the Medcar should avoid obstacles that are about 30cm in front and behind it. In a hospital setting, the car will have to travel down (potentially tight) corridors with medical workers and patients also walking around. Implementing obstacle avoidance to the front and the back of the car, may prevent/reduce the risk of the car colliding and potentially being damaged/injuring medical staff and patients. 


## Functional Requirements 

* The car should be able to move in the opposite direction from the detected obstacle.
* The system should be able to work in ambient light or complete darkness.
* The system should alert the driver when an obstacle has been detected via an on-screen popup in the app.
* The system should vibrate the drivers phone when an obstacle has been detected.
* The car, when driving forwards, should stop when an obstacle is detected at a distance of about 30cm.
* The car, when driving backwards, should stop when an obstacle is detected at a distance of about 30cm.
* The car should not be able to drive faster than 60% of its maximum speed, so that it can stop in time when an obstacle is detected.

## Non-Functional Requirements

* The car should stop 100% of the time when an obstacle is detected.
* The system/car should alert the driver 100% of the time when an obstacle is detected
* The system/car should vibrate the drivers phone/app 100% of the time when an obstacle is detected


## Example

A medical staff member is currently manually maneuvering the Medcar. The medical staff member takes a wrong turn and ends up in a dead end. The sensor detects an obstacle (wall) that is 30cm away from the Medcar. The car then starts to break and comes to a stop, avoiding the obstacle. The medical staff member's phone is then vibrated, and they also receive a popup notification on the app. The medical staff member tries to drive forward again, but the Medcar does not move forward and another vibration/on-screen pop up occurs. The medical staff member then maneuvers the car to drive backwards, and can afterwards continue to drive the Medcar to the intended destination.

