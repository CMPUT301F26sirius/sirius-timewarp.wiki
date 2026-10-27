## Object-Oriented Analysis (CRC Cards)
This page contains all of the CRC Cards for the Part 2 Object-Oriented Analysis deliverable. We focus on the most important anticipated classes, their responsibilities, and collaborators.

### Cards

<!-- Notes

Nouns: Campsite (In registration or booking period), Lottery (Can have multiple campsites), User

Campsites need to show associated lotteries
Reservations are tied back to the lottery

 -->

<!-- 

Nouns: 

 -->

<!-- Example Class -->
<!-- <table>
  <tr><th colspan="2">Example Class</th></tr>
  <tr><th>Responsibilities</th><th>Collaborators</th></tr>
  <tr><td><ul>
    <li>Responsibility</li>
    <li>Responsibility</li>
    <li>Responsibility</li>
  </ul></td>
  <td><ul>
    <li>Collaborator</li>
  </ul></td></tr>
</table> -->

<!-- User -->
<table>
  <tr><th colspan="2">User</th></tr>
  <tr><th>Responsibilities</th><th>Collaborators</th></tr>
  <tr><td><ul>
    <!-- Responsibilities -->
    <li>Have a role as Entrant, Campsite Owner, Administrator</li>
    <li>Have different privileges depending on role </li>
    <li>Identified by device Id only </li>
    <li>Opt out of notifications </li>
    <li>Can delete their profile</li>
    <li>Can upload a profile picture for their profile</li>
  </ul></td>
  <td><ul>
    <!-- Collaborators -->
    <li>Profile</li>
    <li>Entrant</li>
    <li>Campsite Owner</li>
    <li>Administrator</li>
    <li>Image</li>
    <li>Notification</li>
    <li>FirebaseService</li>
  </ul></td></tr>
</table>

<!-- Profile -->
<table>
  <tr><th colspan="2">Profile</th></tr>
  <tr><th>Responsibilities</th><th>Collaborators</th></tr>
  <tr><td><ul>
    <!-- Responsibilities -->
    <li>Hold entrant/user's details: name, phone number, email, etc</li>
    <li>Be edited/updated by the user </li>
    <li>Personal details be removed when profile deleted by the user</li>
  </ul></td>
  <td><ul>
    <!-- Collaborators -->
    <li>User</li>
    <li>FirebaseService</li>
  </ul></td></tr>
</table>

<!-- Entrant -->
<table>
  <tr><th colspan="2">Entrant</th></tr>
  <tr><th>Responsibilities</th><th>Collaborators</th></tr>
  <tr><td><ul>
    <!-- Responsibilities -->
    <li>Declares their interest in reserving a campsite on behalf<br>of a group</li>
    <li>View/Search/Filter for Campsites</li>
    <li>View Campsite details</li>
    <li>View and Join Lottery</li>
    <li>Make/View/Have Past and Present Reservations</li>
    <li>Manage Reservations (Accept, Decline, Select Dates, etc)</li>
    <li>Join/Leave a Lottery Waiting List</li>
    <li>Receive Notifications On Important Events</li>
    <li>Receive Messages</li>
    <li>Rate Campsites</li>
    <li>Agree to app policy and guidelines</li>
    <li>Select notification settings</li>
  </ul></td>
  <td><ul>
    <!-- Collaborators -->
    <li>User (Notification settings)</li>
    <li>Campsite (Filter, Search, View Details, Rules, Campsite rates)</li>
    <li>Location (Filter by Location)</li>
    <li>Lottery (Join or Leave lottery)</li>
    <li>Waitlist (Join or Leave lottery)</li>
    <li>Reservation (Accept, Decline, Make, View)</li>
    <li>Availability Schedule (Select Dates)</li>
    <li>Campsite Ratings</li>
    <li>Notification (Receive)</li>
    <li>Messages (Receive)</li>
  </ul></td></tr>
</table>

<!-- CampsiteOwner -->
<table>
  <tr><th colspan="2">CampsiteOwner</th></tr>
  <tr><th>Responsibilities</th><th>Collaborators</th></tr>
  <tr><td><ul>
    <!-- Responsibilities -->
    <li>Person or organization that creates and manages<br>campsite listings</li>
    <li>Create and Manage Campsites</li>
    <li>Upload and Manage Images of Campsites</li>
    <li>View and Manage Active, Past & Cancelled Reservations</li>
    <li>Create, Edit, and Manage Lotteries with any number<br>of campsites</li>
    <li>View and Manage Wait Lists</li>
    <li>View and Manage Campsites</li>
    <li>Manage Promotions (QR Codes, etc)</li>
    <li>Send & View Past Notifications</li>
    <li>Send Messages</li>
    <li>Provide site Rules that Users agree to</li>
  </ul></td>
  <td><ul>
    <!-- Collaborators -->
    <li>User</li>
    <li>Campsite (Create, Manage)</li>
    <li>Availability Schedule (Set Availability dates)</li>
    <li>Image (Campsite Images)</li>
    <li>Lottery (Create, Edit Lottery)</li>
    <li>Waiting List (View and Manage)</li>
    <li>Reservation (View and Manage)</li>
    <li>QR Code Service (Generate codes)</li>
    <li>Notification (Send)</li>
    <li>Message (Send)</li>
  </ul></td></tr>
</table>

<!-- Administrator -->
<table>
  <tr><th colspan="2">Administrator</th></tr>
  <tr><th>Responsibilities</th><th>Collaborators</th></tr>
  <tr><td><ul>
    <!-- Responsibilities -->
    <li>Administers and moderates the application infrastructure</li>
    <li>Act as Entrant</li>
    <li>Act as Campsite Owner</li>
    <li>Ban offending user/remove profiles</li>
    <li>Remove offending campsites/campsite owners</li>
    <li>Remove offending images</li>
    <li>Browse Campsites</li>
    <li>Browse Profiles</li>
    <li>Review Notifications</li>
    <li>Review Messages</li>
    <li>Review Images</li>
  </ul></td>
  <td><ul>
    <!-- Collaborators -->
    <li>User</li>
    <li>Entrant (Act as)</li>
    <li>CampsiteOwner (Act as, Remove)</li>
    <li>Campsite (Browse, Remove)</li>
    <li>Image</li>
    <li>Notifications (Review)</li>
    <li>Messages (Review)</li>
  </ul></td></tr>
</table>

<!-- Campsite -->
<table>
  <tr><th colspan="2">Campsite</th></tr>
  <tr><th>Responsibilities</th><th>Collaborators</th></tr>
  <tr><td><ul>
    <!-- Responsibilities -->
    <li>Maintain information about a campsite: name, description,<br>
        image, max occupancy, price, tags, rules, cancellation policy</li>
    <li>Can be listed in a a lottery</li>
    <li>Hold its owner</li>
    <li>Hold its location</li>
    <li>Hold its availability</li>
    <li>Hold its rating</li>
    <li>Hold its reservations</li>
    <li>Hold its QR code</li>
    <li>Holds name, details, occupancy, price, rules, cancellation policy</li>
    <li>Can reference a promotional image</li>
  </ul></td>
  <td><ul>
    <!-- Collaborators -->
    <li>CampsiteOwner</li>
    <li>Location</li>
    <li>Image</li>
    <li>AvailabilitySchedule</li>
    <li>Rating</li>
    <li>Reservation</li>
    <li>Lottery</li>
    <li>QRCode</li>
    <li>FirebaseService</li>
  </ul></td></tr>
</table>

<!-- Rating -->
<table>
  <tr><th colspan="2">Rating</th></tr>
  <tr><th>Responsibilities</th><th>Collaborators</th></tr>
  <tr><td><ul>
    <!-- Responsibilities -->
    <li>Maintain the score given (1-5 stars)</li>
    <li>Hold entrant who gave it</li>
    <li>Hold which campsite it is for</li>
    <li>Make sure the entrant had a past reservation at the campsite</li>
    <li>Allow the score to be updated (one rating per entrant per campsite)</li>
  </ul></td>
  <td><ul>
    <!-- Collaborators -->
    <li>Entrant</li>
    <li>Campsite</li>
    <li>Reservation</li>
  </ul></td></tr>
</table>

<!-- Image -->
<table>
  <tr><th colspan="2">Image</th></tr>
  <tr><th>Responsibilities</th><th>Collaborators</th></tr>
  <tr><td><ul>
    <!-- Responsibilities -->
    <li>Maintain the image data</li>
    <li>Hold who uploaded it</li>
    <li>Hold what it belongs to (e.g. campsite promo or profile image)</li>
  </ul></td>
  <td><ul>
    <!-- Collaborators -->
    <li>User</li>
    <li>Campsite</li>
    <li>Profile</li>
    <li>FirebaseService</li>
  </ul></td></tr>
</table>

<!-- Location -->
<table>
  <tr><th colspan="2">Location</th></tr>
  <tr><th>Responsibilities</th><th>Collaborators</th></tr>
  <tr><td><ul>
    <!-- Responsibilities -->
    <li>Have address/cordinates of a Campsite </li>
    <li>Filter Campsite by location </li>
    <li>Map for Entrants </li>
    <li>Campsite Owner, Campsite,Entrant </li>

  </ul></td>
  <td><ul>
    <!-- Collaborators -->
    <li>Campsite (Has its address/coordinates)</li>
    <li>Entrant (Filter by Location, Map)</li>
  </ul></td></tr>
</table>

<!-- QRCode -->
<table>
  <tr><th colspan="2">QRCode</th></tr>
  <tr><th>Responsibilities</th><th>Collaborators</th></tr>
  <tr><td><ul>
    <!-- Responsibilities -->
    <li>Generate unique code for each Campsite </li>
    <li>Scan to join lottery </li>
    <li>Scan to see the Campsite details </li>
  </ul></td>
  <td><ul>
    <!-- Collaborators -->
    <li>Campsite (Finds it, Shows details)</li>
    <li>Lottery (Scan code to join)</li>
    <li>Entrant (Scan the code)</li>
  </ul></td></tr>
</table>

<!-- Reservation -->
<table>
  <tr><th colspan="2">Reservation</th></tr>
  <tr><th>Responsibilities</th><th>Collaborators</th></tr>
  <tr><td><ul>
    <!-- Responsibilities -->
    <li>Can be accepted, declined and cancelled by the Entrant</li>
    <li>May be associated with a lottery</li>
    <li>Store a reference to the reserving user</li>
    <li>Stores the users selected/booked dates</li>
    <li>Stores a reference to the reserved campsite</li>
    <li>Contains all necessary information and the status of the resevation,<br> cancelled, active or otherwise</li>    
  </ul></td>
  <td><ul>
    <!-- Collaborators -->
    <li>Entrant (Accept, Decline)</li>
    <li>User (Reservation User)</li>
    <li>Campsite (Reserved Campsite)</li>
    <li>Lottery (Linked Lottery)</li>
    <li>AvailabilitySchedule</li>
    <li>FirebaseService (Stored Details/Status)</li>
  </ul></td></tr>
</table>

<!-- Lottery -->
<table>
  <tr><th colspan="2">Lottery</th></tr>
  <tr><th>Responsibilities</th><th>Collaborators</th></tr>
  <tr><td><ul>
    <!-- Responsibilities -->
    <li>Stores details about the lottery and its status (active, past)</li>
    <li>Selects the users who should book</li>
    <li>Can be joined from campsite details screen</li>
    <li>Allows people to join through the associated WaitingList</li>
    <li>Sends notifications to individuals when they win or lose</li>
    <li>Prompts winners to make resevations</li>
    <li>Keeps track of winners who have been drawn</li>
    <li>Bares a name, description, list of campsites, booking period,<br>waitlist capacity, winner count and registration period</li>
  </ul></td>
  <td><ul>
    <!-- Collaborators -->
    <li>CampsiteOwner (Creates and Edits Lottery)</li>
    <li>Campsite (In the Lottery)</li>
    <li>WaitingList</li>
    <li>Reservation (Winners Reserve)</li>
    <li>Notificaiton (Winner and Loser Results)</li>
    <li>FirebaseService</li>
  </ul></td></tr>
</table>

<!-- WaitingList -->
<table>
  <tr><th colspan="2">WaitingList</th></tr>
  <tr><th>Responsibilities</th><th>Collaborators</th></tr>
  <tr><td><ul>
    <!-- Responsibilities -->
    <li>Contain list of Entrants who have entered a lottery</li>
    <li>Pull Entrants from Waitlist when Lottery Drawn</li>
    <li>Pull Entrants from Waitlist when winner rejects/reservation cancelled</li>
  </ul></td>
  <td><ul>
    <!-- Collaborators -->
    <li>Entrant</li>
    <li>Lottery</li>
    <li>Reservation</li>
    <li>FirebaseService</li>
  </ul></td></tr>
</table>

<!-- System -->
<table>
  <tr><th colspan="2">System</th></tr>
  <tr><th>Responsibilities</th><th>Collaborators</th></tr>
  <tr><td><ul>
    <!-- Responsibilities -->
    <li>Automatically draw winners after registration period</li>
    <li>Automatically send notifications to winners</li>
    <li>Automatically send resevation/booking invites to entrants</li>
    <li>Ensures that next winner is selected if an entrant<br>declines or cancels</li>
    <li>Generate QR Codes</li>
    <li>(Likely much more automation, this one is likely to grow)</li>
  </ul></td>
  <td><ul>
    <!-- Collaborators -->
    <li>QRCodeService</li>
    <li>WaitList</li>
    <li>Lottery</li>
    <li>Entrant</li>
    <li>Notification</li>
    <li>FirebaseService</li>
  </ul></td></tr>
</table>

<!-- Notification -->
<table>
  <tr><th colspan="2">Notification</th></tr>
  <tr><th>Responsibilities</th><th>Collaborators</th></tr>
  <tr><td><ul>
    <!-- Responsibilities -->
    <li>Build notification with CSV or not</li>
    <li>Send cancelation notification to entrant</li>
    <li>Send reservation notification to entrant</li>
    <li>Send arbitrary notification to desired User (waitlist members or entrant with reservation)</li>
  </ul></td>
  <td><ul>
    <!-- Collaborators -->
    <li>Reservation (Confirmation and Cancellation Content)</li>
    <li>CreateCSVFile (Attatch a CSV File)</li>
    <li>WaitingList (Recipients)</li>
    <li>Entrant (Recipients)</li>
    <li>FirebaseService (Logs for Notification)</li>
  </ul></td></tr>
</table>

<!-- Message -->
<table>
  <tr><th colspan="2">Message</th></tr>
  <tr><th>Responsibilities</th><th>Collaborators</th></tr>
  <tr><td><ul>
    <!-- Responsibilities -->
    <li>Recieve Message from CampsiteOwner</li>
    <li>Send Message to Entrant(s)</li>
    <li>Save Message contents and details to Firebase</li>
  </ul></td>
  <td><ul>
    <!-- Collaborators -->
    <li>Entrant</li>
    <li>CampsiteOwner</li>
    <li>FirebaseService</li>
  </ul></td></tr>
</table>

<!-- AvailabilitySchedule -->
<table>
  <tr><th colspan="2">AvailabilitySchedule</th></tr>
  <tr><th>Responsibilities</th><th>Collaborators</th></tr>
  <tr><td><ul>
    <!-- Responsibilities -->
    <li> Grab information of the specific campsite and which days are selectable</li>
    <li> Show a calendar of the available dates</li>
    <li> Remove dates from availability of the campsite once a winner books them</li>
  </ul></td>
  <td><ul>
    <!-- Collaborators -->
    <li>Reservation (Revome Booked Days)</li>
    <li>Campsite (Days Availabe to Select)</li>
  </ul></td></tr>
</table>

<!-- CreateCSVFile -->
<table>
  <tr><th colspan="2">CreateCSVFile</th></tr>
  <tr><th>Responsibilities</th><th>Collaborators</th></tr>
  <tr><td><ul>
    <!-- Responsibilities -->
    <li>Create a CSV file using Reservation</li>
    <li>Support both reservation confirmation and cancellation</li>
  </ul></td>
  <td><ul>
    <!-- Collaborators -->
    <li>Reservation</li>
  </ul></td></tr>
</table>

<!-- QRCodeService -->
<table>
  <tr><th colspan="2">QRCodeService</th></tr>
  <tr><th>Responsibilities</th><th>Collaborators</th></tr>
  <tr><td><ul>
    <!-- Responsibilities -->
    <li>Generate non-promotional QR Code</li>
    <li>Generate promotional QR Code</li>
    <li>Save QR to Firebase</li>
    <li>Deeplink in app to campsite</li>
    <li>Apply Promotion</li>
  </ul></td>
  <td><ul>
    <!-- Collaborators -->
    <li>QRCode (Produce the Code)</li>
    <li>FirebaseService (Saves the Code)</li>
    <li>Campsite (DeepLink Targer)</li>
  </ul></td></tr>
</table>

<!-- FirebaseService -->
<table>
  <tr><th colspan="2">FirebaseService</th></tr>
  <tr><th>Responsibilities</th><th>Collaborators</th></tr>
  <tr><td><ul>
    <!-- Responsibilities -->
    <li>Store User Data</li>
    <li>Store Campsite Data</li>
    <li>Store Ratings</li>
    <li>Store Images</li>
    <li>Store QRCodes (this may not be necessary?)</li>
    <li>Store Reservations</li>
    <li>Store Lotteries</li>
    <li>Store Waiting Lists</li>
    <li>Store Notification Log</li>
    <li>Store Messages</li>
    <li>Store Availability Schedules</li>
  </ul></td>
  <td><ul>
    <!-- Collaborators -->
    <li>User</li>
    <li>Campsite</li>
    <li>Rating</li>
    <li>Image</li>
    <li>Location</li>
    <li>QRCode</li>
    <li>Reservation</li>
    <li>Lottery</li>
    <li>WaitingList</li>
    <li>Notification</li>
    <li>Message</li>
    <li>AvailabilitySchedule</li>
  </ul></td></tr>
</table>