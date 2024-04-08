# Week Mar 24, 2024‐Mar 30, 2024 Sprint Meeting

This week, our team focused on enhancing both the front-end and back-end aspects of our project, addressing various improvements from UI adjustments to bug fixes and feature implementations.

# Achievements

    UI Enhancements: Extensive UI improvements were made across the board, including adjustments in the user info activity, manage event UI, and main page. Notably, a loading screen for managing events and organizing user info edit mode was introduced to improve user experience.
    Event Management Features: We’ve streamlined event organization with functionalities such as sorting users by name in manage events, fixing issues with notifications, and allowing for the deletion of events without crashes. Additionally, the application now supports real-time attendance tracking and the inclusion of geographical data in event details.
    Map and Location Features: Significant progress was made in integrating map features, including updating the map, fixing navigation, and adding geolocation data to events, enhancing the event organizing experience.
    Notification System Improvements: The team made strides in refining the notification system, fixing bugs related to back buttons, enabling/disabling notifications, and ensuring that clicking on a notification takes users to the event details.
    Gradle and Dependency Fixes: Efforts were made to resolve issues with Gradle, ensuring smoother builds and functionality enhancements.

# Individual Contributions and user stories

    bstahl9:
        - Added a filter on the attendees list in manage event fragment so that an organizer has a list of both signed-up and checked-in users (US 01.09.01, US 01.02.01).
        - Added a fragment for viewer other user profiles
        - Added location input in organize event fragment  
        - Announcement and notification functionality fixes. Announcements now get updated in the event details fragment. (US 02.04.01, US 01.03.01, US 02.03.01)
        - More QR code scanning validation (US 01.01.01) 
    nevin:
        Focused on improving event management features, such as adding a loading screen, fixing poster upload, and enhancing the admin browse events functionality. Also contributed to the implementation of the map updates and bug fixes related to event organization.
    maurius:
        Played a key role in UI adjustments, notification system improvements, and fixing various UI-related bugs. Contributions also included enhancing the organization of events and polishing the user info activity.
    joseph:
        Contributed to the project by fixing UI bugs, enhancing the loading state when fetching events, and integrating latitude and longitude into the event class for better geolocation functionality. (US 03.02.01)
    tareq:
        Focused on the development and integration of map features, including the addition of manifest and Gradle dependencies for map functionality, which is crucial for the event organization feature.

As we close up the project we aim on finishing up all user stories before then end of the next week, then focus on testing and documentation with the remaining time.