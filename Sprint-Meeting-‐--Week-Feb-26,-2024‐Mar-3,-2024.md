# Week Feb 26, 2024-Mar 2, 2024
This week, our team focused on enhancing the application's core functionalities, including user authentication, event management, and improving the overall user interface and experience. 

# Achievements:
    User Authentication and Profile Management:
        - Implemented a sign-up feature with unique user IDs and login functionality, ensuring secure and efficient user authentication.
        - Added basic Firebase storage functionality for user profiles and event attributes, including camera functionality for profile pictures.
        - Created a Profile Adapter and Admin Browse Profiles functionality, enhancing admin capabilities to manage user profiles effectively.

    Event Management Enhancements:
        - Developed an Event poster adapter and admin browser images functionality, allowing for a more dynamic and visually appealing way to display events.
        - Enabled uploading attributes of events onto Firestore, laying the groundwork for a comprehensive event management system.
        Introduced navigation improvements, making it easier for users to organize events and navigate through the app seamlessly.

    UI/UX Improvements and Bug Fixes:
        - Refined the application's navigation and fragment management, including updating fragment names for consistency and fixing duplicate fragment issues.
        - Removed redundant code and interfaces, streamlining the codebase for better maintainability and performance.
        - Addressed dependencies and Firebase controller issues, ensuring a smoother user experience and reliable data management.

## Individual Contributions and user stories:

    Mjcs99:
        - Led the implementation of the sign-up feature, unique user IDs, and login functionality, organizing events, user inteferfaces, saving QR-codes, database implementation, and admin mode.
        - Added camera functionality and navigation improvements for organizing events.
        - Worked on creating and refining event-related functionalities, including QR code updates and event organization.

    N3vin2:
        - Focused on Firebase storage functionality, including restructuring the Firebase controller and transferring functionalities onto it.
        - Implemented Event poster adapter and contributed to event attribute uploading.
        - Addressed navigation and fragment management, including fixing duplicate fragments and adding new fragments.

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