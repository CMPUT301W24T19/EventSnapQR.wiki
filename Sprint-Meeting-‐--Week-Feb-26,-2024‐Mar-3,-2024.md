# Week Feb 26, 2024-Mar 2, 2024
This week, our team focused on working on the application's user authentication, event management, and user interface.

# Achievements:
    User Authentication and Profile Management:
        - Implemented a sign-up feature with unique user IDs and login
        - Added basic Firebase storage functionality for user and event attributes
        - Created a Profile Adapter and Admin Browse Profiles functionality

    Event Management Features:
        - Added picture functionalities such as Event poster adapter and browse images
        - Enabled uploading attributes of events onto Firestore, so now one can retrieve the exact data from firebase
        - Added and improved navigation components to make the code look cleaner

    UI/UX Improvements and Bug Fixes:
        - Fixed code consistency
        - Added dependencies that app requires
        - Fixed general bugs and issues

## Individual Contributions and user stories:

    Mjcs99/Mkrit419:
        - Led the implementation of the sign-up feature, unique user IDs, and login functionality, organizing events, user inteferfaces, saving QR-codes, database implementation, and admin mode.
        - Added camera functionality and navigation improvements for organizing events.
        - Worked on creating and refining event-related functionalities, including QR code updates and event organization.

    n3vin2:
        - Fixed some fragment issues such as duplicate items on front end XML
        - Refactored id's to make names more consistent
        - Added navigation components
        - Worked on FirebaseFirestore and uploading users and events onto there
        - Added firebase controller functionality

    Joseph8071:
        - Developed the Profile Adapter and Admin Browse Profiles functionality. (US 04.05.01)
        - Implemented the admin browse events page and navigation, along with fixing admin mode functionalities. (US 04.04.01)
        - Contributed to the event management enhancements, including admin browser images functionality. (US 01.02.01, US 04.03.01)

    bstahl9:
        - Worked on refining the UI/UX, including removing the role interface and linking main activity to user profile activity.
        - Enhanced the BrowseEventFragment to display items directly from the database. (US 02.09.01)
        - Contributed to UI/UX improvements by updating fragment names for consistency and addressing navigation issues.
        - QR upon event organization (US 02.01.01, US 01.07.01)
        - Uploading events to firebase
        - Input validation in organize events
   
    tareqmoh:
         - Worked on getting the image saved to the emulator directly, got it to work for my device but eventually ran into permissions issues
         so scrapped it. (US 01.06.01 )
         - Started looking at ways to share the QR code via email.(US 01.06.01).
         - Started working on the UML diagram.

# Looking Forward:
As we move into the next sprint, our focus will be on improving our UI and implementing a QR scanner for attendee check-ins.