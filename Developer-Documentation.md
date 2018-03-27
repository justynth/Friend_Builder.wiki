## Structure of the Code

There are 4 main areas where code should be edited:

### Database

We use Firebase to authenticate users and store user information. LoginActivity.java contains the logic for authenticating users and retrieving information from the database to display profile information. FirebaseDatabase and DatabaseReference objects are used to access the database.

Friend_Builder/FriendBuilder/app/src/main/java/com/cse442/friend_builder/LoginActivity.java

### Layout of screens

The xml files used in designing the layout of screens in the app are found here:

Friend_Builder/FriendBuilder/app/src/main/res/layout/

### Generating content for screens

These are Java files that define what happens, for example, when a particular screen loads or a button is clicked.
Usually, each Java file will have a similar name to the xml file it controls.  For example, EventActivity.java controls activity_event.xml.

Friend_Builder/FriendBuilder/app/src/main/java/com/cse442/friend_builder/

### Permissions and Meta-Data

This file defines what permissions are needed for the app (e.g. accessing location, etc.).  It also provides meta-data on the relationships between pages.

Friend_Builder/FriendBuilder/app/src/main/AndroidManifest.xml



