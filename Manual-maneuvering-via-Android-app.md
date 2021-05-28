## Description

The car should be maneuvered manually by a user via a joystick in the app. The joystick allows the user to control the speed depending on how far out it is moved, which makes adjusting the speed simple and also would assist in situations where precise movements are necessary. Along with speed controls, the user is also able to change the direction of the car by using the joystick. 

## Functional Requirements

* The car should stop when the user releases the joystick via the app.
* The car should be able to move forwards and backwards when the car receives an instruction from the user via the app.
* The car should be able to move left and right when the car receives an instruction from the user via the app.
* The car should be able to move forwards, backwards, left and right at different speeds determined by the instructions from the user via the app.
* The car’s acceleration should be determined by how far out the joystick is pushed by the user via the app.


## Non-Functional Requirements
* The car should react to instructions from the app in less than one second.
* The car should stop in less than half a second when instructed by the user via the app

## Example
The medical staff member needs to deliver medicine to a patient's room. The medical staff member moves the joystick forward and to the edge, which makes the Medcar begin to move forward at 60% of its maximum speed. The car has to make a sharp left, so the medical worker moves the joystick to the left, and also moves the joystick away from the edge. The Medcar then starts to maneuver left, and also reduces its speed. The medical staff member arrives at the intended location, and releases the joystick. This results in the Medcar coming to a halt.

*****

<p align="center">
    <img src="https://github.com/DIT112-V21/group-04/blob/FinalizeReadme/Documentation_GIFS/ManualManeuvering.gif" height="500">
</p>