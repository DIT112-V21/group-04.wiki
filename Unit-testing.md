## Description

Unit testing will be implemented for both the Android app and Arduino parts of the project. Android app testing would give the developer a way to quickly determine that each newly added app functionality works all according to plan. 

### The android tests would include (for each screen): 
1. Testing that the screen context is being used
2. Verify that all screen elements are loaded
3. Verify that each intent sending the user to the correct screen
4. Specific screen functionalities such as testing the recycler views
5. Lastly verify that the login system works

Likewise, the Arduino testing provides the developers an easy way to test every function related to the Medcar. 

### The Arduino tests would include:
1. Verify that adjusting the car speed works as expected under different conditions.
2. Verify that adjusting the car angle/direction works works as expected under different conditions.
3. Tests to ensure that the MQTT connection is set up properly.
4. Tests to Check that obstacle avoidance is carried out as expected.
5. Verify that obstacle avoidance notifications are published when expected.
6. Verify that autonomous moving runs as expected.

This would ensure an environment where the developer would easily be able to test each part of the code to ensure that each app and Arduino functionality works as intended. This would in turn improve the efficiency of finding potential bugs or errors in the code and ensure a highly functioning system.


NOTE: The Arduino unit testing was implemented by following and adapting files/code from the following repository: https://github.com/platisd/reusable-testable-arduino-tutorial
 
## Functional Requirements
* Unit testing should provide feedback on if certain units of the Android app code are functioning as expected.
* Unit testing should provide feedback on if certain units of the Arduino code are functioning as expected.
* Unit testing should provide feedback on if certain units of the Android app code are not working as expected.
* Unit testing should provide feedback on if certain units of the Arduino code are not working as expected.
* The unit testing should be easily modifiable so that if new functions are added related tests can be easily made.

## Non-Functional Requirements
* The Android tests should provide test accuracy of notifying errors in part of code 100% of the time.
* The Arduino tests should provide test accuracy of notifying errors in part of code 100% of the time.

## Example
A medical staff complains to the developers that this new update of the Medcar app does not work and crashes when trying to drive the car. The Medcar developers check the unit tests. A unit test relating to the MQTT connection fails so this gives the Medcar developers knowledge of what is going wrong. This saves all the developers time and allows them to quickly fix the MQTT bug and update the app making all the medical staff happy!
*****
<p align="left">
<pre><b>Android Unit Testing                               Arduino Unit Testing</b></pre>
</p>



<img align="left" src="https://github.com/DIT112-V21/group-04/blob/FinalizeReadme/Documentation_GIFS/Unittest2.gif" height="600"/>
<img align="right" src="https://github.com/DIT112-V21/group-04/blob/FinalizeReadme/Documentation_Images/UpdatedCombinedArduinoUnitTesting.png" width="550"/>
