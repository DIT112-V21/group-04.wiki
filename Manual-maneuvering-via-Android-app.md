## Description

The car should be maneuvered manually by a user via a joystick in the app. The joystick allows the user to control the speed depending on how far out it is moved, which makes adjusting the speed simple and also would assist in situations where precise movements are necessary. Along with speed controls, the user is also able to change the direction of the car by using the joystick.

## Functional Requirements

* The car in the emulator should stop when the user instructs it via the app.
* The car in the emulator should be able to move forwards and backwards when the car receives an instruction from the user via the app.
* The car in the emulator should be able to move left and right when the car receives an instruction from the user via the app.
* The car in the emulator should be able to move forwards, backwards, left and right at different speeds determined by the instructions from the user via the app.
* The car’s acceleration should be (optionally) determined by the instructions from the user via the app.
* The car should not drive forwards via manual control when an obstacle is detected.
* The car should be able to move backwards when an obstacle is detected in the front.
* The car should be able to detect an obstacle from behind while driving backwards.
* The car should be able to move forwards when an obstacle is detected in the front.

## Non-Functional Requirements
* The car should react to instructions from the app in less than one second.
* The car should stop in less than half a second when instructed by the user via the app
