# Week Mar 10, 2024‐Mar 16, 2024 Sprint Meeting

This week, our team focused on enhancing the event management and organization features within our application. We introduced significant improvements to the QR code functionality, event organization, and user experience. Below is a summary of the key achievements along with individual contributions from the team members.

# Achievements

    QR Code Functionality: 
         - The ability to reuse QR codes has been implemented
    Event Organization: 
         - Milestones for events are now being implemented to provide organizers and attendees with clear markers of event progress. Additionally, the inclusion of date and time attributes in events facilitates better event scheduling and organization.
    User Interface Improvements: 
         - The sign-up page has been updated to reflect the same input fields as those in the organize event page, for consistency. 
    Event Management Enhancements: 
         - The ManageEventFragment (previously known as YourEventFragment) is now fully populated with relevant event details, improving the management experience for event organizers.
    Notifications:
         - Announcements and notifications will be be a combined feature. An organizer can add an announcement to the event and has the option to send of notifications with them.

# Individual Contributions and User Stories

    nevin:
        - Focused on QR code functionality, adding the ability to reuse QR codes and introducing a time attribute onto events to enhance event organization and management.
    maurius:
        - Worked on implementing milestones for events, contributing to the development of a feature that allows organizers and attendees to track event progress effectively.
    bstahl9:
        - Continuing to work on event check in process with QR scanner (US 01.01.01, US 02.01.01)
        - New UI look for organize event and event details (Text inputs) (US 02.02.03, US 01.07.01)
        - New tab layout for the browse events page to ensure the app has less menu diving (US 02.04.01)
        - YourEventFragment refactored to ManageEventActivity. Real-time attendance and attendee lists (US 01.09.01, US 01.05.01, US 01.02.01)
        - Adding date and time to events
     joseph:
        - Worked on QR page UI helped with navigation. (US 01.06.01, US 01.07.01, US 01.01.01, US 01.09.01)
        - Bug fixes 
     tareqansari:
        - Worked on adding dependencies to the gradle and manifest dependencies for location access. (US 01.08.01) 

Next week we plan on making more on progress with location on attendee check-ins and finalizing notification functionality, and polishing completed user stories. (US 03.02.01, US 01.03.01, US 02.03.01)