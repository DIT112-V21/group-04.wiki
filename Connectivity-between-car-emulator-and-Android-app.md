## Description
The connectivity feature is responsible of having the car emulator and the android app being able to connect to each other. When the car emulator and the android app is connected to each other they could communicate and send over different commands. The communication is handled by using the MQTT protocol and an AWS server but there is also an option in the app where the user could choose to use local host. Every piece of information that the app and car needs to send to each other is going to be through MQTT. 

## Functional Requirements: 
* The android app shall be able to connect to the emulator. 
* The emulator shall receive the instructions/commands from the application.
* The application shall be able to send instructions/commands to the emulator.
* All of the commands available on the application shall be able to be executed on the car.

## Non-Functional Requirements:
* The app and the emulator shall successfully connect to each other 90% of the times.
* The app and the emulator shall unexpectedly loose connection 5% of the times.
* The execution of the commands between the application and the emulator shall not take more than 3 seconds on the local host.
* The execution of the commands between the application and the emulator shall not take more than 5 seconds on the AWS server.

## Example
A medical worker opens the MedCar app and selects to use either online or offline mode. The online mode is going to use the AWS server and the offline mode is going to use a local host. When the worker have selected to use either online or offline mode then the worker will proceed to the car selection screen. When the worker have selected a car and the worker could now press the "connection" button. If the worker presses the connection button a connection between the app and the emulator have been established. The worker will get a pop up which informs the worker that the app and emulator have connected successfully. When the emulator and the app is connected the worker could send over commands to the emulator by either use the joystick to steer the car or use the auto mode.  