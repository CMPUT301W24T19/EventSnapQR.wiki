# UML class diagram
the main page(Main Page fragment) of EventSnapQR. Allows the user to go to scanQR to check-in, go to organize
new event to setup an event, go to browse events. in the top right is a link to the users
profile, and if the user has admin privileges there is an admin button in the top left to
enter admin mode. In MyEvents fragment class,for a user to browse all the events they are currently signed up to attend, and
the events they have organized. if an attending event is pressed, you are brought to the
event details page. if an organized event is pressed you are brought to "your event fragment"
In OrganizeEventFragment, is where a user can organize an event using an eventName, an optional poster (default image
 otherwise), a description and an optional max attendee. the option for reuse QR code is not yet implemented
In UserInfoActivity class,  activity where the user can view and edit their information. the geolocation and
notification switches have no yet been implemented

![UML](https://github.com/CMPUT301W24T19/EventSnapQR/assets/90664429/c8e81cfc-2db5-4f0c-9c27-2d8b65426b64)
