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
    <td>Generate a profile picture if need be</td>
    <td>Administrator</td>
  </tr>
  <tr>
    <td>Enable disable geolocation tracking</td>
    <td>Geolocation Adapter</td>
  </tr>
  <tr>
    <td>Represent a user</td>
    <td></td>
  </tr>
  <tr>
    <td>Have a list of QR codes associated with all events</td>
    <td></td>
  </tr>
  <tr>
    <td>Have a list of events the user promised to go to</td>
    <td></td>
  </tr>
</table> <br> <br>

# Organizer Card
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
    <td>Attendee</td>
  </tr>
  <tr>
    <td>Generate QR codes for attendee check-ins, and be able to reuse them</td>
    <td>Event</td>
  </tr>
  <tr>
    <td>Track real-time attendance across checked-in attendees</td>
    <td>Administrator</td>
  </tr>
  <tr>
    <td>Receive important milestone alerts</td>
    <td>Geolocation Adapter</td>
  </tr>
  <tr>
    <td>Send notifications to attendees</td>
    <td></td>
  </tr>
  <tr>
    <td>Upload event posters to provide visual information to attendees</td>
    <td></td>
  </tr>
  <tr>
    <td>Share QR code images</td>
    <td></td>
  </tr>
  <tr>
    <td>See how many times an attendee has checked into an event</td>
    <td></td>
  </tr>
  <tr>
    <td>See the location of where users are checking in from</td>
    <td></td>
  </tr>
  <tr>
    <td>Generate unique promotion QR codes that link to an events details</td>
    <td></td>
  </tr>
  <tr>
    <td>Represent an organizer</td>
    <td></td>
  </tr>
  <tr>
    <td>Optionally limit the number of attendees that can sign up for an event.</td>
    <td></td>
  </tr>
</table> <br> <br>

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
    <td>Add/remove their profile picture</td>
    <td>QR Code</td>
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
    <td>Event Dashboard Card</td>
  </tr>
  <tr>
    <td>Represents an attendee</td>
    <td></td>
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
    <td>Have a dashboard for event details</td>
    <td>QR Code</td>
  </tr>
  <tr>
    <td>Update the dashboard in real time</td>
    <td>Geolocation Adapter</td>
  </tr>
  <tr>
    <td>Store its own location</td>
    <td>Event Dashboard Card</td>
  </tr>
  <tr>
    <td>Distribute announcements to attendees</td>
    <td></td>
  </tr>
  <tr>
    <td>Distribute event poster</td>
    <td></td>
  </tr>
  <tr>
    <td>Generate a poster for itself</td>
    <td></td>
  </tr>
  <tr>
    <td>Represent an event</td>
    <td></td>
  </tr>
  <tr>
    <td>Manage event sign-ups and capacity limits</td>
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

# Event Dashboard Card
<table>
  <tr>
    <td colspan="2"><b>Event Dashboard</b></td>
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

<table>
  <tr><td colspan="2"><b>Loading State Adapter</b></td></tr>
  <tr><td><b>Responsibilities</b></td><td><b>Collaborators</b></td></tr>
  <tr><td>Display a loading indicator while data is being fetched</td><td>UI Components</td></tr>
  <tr><td>Hide loading indicator once data is loaded</td><td>Firebase</td></tr>
</table>
<br>

<table>
  <tr><td colspan="2"><b>Geolocation Service</b></td></tr>
  <tr><td><b>Responsibilities</b></td><td><b>Collaborators</b></td></tr>
  <tr><td>Fetch current geolocation data</td><td>Organizer, Event</td></tr>
  <tr><td>Provide geolocation data to events for check-ins</td><td>Event</td></tr>
</table>
<br>

<table>
  <tr><td colspan="2"><b>Data Repository</b></td></tr>
  <tr><td><b>Responsibilities</b></td><td><b>Collaborators</b></td></tr>
  <tr><td>Perform CRUD operations on events, users, etc.</td><td>Firebase</td></tr>
  <tr><td>Provide a clean API for data operations to the rest of the application</td><td>User, Event, Organizer</td></tr>
</table>
<br>

<table>
  <tr><td colspan="2"><b>Authentication Manager</b></td></tr>
  <tr><td><b>Responsibilities</b></td><td><b>Collaborators</b></td></tr>
  <tr><td>Handle user login and logout</td><td>Firebase Authentication</td></tr>
  <tr><td>Manage user sessions</td><td>User</td></tr>
</table>
<br>

<table>
  <tr><td colspan="2"><b>Notification Manager</b></td></tr>
  <tr><td><b>Responsibilities</b></td><td><b>Collaborators</b></td></tr>
  <tr><td>Send notifications to users</td><td>Organizer, Attendee</td></tr>
  <tr><td>Manage notification preferences</td><td>User</td></tr>
</table>
<br>