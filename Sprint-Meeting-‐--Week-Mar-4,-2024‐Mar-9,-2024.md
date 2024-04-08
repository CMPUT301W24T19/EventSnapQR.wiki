# Week Mar 4, 2024-Mar 9, 2024:

This week, our team has made significant progress across various aspects of our project. Below is a summary of the accomplishments we've achieved during this sprint.

# Accomplishments
    Enhanced Event Management and Browsing
        - Implemented unique event checks to avoid duplicates.
        - Improved the admin mode, allowing for better management and browsing of events.
        - Organized events now attempt to add to the database, including QR code generation and handling.
        - Admin browse events feature now leads directly to event details, enhancing the admin's ability to manage events efficiently.

    User Interface and Experience Improvements
        - Refined the sign-up page by replacing pre-filled fields with hints, improving user on-boarding.
        - Fixed various UI elements, including flickering issues and loading states, to enhance the overall user experience.
        - Implemented a more consistent UI across different parts of the application.

    Firebase and Database Enhancements
        - Developed a Firebase controller for better data management and implemented methods for adding subcollections.
        - Fixed several Firebase controller errors and edited variables for improved data handling.
        - Added functionality for users to upload profile pictures, including default initials for profiles without a picture.

    QR Code Functionality
        - Worked on QR code functionality, including generation, saving to the device, and implementing a QR scanner.
        - Enhanced event check-in process with QR codes, ensuring a smoother experience for event attendees.

    User Profile and Authentication
        - Linked user information to the user information page, allowing for a more personalized experience.
        - Implemented features for editing user profiles and deleting user accounts, including cascading deletions for organized events by the user.
        - Added a valid email checker during sign-up to ensure data integrity.

    Testing and Documentation
        - Added tests for various functionalities, including event models and user stories, to ensure reliability.
        - Implemented organize event tests and fixed bugs in existing tests to maintain code quality.
        - Enhanced documentation and cleaned up unused code, improving maintainability.

## Individual Contributions and user stories

    Mjcs99: 
         - Led the development of Firebase controller enhancements, admin mode implementation, and QR code functionality. 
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
         - Enhanced user profile functionality with profile picture uploads and default initials. 
         - Contributed to event management features and fixed various bugs.

    tareqansari: 
         - Helped with creating the QR code, changed the layout of the existing QR code. 
         - Implemented default initials for user profiles without a picture. (US 02.05.01)
         - Completed the implementation of sharing a QR code. (US 01.06.01)
         - Completed the UML diagram. 
 

# Looking Forward
This week's sprint has seen our team make substantial progress, completing roughly half of the user stories at this point. Our focus going forward is discovering how to implement both location and notification user stories (US 03.02.01, US 01.03.01, US 02.03.01)