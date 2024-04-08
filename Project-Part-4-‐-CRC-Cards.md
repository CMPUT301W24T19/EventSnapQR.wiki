# User Card
<table>
  <tr>
    <td colspan="2"><b>User</b></td>
  </tr>
  <tr>
    <td><b>Responsibilities</b></td>
    <td><b>Collaborators</b></td>
  </tr>
  <tr>
    <td>Have a unique profile id</td>
    <td>Attendee</td>
  </tr>
  <tr>
    <td>Have a profile</td>
    <td>Organizer</td>
  </tr>
  <tr>
    <td></td>
    <td>Administrator</td>
  </tr>
  <tr>
    <td></td>
    <td>Geolocation Adapter</td>
  </tr>
  <tr>
    <td>Represent a user</td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
  </tr>
</table> <br>
# MainActivity Card
<table>
  <tr>
    <td colspan="2"><b>MainActivity</b></td>
  </tr>
  <tr>
    <td><b>Responsibilities</b></td>
    <td><b>Collaborators</b></td>
  </tr>
  <tr>
    <td>Hosts App</td>
    <td>FirebaseController</td>
  </tr>
  <tr>
    <td>Initiates user authentication</td>
    <td>MainPageFragment</td>
  </tr>
  <tr>
    <td>Hosts NavHostFragment</td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
  </tr>
</table> <br>
# ScanQRActivity Card
<table>
  <tr>
    <td colspan="2"><b>ScanQRActivity</b></td>
  </tr>
  <tr>
    <td><b>Responsibilities</b></td>
    <td><b>Collaborators</b></td>
  </tr>
  <tr>
    <td>Scan QR Codes</td>
    <td>Attendee</td>
  </tr>
  <tr>
    <td>Check in attendees by scanning their QR</td>
    <td>Event Detail Fragment</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
  </tr>
</table> <br> <br>
# EventDetailFragment Card
<table>
  <tr>
    <td colspan="2"><b>EventDetailFragment</b></td>
  </tr>
  <tr>
    <td><b>Responsibilities</b></td>
    <td><b>Collaborators</b></td>
  </tr>
  <tr>
    <td>Show the details of an event</td>
    <td>User</td>
  </tr>
  <tr>
    <td>Allow users to sign up via sign-up button</td>
    <td>Browse Events Activity</td>
  </tr>
  <tr>
    <td>Display event poster to attendees to provide visual information</td>
    <td>MainActivity</td>
  </tr>
  <tr>
    <td></td>
    <td>AdminBrowseEvents</td>
  </tr>
  <tr>
    <td></td>
    <td>FirebaseController</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
  </tr>
</table> <br> <br>
# OrganizeAnEventFragment Card
<table>
  <tr>
    <td colspan="2"><b style="text-align: center;">Organizer</b></td>
  </tr>
  <tr>
    <td><b>Responsibilities</b></td>
    <td><b>Collaborators</b></td>
  </tr>
  <tr>
    <td>Create new events</td>
    <td>OrganizeAnEventActivity</td>
  </tr>
  <tr>
    <td>Generate QR codes for attendee check-ins, and be able to reuse them</td>
    <td>Event</td>
  </tr>
  <tr>
    <td>Upload Event posters</td>
    <td>MapFragment</td>
  </tr>
  <tr>
    <td></td>
    <td>Geolocation Adapter</td>
  </tr>
  <tr>
    <td>Send notifications to attendees</td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
  </tr>
  
</table> <br> <br>
# UserInfoActivity Card
<table>
  <tr>
    <td colspan="2"><b>UserInfoActivity</b></td>
  </tr>
  <tr>
    <td><b>Responsibilities</b></td>
    <td><b>Collaborators</b></td>
  </tr>
  <tr>
    <td>Shows information about a user</td>
    <td>User</td>
  </tr>
  <tr>
    <td>Have a profile</td>
    <td>MainActivityFragment</td>
  </tr>
  <tr>
    <td>Allows user to edit profile details</td>
    <td>FirebaseController</td>
  </tr>
  <tr>
    <td>Allow user to update profile picture</td>
    <td></td>
  </tr>
  <tr>
    <td>Represent a user</td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
  </tr>
</table> <br>
# BrowseEventsActivity Card
<table>
  <tr>
    <td colspan="2"><b>BrowseEventsActivity</b></td>
  </tr>
  <tr>
    <td><b>Responsibilities</b></td>
    <td><b>Collaborators</b></td>
  </tr>
  <tr>
    <td>Allows user to browse events</td>
    <td>ListAllEventsFragment</td>
  </tr>
  <tr>
    <td>Shows list of events attending</td>
    <td>EventDetailFragment</td>
  </tr>
  <tr>
    <td>Shows list of events organized</td>
    <td>FirebaseController</td>
  </tr>
  <tr>
    <td></td>
    <td>ListOrganizedEventsFragment</td>
  </tr>
  <tr>
    <td></td>
    <td>ListAttendingEventsFragment</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
  </tr>
</table> <br>
# Attendee Card
<table>
  <tr>
    <td colspan="2"><b>Attendee</b></td>
  </tr>
  <tr>
    <td><b>Responsibilities</b></td>
    <td><b>Collaborators</b></td>
  </tr>
  <tr>
    <td>Check into an event</td>
    <td>Event</td>
  </tr>
  <tr>
    <td>Scan QR code</td>
    <td>Profile</td>
  </tr>
  <tr>
    <td>Update their profile information</td>
    <td>Geolocation Adapter</td>
  </tr>
  <tr>
    <td>View event details and announcements</td>
    <td>Organizer</td>
  </tr>
  <tr>
    <td>Receive notifications</td>
    <td>MangeEventFragment</td>
  </tr>
  <tr>
    <td>Represents an attendee</td>
    <td>QR Code</td>
  </tr>
  <tr>
    <td>Sign up to attend an event from the event details.</td>
    <td></td>
  </tr>
  <tr>
    <td>Browse event posters/event details of other events</td>
    <td></td>
  </tr>
  <tr>
    <td>Know what events they signed up for currently and in the future</td>
    <td></td>
  </tr>
</table> <br> <br>

# Administrator Card
<table>
  <tr>
    <td colspan="2"><b>Administrator</b></td>
  </tr>
  <tr>
    <td><b>Responsibilities</b></td>
    <td><b>Collaborators</b></td>
  </tr>
  <tr>
    <td>Be able to browse and remove events</td>
    <td>Organizer</td>
  </tr>
  <tr>
    <td>Be able to browse and remove profiles</td>
    <td>Attendees</td>
  </tr>
  <tr>
    <td>Be able to browse and remove images</td>
    <td>Event</td>
  </tr>
</table> <br> <br>

# Event Card
<table>
  <tr>
    <td colspan="2"><b>Event</b></td>
  </tr>
  <tr>
    <td><b>Responsibilities</b></td>
    <td><b>Collaborators</b></td>
  </tr>
  <tr>
    <td>Host attendees</td>
    <td>Organizer</td>
  </tr>
  <tr>
    <td>Have unique QR code</td>
    <td>Attendee</td>
  </tr>
  <tr>
    <td></td>
    <td>Geolocation Adapter</td>
  </tr>
  <tr>
    <td></td>
    <td>Manage Event Card</td>
  </tr>
  <tr>
    <td>Represent an event</td>
    <td></td>
  </tr>
</table> <br> <br>

# QR Code Card
<table>
  <tr>
    <td colspan="2"><b>QR Code</b></td>
  </tr>
  <tr>
    <td><b>Responsibilities</b></td>
    <td><b>Collaborators</b></td>
  </tr>
  <tr>
    <td>Be scanned for check-in by a camera</td>
    <td>Attendee</td>
  </tr>
  <tr>
    <td>Represent a QR code</td>
    <td>Event</td>
  </tr>
  <tr>
    <td></td>
    <td>Organizer</td>
  </tr>
  <tr>
    <td></td>
    <td>Camera</td>
  </tr>
</table> <br> <br>

# Manage Events Card
<table>
  <tr>
    <td colspan="2"><b>Manage Events</b></td>
  </tr>
  <tr>
    <td><b>Responsibilities</b></td>
    <td><b>Collaborators</b></td>
  </tr>
  <tr>
    <td>Update self in real time</td>
    <td>Attendee</td>
  </tr>
  <tr>
    <td>Show organizer current attendance</td>
    <td>Organizer</td>
  </tr>
  <tr>
    <td>Receive information about real time attendance</td>
    <td>Administrator</td>
  </tr>
  <tr>
    <td>Represent a dashboard</td>
    <td>Event</td>
  </tr> 
<table><br> <br>

# Geolocation Adapter Card
<table>
  <tr>
    <td colspan="2"><b>Geolocation Adapter</b></td>
  </tr>
  <tr>
    <td><b>Responsibilities</b></td>
    <td><b>Collaborators</b></td>
  </tr>
  <tr>
    <td>Send information to organizer</td>
    <td>Organizer</td>
  </tr>
  <tr>
    <td>Represent a map</td>
    <td>Attendee</td>
  </tr>
</table> <br><br>

# Notification Card
<table>
  <tr>
    <td colspan="2"><b>Notification</b></td>
  </tr>
  <tr>
    <td><b>Responsibilities</b></td>
    <td><b>Collaborators</b></td>
  </tr>
  <tr>
    <td>Receive message to be sent by organizer</td>
    <td>Organizer</td>
  </tr>
  <tr>
    <td>Alert attendees of a given message</td>
    <td>Attendee</td>
  </tr>
</table> <br> <br>

# Camera Card
<table>
  <tr>
    <td colspan="2"><b>Camera</b></td>
  </tr>
  <tr>
    <td><b>Responsibilities</b></td>
    <td><b>Collaborators</b></td>
  </tr>
  <tr>
    <td>Scan QR code</td>
    <td>QR Code</td>
  </tr>
  <tr>
    <td>Be used by attendees</td>
    <td>Attendee</td>
  </tr>
  <tr>
    <td>Update event attendance</td>
    <td>Event</td>
  </tr>
</table> <br> <br>

# Event Array Adapter Card
<table>
  <tr>
    <td colspan="2"><b>Event Array Adapter</b></td>
  </tr>
  <tr>
    <td><b>Responsibilities</b></td>
    <td><b>Collaborators</b></td>
  </tr>
  <tr>
    <td>Interact with Firebase to display events</td>
    <td>Event</td>
  </tr>
  <tr>
    <td>Show different events for different users based on the events they're attending</td>
    <td>Attendee</td>
  </tr>
  <tr>
    <td></td>
    <td>Firebase</td>
  </tr>
  <tr>
    <td></td>
    <td>Administrator</td>
  </tr>
</table> <br> <br>

# Firebase Card
<table>
  <tr>
    <td colspan="2"><b>Firebase</b></td>
  </tr>
  <tr>
    <td><b>Responsibilities</b></td>
    <td><b>Collaborators</b></td>
  </tr>
  <tr>
    <td>Store events, attendees, organizers, qr codes, photos, user check-in status</td>
    <td>Event</td>
  </tr>
  <tr>
    <td>Whitelist users to deduce privileges</td>
    <td>Attendee</td>
  </tr>
  <tr>
    <td>Update event array adapter</td>
    <td>Organizers</td>
  </tr>
  <tr>
    <td>Link UID to event upon check-in</td>
    <td>Administrator</td>
  </tr>
  <tr>
    <td>Get the current user on the app</td>
    <td>QR Code</td>
  </tr>
</table>

# Loading State Adapter Card
<table>
  <tr><td colspan="2"><b>Loading State Adapter</b></td></tr>
  <tr><td><b>Responsibilities</b></td><td><b>Collaborators</b></td></tr>
  <tr><td>Display a loading indicator while data is being fetched</td><td>UI Components</td></tr>
  <tr><td>Hide loading indicator once data is loaded</td><td>Firebase</td></tr>
</table>
<br>

# Geolocation Service Card
<table>
  <tr><td colspan="2"><b>Geolocation Service</b></td></tr>
  <tr><td><b>Responsibilities</b></td><td><b>Collaborators</b></td></tr>
  <tr><td>Fetch current geolocation data</td><td>Organizer, Event</td></tr>
  <tr><td>Provide geolocation data to events for check-ins</td><td>Event</td></tr>
</table>
<br>

# Authentication Manager Card
<table>
  <tr><td colspan="2"><b>Authentication Manager</b></td></tr>
  <tr><td><b>Responsibilities</b></td><td><b>Collaborators</b></td></tr>
  <tr><td>Handle user login and logout</td><td>Firebase Authentication</td></tr>
  <tr><td>Manage user sessions</td><td>User</td></tr>
</table>
<br>

# Notification Manager Card
<table>
  <tr><td colspan="2"><b>Notification Manager</b></td></tr>
  <tr><td><b>Responsibilities</b></td><td><b>Collaborators</b></td></tr>
  <tr><td>Send notifications to users</td><td>Organizer, Attendee</td></tr>
  <tr><td>Manage notification preferences</td><td>User</td></tr>
</table>
<br>