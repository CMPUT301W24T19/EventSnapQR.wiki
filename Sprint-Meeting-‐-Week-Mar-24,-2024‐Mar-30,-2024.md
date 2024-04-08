# Week Mar 24, 2024‐Mar 30, 2024 Sprint Meeting

# Achievements

    UI Changes:
        - Changed the UI in the user info activity, manage event UI, and main page. Added a loading screen for manage events
    Event Management Features:
        - Adding a sorting users by name in manage events
        - Fixed issues with notifications, and allowing for the deletion of events without crashes. 
        - Application now supports real-time attendance tracking
    Map and Location Features:
        - Added geographical data and map features in event details
        - Map now updates, and app is now able to add geolocation data to events
    Notification Implementation:
        - Clicking on a notification now takes users to the event details.
    Bug fixes:
        - Fixing bugs related to back buttons, enabling/disabling notifications

# Individual Contributions and user stories

    bstahl9:
        - Added a filter on the attendees list in manage event fragment so that an organizer has a list of both signed-up and checked-in users (US 01.09.01, US 01.02.01).
        - Added a fragment for viewer other user profiles
        - Added location input in organize event fragment  
        - Announcement and notification functionality fixes. Announcements now get updated in the event details fragment. (US 02.04.01, US 01.03.01, US 02.03.01)
        - More QR code scanning validation (US 01.01.01) 
    n3vin2:
        - Redefined event deletion, and now deletes subcollections
        - Added sorting and loading screen for UI
        - Adding a loading screen
        - Attempted to add a feature for events automatically deleting themselves, did not work
        - Fixed browse event deletion issues
    Mjcs99:
        - Implemented Permissions
        - Closed various issues regarding bugs that needed fixing
        - Main Page UI, other UI fixes
        - Implemented announcements and notifications US 02.03.01, notification navigation
        - Implemented notifications switch

    joseph:
        Contributed to the project by fixing UI bugs, enhancing the loading state when fetching events, and integrating latitude and longitude into the event class for better geolocation functionality. (US 03.02.01)
    tareq:
        able to store co-ordinates of attendees as they check in to an event. (US 01.08.01)

As we close up the project we aim on finishing up all user stories before then end of the next week, then focus on testing and documentation with the remaining time.