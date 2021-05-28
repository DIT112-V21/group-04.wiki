## Description

Using an AWS external server within the app so that the connection to an external server cannot be accessed by unauthorised users. We used backend technologies inside Mqtt that allow us to set up a Login feature onto our Mqtt server and also improve things such connection speed and connection stability.

Security was not implemented entirely to time constraints and conflicts with other parts of the code, but it is functioning as it should on the frontend branch which includes the frontend part on the android app with the login screen.

## Functional Requirements 

*  The user should be provided with a login screen to input their login information.
*  The Login screen should be part of the online server only.

## Non-Functional Requirements

* the user should receive popup message instantly telling if the login was successful or not.
* the user should have the characters of their password hidden within 0.5 seconds after typing.
* the user should login instantly after providing correct login information.

## Example
A medical worker starts the app and chooses online server to connect to a car remotely on another department of the hospital and provide the patients with their needed medication. They get prompted to the login screen where they input their login information to assure that only authorised workers get access to the Medcars. On the chance the medical worker enters incorrect login information, they will receive a popup letting them know that they need to re-enter the correct information.
Otherwise they would be shown a successful login popup and get prompted to the car selection menu.
*****
<img align="right" src="https://github.com/DIT112-V21/group-04/blob/FinalizeReadme/Documentation_GIFS/succeful%20login.gif"  height="600"/>
<img align="left" src="https://github.com/DIT112-V21/group-04/blob/FinalizeReadme/Documentation_GIFS/wrong%20password.gif"  height="600"/>
