[Home](https://github.com/srz2/CSC470/wiki) //
[Project Documents](https://github.com/srz2/CSC470/wiki/Project-Documents) //
[Developers](https://github.com/srz2/CSC470/wiki/Developers) //
[Technical Strategy](https://github.com/srz2/CSC470/wiki/Technical-Strategy) //
[Guides](https://github.com/srz2/CSC470/wiki/Guides) //
[Meeting Notes](https://github.com/srz2/CSC470/wiki/Meeting-Notes) //
[Feature Log] (https://github.com/srz2/CSC470/wiki/Feature-Log) // [Final Report](https://github.com/srz2/CSC470/wiki/Final-Project-Report)
* * *
# MyM
_"Map your moments."_

### Developers
- Adam Cumiskey (adam.cumiskey@gmail.com)
- Dave Hand (handd1@tcnj.edu)
- Tim Honeywell (tfhoneywell@gmail.com)
- Marcelo Mazzotti Paes de Almeida (paesdem1@tcnj.edu)
- Justin Wagner (wagnerj5@tcnj.edu)
- Steve Zilberberg (zilberb2@tcnj.edu)

## Inception: Objectives and Overview
"In this section, describe the project goals and aspirations – why you chose this particular project, what you hoped to learn, the original plan for the project, etc. This will be about one or two pages long. Include the original and clearly identified modified documents for Stage I."

## Elaboration: Requirements Modeling and Analysis
"This consists of the documents submitted for Stage II, with revisions clearly identified."

## Elaboration: Design
"This consists of the documents submitted for Stage III, with revisions clearly identified."

## Construction: Implementation
The source code for the MyM project, along with its documentation, can be found in this [Github repository](https://github.com/srz2/CSC470).

## Construction: Testing
"This consists of the scripts demonstrating successful compilation of the application code and successful execution of test cases, submitted for Stage IV."

_How does this apply to us? Does it?_

## Transition: Maintenance
The source code for the MyM project, along with its documentation, can be found in this [Github repository](https://github.com/srz2/CSC470).

## Transition: User Instructions
"This consists of a brief write-up or 'manual' on the use of the system."

There are two main components to the MyM application: an iOS application, and a backend running on Amazon Web Services.

The iOS application was built using XCode 4. The .xcodeproj in the repository should be able to be used by anyone else using XCode 4.

The backend is a collection of AWS resources: an EC2 instance running a custom Rails application, an RDS instance for user account management, an S3 bucket to store user content, an SES sender for mail delivery, and IAM to manage access to these resources across the iOS and Rails applications.

### MyM Manual - PUBLIC USER

When you first open the application you will be brought to the Sign In View.

#### Sign In
At the bottom of the view is a button to create a new MyM account called Register. Clicking this button will send the user to the Register View (see below for intstructions).  Next to the Register button is an up arrow surrounded in a white square. Swiping up from this arrow will display a scrollable About View, which explains MyM, provides the names of the developers, and gives a list of third-party libraries used. Once you have registered an account, you can input your username and password into the appropriate text boxes and click Log In to log in to your account. 

[Sign In](https://github.com/srz2/CSC470/blob/janitor/Documentation/Final%20Documentation/LogIn.png)

[About](https://github.com/srz2/CSC470/blob/janitor/Documentation/Final%20Documentation/About.png)

#### Register
The register view has six fields that are all required to set up a MyM account.  The first field is the username you will use to sign into your account and that will be displayed on the map callouts for your moments.  The second field is the name that will be displayed on your friends’ friends lists. The third and fourth fields are the password that will be associated with your account. Your password must be at least eight characters in length to be valid. Finally, the last two fields are for a valid email address to send emails to for successful registration and friend request confirmation links. 

[Register](https://github.com/srz2/CSC470/blob/janitor/Documentation/Final%20Documentation/Register.png)

#### Map
The map is the bread and butter of MyM. When the map loads for the first time it will zoom in on the user’s current location. Users can replicate this zoom again by pressing the zoom button at the top right of the screen. On the map, all of your moments and your friends’ moments are displayed as pins. Clicking on a pin displays a callout with the username and title of the moment as well as a detail disclosure button, which when clicked will send the user to a detailed view of that moment. At the bottom right of the screen is the create moment button. Clicking on the button brings up three additional buttons, each pertaining to a specific moment type: Picture, Video, and Text. Clicking on one of these buttons will launch the respective moment creation view. Clicking on the create moment button again will dismiss the three additional buttons. Users can make their navigation menu appear by clicking on the menu button at the top left of the screen or by swiping from the left side of the screen. This menu has three buttons: Friends, Account Settings, and Sign Out. Clicking on the Friends button will launch a new view that displays all the user’s friends. Clicking on the Account Settings button will display the user’s profile and allow the user to change their password and email as well as permanently delete their account.  Clicking on the sign out button will end the current user session and return the user to the sign in view.  Tapping anywhere on the map or clicking the menu button again will dismiss the menu. 

[Map](https://github.com/srz2/CSC470/blob/janitor/Documentation/Final%20Documentation/MapView.png)

#### Friends List
The friends list view displays all of the user’s accepted friends. The user can either use the section index control along the right side of the screen to find a friend alphabetically, or search for a friend’s name in the search bar. If a friend is clicked, the application will launch a new view displaying the friend’s account information and a button to delete that friend from the user’s friends list. A user can also replicate this deletion functionality by swiping over a friend’s name on the friends list and clicking the delete button. Pressing the + button at the top right of the view launches a new view to add friends to a user’s friends list. 

[Friends List](https://github.com/srz2/CSC470/blob/janitor/Documentation/Final%20Documentation/FriendsList.png)

#### Add Friend
This view displays a list of all users currently registered on MyM. A user can once again use the section index control at the right side of the screen or the search bar to find a specific user. If the current user clicks on another user’s name a friend request alert will be displayed on the screen. If the user clicks send, then a friend request email will be sent to the potential friend. A user can forgo searching for the user’s name and simply send a friend request email directly to a user’s email by clicking the add by email button at the top right of the screen, entering the email, and then pressing send. 

[Add Friend](https://github.com/srz2/CSC470/blob/janitor/Documentation/Final%20Documentation/NewFriendRequest.png)

#### Account Settings
The account settings view will display the user’s profile picture, username, password length, email, and friend count. By clicking on either the password or email field the user can change their email by confirming their current password and then inputting the new password or email. A user can click the field displaying their friend count to display their friends list. Finally, the user can delete their account permanently by clicking the delete account button at the bottom of the view and confirming the deletion. If a user deletes their account they will be forcibly moved to the sign in screen.  

[Account Settings](https://github.com/srz2/CSC470/blob/janitor/Documentation/Final%20Documentation/Settings.png)

#### Create Moment

ADD HERE STEVE


#### Display Moment

ADD HERE STEVE


## Experience and Conclusions
Each teammate submitted two essays individually to the Canvas Dropbox.