## Description
The connectivity feature is responsible of having the car emulator and the android app being able to connect to each other. When the car emulator and the android app are connected to each other they could communicate and send over different commands. The communication is handled by using the MQTT protocol and an AWS server but there is also an option in the app where the user could choose to use local host. Every piece of information that the app and car needs to send to each other is going to be through MQTT. 

## Functional Requirements: 
* The android app shall be able to connect to the mqtt broker. 
* The emulator shall receive the instructions/commands from the application via the mqtt broker.
* The application shall be able to send instructions/commands to the emulator via the mqtt broker.
* All of the commands available on the application shall be able to be executed on the car.

## Non-Functional Requirements:
* The app and the emulator shall successfully connect to each other 90% of the times.
* The app and the emulator shall not unexpectedly loose connection to the mqtt broker 95% of the times they are being used.
* The execution of the commands between the application and the emulator shall not take more than 3 seconds on the local host.
* The execution of the commands between the application and the emulator shall not take more than 5 seconds on the AWS server.

## Example
A medical worker opens the MedCar app and selects to use either online or offline mode. The online mode is going to use the AWS server and the offline mode is going to use a local host. When the worker has selected to use either online or offline mode then the worker will proceed to the car selection screen. After the worker has selected a car, the worker can now press the "connection" button. If the worker presses the connection button, a connection between the app and the emulator will be established via the mqtt broker. The worker will get a pop up which informs the worker that the app and emulator have connected successfully. When the emulator and the app are connected, the worker could send over commands to the emulator by either use the joystick to steer the car or use the auto mode.  