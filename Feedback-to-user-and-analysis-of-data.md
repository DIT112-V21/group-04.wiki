## Description
The feedback feature is responsible of giving the user of the app the a visual information about the status of the car and the app. It should notify the user if there is an error that have occurred, if there is any information that the user should know and to monitor and analyze the data that could produce such message. The purpose of the feature is to make it clear for the user about what is going on with the car and the app. 

## Functional Requirements
* The system shall notify the user about technical events, for instance connectivity issues, by a green or red display text.
* The system shall provide the user with popup messages when an obstacle has been detected by the Medcar.
* The autonomous driving shall notify the user when autonomous driving is in action and not, by a changing button.
* The system shall provide feedback based on the cars status, such as its speed/direction.
* The system shall provide feedback as phone vibrations when the Medcar detects obstacles.
* The system shall provide feedback if the app is connected or disconnected to the server by having a temporary pop up message.
* The system shall provide feedback to the user when he selects a car so that he does not select the wrong car.

## Non-Functional Requirements
* The system shall provide feedback to the user 100% of the times if the system is connected/disconnected from the server.
* The system shall provide feedback to the user 100% of the times when he selects a car.
* The system shall alert the driver 100% of the time when an obstacle is detected
* The system shall vibrate the drivers phone/app 100% of the time when an obstacle is detected
* The feedback should be worded in a way that 95% of the users understands.

## Example
A medical worker opens the Medcar app and selects if the app is going to use an online or offline server. When the worker selects a car there is a pop up message that informs the user about which car has been selected. When the worker presses the "connect" button there is another message that pops up and informs the worker if the app has been successfully connected or if it's disconnected from the server. There is also a small text on the bottom right that either says "connected" or "disconnected". When the worker later choses to deliver some medicine to a patient, the worker accidentally looks away from the screen and the car is about to drive in to a wall. When the worker looks back at the screen the car just stopped by it self and there is a pop up message that says "Obstacle detected" and the phone is vibrating.  