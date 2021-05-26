## Description

Unit testing will be implemented for both the Android app and Arduino parts of the project. Android app testing would give the developer a way to quickly determine that each newly added app functionality works all according to plan. 

### The android tests would include (for each screen): 
1. Testing that the screen context is being used
2. Verify that all screen elements are loaded
3. Verify that each intent sending the user to the correct screen
4. Specific screen functionalities such as testing the recyclerviews
5. Lastly verify that nessesary mqtt variables are set

Likewise, for the Arduino testing it provide the developers an easy way to test every function related to the Medcar. 

### The arduino test would include:
1. Check that the car's angle can be adjusted
2. Check that car stops if obstacle detected in front
3. Check that car stops if obstacle detected in back
4. Check that car can move back if obstacle detected in front
5. Check that car can move forward if obstacle detected in back
6. Check that mqtt subscribes to the correct channels
7. Check that when switching server, mqtt will set host, reconnect and rescubscribe

This would ensure an enviroment where the developer would easily be able to test each part of the code to ensure that each app and arduino functionality works as intended. This would inturn improve the efficiency of finding potential bugs or errors in the code and ensure a highly functioning system.
 
## Functional Requirements
* Unit testing should provide feedback on if certain units of the Android app code are functioning as expected.
* Unit testing should provide feedback on if certain units of the Arduino code are functioning as expected.
* Unit testing should provide feedback on if certain units of the Android app code are not working as expected.
* Unit testing should provide feedback on if certain units of the Arduino code are not working as expected.
* The unit testing should be easy modifiable so that if new functions are added related tests can be easily made.

## Non-Functional Requirements
* The android tests should provide test accuracy of notifying errors in part of code 100% of the time.
* The arduino tests should provide test accuracy of notifying errors in part of code 100% of the time.

## Example
A medical staff complains to the developers that this new update of the medcar app does not work and crashes when trying to drive the car. The medcar developers check the unit tests. A unit test relating to the mqtt connection fails so this gives the medcar developers knowledge what is going wrong. This saves all the developers time and allows then to quickly fix the MQTT bug and updating the app making all the medical staff happy! 😄 