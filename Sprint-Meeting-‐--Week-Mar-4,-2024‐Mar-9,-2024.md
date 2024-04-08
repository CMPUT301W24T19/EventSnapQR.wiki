# Week Mar 4, 2024-Mar 9, 2024:
This week, we worked on various issues ranging from front end user interface glitches all the way to back end database adding and deletion issues
# Accomplishments
    Enhanced Event Management and Browsing
        - Implemented unique event checks to avoid duplicates.
        - Implemented the admin mode as well as the features for browsing pictures, events, and users.
        - Organized events now attempt to add to the database, including QR code generation and handling.
        - Admin browse events feature now leads directly to event details.

    User Interface and Experience Improvements
        - Made user sign up page look nicer.
        - Fixed various UI elements, including flickering issues and loading states.

    Firebase and Database Enhancements
        - Implemented methods and fixed bugs in firebase controller to deal with subcollections
        - Added functionality for users to upload profile pictures, including default initials for profiles without a picture.

    QR Code Functionality
        - Worked on QR code functionality, including generation, saving to the device, and implementing a QR scanner.
        - Implemented event check-in process with QR codes.

    User Profile and Authentication
        - Linked certain fragments and activities together
        - Implemented features for editing user profiles and deleting user accounts, including cascading deletions for organized events by the user.
        - Added input validation for user customization

    Testing and Documentation
        - Added unit tests for various functionalities for event and user models.
        - Implemented instrumented tests for organize event tests
        - Add documentation for code

## Individual Contributions and user stories

    Mjcs99/Mkrit419: 
         - US 02.01.01
         - Worked on admin mode and authentication
         - QR code check-ins via event filters US 02.01.01
         - Worked on US 4.01.01 and 4.04.01
         - Worked on Admin Browse Profiles
         - Firebase Controller implementations, unique event checks
         - Worked on Admin Event Search
         - implemented most Tests
         - implemented US 4.01.01 and 4.04.01
         - UI changes

 code functionality. 
         - unique event checks and fixing various bugs.

    bstahl9: 
         - Sign-up page refinements and event management features. This includes view attendees lists, browse events tweaks (US 02.04.01, US 02.07.01, US 02.09.01, 02.02.03, 01.09.01, )
         - Data management and upload
         - Also contributed to database enhancements and fixed several bugs. This includes subcollections for users and events. 
         - Added QR scanner and began check in process user stories (US 02.01.01, US 01.07.01, US 01.01.01) 
         - Many UI improvements (consistency)
         - UI Mockups
         - Ensuring Max Attendees works (US 01.11.01)
         - Changes to model design
         - Storyboard sequence diagram 
         - Documentation for all classes

    joseph8071: 
         - Worked on Firebase and database improvements, including loading states and error handling. 
         - Implemented user profile deletion and cascading deletions for organized events. (US 04.02.01)

    n3vin2: 
         - Added instrumented tests for admin
         - Worked on pictures, including Firebase Storage upload and delete pictures
         - Worked on user profile activity
         - Worked on event ID generation
         - Worked on organizing an event and features such as the limit of number of attendees
         - Worked on admin browsing photos, users, and events functionality
         - Fixed front end bugs such as buttons flickering
         - Added date and time features

    tareqansari: 
         - Helped with creating the QR code, changed the layout of the existing QR code. 
         - Implemented default initials for user profiles without a picture. (US 02.05.01)
         - Completed the implementation of sharing a QR code. (US 01.06.01)
         - Completed the UML diagram. 
 

# Looking Forward
Our focus going forward is discovering how to implement both location and notification user stories (US 03.02.01, US 01.03.01, US 02.03.01)