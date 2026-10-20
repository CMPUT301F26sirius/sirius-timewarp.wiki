## User Interface Mockups and Storyboard Sequences
This page contains User Interface Mockups and Storyboard Sequences. To minimize the UI burden, Entrants, Campsite Owners and Admins share a common app interface. When additional higher-level privileges and functionality is required, additional options are appended to existing user interface components (e.g. additional special tabs for admins, drop downs to edit campsite from its public screen, etc). i.e. Every user can perform the same low privilege level tasks such as searching for campsites, viewing your own profile, scanning QR codes, entering lotteries etc. Managing these structures is an extension of the "base" app.

This minimizes the UI burden by allowing us to reuse critical components across user types. We don't want to program a bespoke interface for each type of user, we want to abstraction similar flows.

<!--
### Initial Planning

Each element below is a major screen/component. They may have additional elements, and states, but represent a high level view. Just because there is one "Screen" listed, does not mean that each of these below requires a single UI mock up. It may require multiple to demonstrate the user flows.

US 03.11.01 ("As an admin, I should be able to be a campsite owner and/or entrant with my admin profile.") is implicit.

- [x] **All: Landing Page**
    - User Stories
        - [x] US 01.09.01 - "As an entrant, I want to be identified by my device, so that I do not have to use a username and password."
        - [x] US 01.11.01 - "As an entrant, I want to see the app policy and guidelines."
    - Requirements
        - [x] If user is not registered by device ID, allow them to select between entrant, admin and campsite owner. They should not have to enter anything else
        - [x] Can have optional fields to fill out user profile information, but could also be filled out later in the profile. "Skip" button. 
        - [x] Small text to link to app policy 

- [x] **All: Home Screen**
    - Requirements
        - Browse
        - Lottery
        - Reservations
        - Alerts
        - Accounts

- [x] **All: Search/Browse Screen**
    - User Stories
        - [x] US 01.01.01 - "As an entrant, I want to search for campsites."
        - [x] US 01.01.02 - "As an entrant, I want to filter campsites by location, date, and number of guests."
        - [x] US 01.01.03 - "As an entrant, I want to see a list of campsites based on my filters."
        - [x] US 01.01.04 - "As an entrant, I want to see campsite summary information including name, location, maximum occupancy, and rating."
    - Requirements
        - [ ] Text entry feild for campsite names
        - [ ] Filter button that opens a filter selection screen
        - [ ] Scrollable list of sumarized campsites/campsite cards
        - [ ] Search button to confirm the query

- [x] **Administrator: Extended Search/Browse Screen**
    - User Stories
        - [x] US 03.04.01 - "As an admin, I want to browse campsites."
    - Requirements
        - [ ] All campsites tab, include those which are deleted.

- [x] **Campsite Owner: Extended Browse/Search Screen**
    - User Stories
        - [x] US 02.03.01 - "As a campsite owner, I want to view a list of my campsites."
    - Requirements
        - [ ] Should be appended to Browse/Search Screen
        - [ ] Adds a tab to view a list of campsite cards/summaries for campsites owned by this user.

- [x] **All: Filter Screen**
    - User Stories
        - [x] US 01.01.02 - "As an entrant, I want to filter campsites by location, date, and number of guests."
    - Requirements
        - [ ] A slide up/pop up screen that shows up while browsing
        - [ ] Sliders/Numeric Entry/Dropdowns for Various Options
        - [ ] Apply filters button

- [x] **Campsite Owner: Registration Screen**
    - User Stories
        - [x] US 02.01.01 - "As a campsite owner, I want to register my campsite with the app."
        - [x] US 02.01.02 - "As a campsite owner, I want to provide campsite details including name, location, description (amenities), maximum occupancy, map location, optional image, and tags."
    - Requirements
        - [ ] A form to submit:
        - [ ] Site name
        - [ ] Details/ammeneties
        - [ ] Location
        - [ ] Occupancy
        - [ ] Price
        - [ ] Rules & Cancellation Policy
        - [ ] Availability
        - [ ] Promotional images

- [x] **All: Detailed Campsite Screen**
    - User Stories
        - [x] US 01.01.05 - "As an entrant, I want to see details of a campsite."
        - [x] US 01.01.06 - "As an entrant, I want to join an active lottery from the campsite details screen."
        - [x] US 01.02.01 - "As an entrant, I want to join the waiting list for a campsite lottery."
        - [x] US 01.13.01 - "As an entrant, I want to give a rating for a campsite."
    - Requirements
        - [ ] A slide up/pop up screen that shows up after clicking a campsite card, or finding the site from other user flows
        - [ ] Name, details, location, owner, occupancy, price, rules & cancellation policy, availability, promo images
        - [ ] Any active lotterys that have the campsite included, should be listed somewhere on the details page so the entrant can:
            - [ ] Click the lottery card/summary to view its details and perform the desired actions
            - [ ] Join the lottery if it is active
            - [ ] Join the waiting list if it is in the booking period
        - [ ] List of lottery cards and join buttons
        - [ ] Option to give a 1-5 star rating if you have stayed at this camp

- [x] **Campsite Owner: Extended Detailed Campsite Screen**
    - User Stories
        - [x] US 02.01.04 - "As a campsite owner, I want to view details of my campsite."
        - [x] US 02.02.01 - "As a campsite owner, I want the system to generate a unique QR code that links to the campsite details."
        - [x] US 02.04.01 - "As a campsite owner, I want to list my campsite in a lottery for a certain period."
        - [x] US 02.06.01 - "As a campsite owner, I want to view the currently booked dates for my campsite."
        - [x] US 02.07.01 - "As a campsite owner, I want to view a list of active reservations."
    - Requirements
        - [ ] Should be appended to Detailed Campsite Screen
        - [ ] Should list reservations for this site (pending/cancalled/past/confirmed bookings)
        - [ ] Should list booked/reserved dates for this site
        - [ ] Should be able to generate a QR code
        - [ ] Allow the campsite owner to start making a lottery from the campsite being viewed
        - [ ] Edit button

- [x] **Administrator: Extended Detailed Campsite Screen**
    - User Stories
        - [x] US 03.01.01 - "As an admin, I want to remove registered campsites."
    - Requirements
        - [ ] Addd a delete button for admins to remove campsites

- [x] **Campsite Owner: Edit Campsite Details Screen**
    - User Stories
        - [x] US 02.01.03 - "As a campsite owner, I want to update details about my campsite."
    - Requirements
        - [ ] Should be accessed from the Detailed Campsite Screen by pressing a edit button.
        - [ ] A form to edit:
        - [ ] Site name
        - [ ] Details/ammeneties
        - [ ] Location
        - [ ] Occupancy
        - [ ] Price
        - [ ] Rules & Cancellation Policy
        - [ ] Availability
        - [ ] Promotional images

- [x] **Campsite Owner: Lottery Creation/Listing Screen**
    - User Stories
        - [x] US 02.04.01 - "As a campsite owner, I want to list my campsite in a lottery for a certain period."
        - [x] US 02.04.02 - "As a campsite owner, I want be able to list multiple campsites in a lottery for a certain period."
        - [x] US 02.04.03 - "As a campsite owner, I want to set a registration period."
        - [x] US 02.04.04 - "As a campsite owner, I want to set a booking period."
        - [x] US 02.04.05 - "As a campsite owner, I want to set the number of lottery winners."
        - [x] US 02.04.07 - "As a campsite owner, I want to optionally set a capacity for my lottery waitlist."
    - Requirements
        - [ ] There should be a button to start a lottery listing from both a general menu, or from a campsite itself.
        - [ ] Form to fill out
        - [ ] Input for booking period, registration period, selected campsites, number of winners, waitlist capacity

- [x] **All: Detailed Lottery Screen**
    - User Stories
        - [x] US 01.02.01 - "As an entrant, I want to join the waiting list for a campsite lottery."
        - [x] US 01.02.02 - "As an entrant, I want to leave the waiting list for a campsite lottery."
    - Requirements
        - [ ] A slide up/pop up screen that shows up after clicking a lottery card, or finding the lottery from other user flows
        - [ ] Join the lottery if it is active
        - [ ] Join the waiting list if it is in the booking period
        - [ ] Leave the waitlist if the user has joined
        - [ ] Reports your status (waitlisted) or, if you have won, links to the booking/reservation screen.

- [x] **Campsite Owner: Extended Detailed Lottery Screen**
    - User Stories
        - [x] US 02.04.06 - "As a campsite owner, I want to update my campsite lottery listing."
        - [x] US 02.09.01 - "As a campsite owner, I want to view a list of entrants who have joined the waitlist for my campsite lottery."
        - [x] US 02.10.01 - "As a campsite owner, I want to send notifications to entrants who have joined the waitlist for my campsite lottery."
    - Requirements
        - [ ] Should have an edit button for owners
        - [ ] An additional tab to view users in the waitlist should be avaialble
        - [ ] Should be able to interact with the waitlisted user cards to send a notification, or view their profile

- [x] **Campsite Owner: Edit Lottery Details Screen**
    - [x] User Stories
        - [x] US 02.04.06 - "As a campsite owner, I want to update my campsite lottery listing."
    - Requirements
        - [ ] Should be accessed from the Detailed Lottery Screen by pressing a edit button.
        - [ ] Form to fill out
        - [ ] Update input for booking period, registration period, selected campsites, number of winners, waitlist capacity

- [x] **Entrant: Reservation Screen**
    - User Stories
        - [x] US 01.04.01 - "As an entrant, if I win the lottery, I want to see available dates that I can reserve the campsite for."
        - [x] US 01.04.02 - "As an entrant, if I win a multiple campsite lottery, I want to choose which campsite to reserve and which dates I want."
        - [x] US 01.04.03 - "As an entrant, if I win the lottery, I want to decline a reservation if I changed my mind or if none of the remaining dates work for me."
        - [x] US 01.07.01 - "As an entrant, I want to cancel my campsite reservation."
        - [x] US 02.11.01 - "As a campsite owner, I want entrants to confirm that they have read the campsite rules and policies before confirming their reservation."
    - Requirements
        - [ ] Show the available dates in a calander view of some sort
        - [ ] If the corresponding lottery contains multiple sites, they should be listed (with summarized information) for the user to select for their booking.
            - [ ] List of cards, show price etc.
        - [ ] Allow the user to select which dates they want from the available dates.
        - [ ] There should be a confirm reservation button that becomes avaialble after dates and site are selected
        - [ ] There should also be a decline button if they wish not to reserve
        - [ ] When confirm is pressed, open confirmation screen
        - [ ] When cancelled is pressed, open cancellation screen
        - [ ] If the reservation is confirmed, this screen should show only the required information
            - [ ] There should be a cancel button
            - [ ] There should be a button to view the confirmation screen
        - [ ] Reservation can be in the booking, booked or cancelled state
        - [ ] The user needs to be prompted with the rules and policies screen before reserving. This could be a link to the policy screen, and a check box to confirm they have agreed before they can reserve.

- [x] **Entrant: Reservation Rules & Policy Screen**
    - User Stories
        - [x] US 02.11.01 - "As a campsite owner, I want entrants to confirm that they have read the campsite rules and policies before confirming their reservation."
    - Requirements
        - [ ] Screen to display campsite rules and policy, that must be agreed to before they can confirm.

- [x] **Entrant: Reservation Confirmation Screen**
    - User Stories
        - [x] US 01.04.01 - "As an entrant, I want to receive confirmation of my campsite reservation."
        - [x] US 01.05.02 - "As an entrant, I want to receive reservation by notification or downloadable CSV."
    - Requirements
        - [ ] Show information that ensures the users confirmation has been registered by the system
        - [ ] Big ass green check mark
        - [ ] Date, site, price, etc
        - [ ] Should include a button to download a confirmation CSV

- [x] **Entrant: Reservation Cancellation Screen**
    - User Stories
        - [x] US 01.07.02 - "As an entrant, I want to receive confirmation of my campsite cancellation by notification or downloadable CSV."
    - Requirements
        - [ ] Show information that ensures the users cancellation has been registered by the system
        - [ ] Big ass grey check mark
        - [ ] Date, site, price refunded, etc
        - [ ] Should include a button to download a cancellation CSV

- [x] **All: Active/Booking/Past Reservation List Screen**
    - User Stories
        - [x] US 01.06.01 - "As an entrant, I want to view a list of my active reservations."
        - [x] US 01.06.02 - "As an entrant, I want to view a list of my past reservations."
    - Requirements
        - [ ] Show cards for reservations. This includes reservations that:
            - [ ] Have already passed
            - [ ] Have been cancelled
            - [ ] Are booked
            - [ ] Are won, but not booked yet
        - [ ] There should be a way to sort and filter
        - [ ] Won but unbooked reservations should be at the top, as they are time sensitive.
        - [ ] Include notification number/icon for unbooked reservations in the reservation tab
        - [ ] Depending on the state of a reservation, there should be a callout/button to manage, or book

- [x] **Campsite Owner: Extended Active/Booking/Past Reservation List Screen**
    - User Stories
        - [x] US 02.07.01 - "As a campsite owner, I want to view a list of active reservations."
        - [x] US 02.07.03 - "As a campsite owner, I want to view a list of cancelled reservations."
        = [x] US 01.05.01 - "User should be shown confirmation of campsite reservation, confirmation should only be shown after back end verifies correctness."
        - [x] US 02.08.01 - "As a campsite owner, I want to reject a reservation."
        - [x] US 02.12.01 - "As a campsite owner, I want to message a user who is reserving my campsite."
    - Requirements
        - [ ] Additional tabs for the user stories above
        - [ ] This information should also be accessible under each respective campsite for owners/admins. They should be able to manage the reservation from here, or interact with an embeded view in the campsite details.
        - [ ] Should have a button to reject reservations on each reservation summary/card if it is in the confirmed/booking state
        - [ ] Should have a button to message the user of a reservation, and prompt input

- [x] **All: Waitlisted/Won Lottery List Screen**
    - User Stories

    - Requirements
        - [ ] See lotteries you are/have been a part of

- [x] **All: Notifications Screen**
    - User Stories
        - [x] US 01.03.01 - "As an entrant, I want to receive a notification when I win the campsite lottery."
        - [x] US 01.03.02 - "As an entrant, I want to receive a notification when I lose the campsite lottery."
        - [x] US 01.05.02 - "As an entrant, I want to receive reservation by notification or downloadable CSV."
        - [x] US 01.07.02 - "As an entrant, I want to receive confirmation of my campsite cancellation by notification or downloadable CSV."
    - Requirements
        - [ ] List of notifications. Show all types in mock up.

- [x] **Campsite Owner: Extended Notifications Screen**
    - User Stories
        - [x] US 02.10.02 - "As a campsite owner, I want to view a list of all notifications I have sent."
    - Requirements
        - [ ] Add a tab to view not just notifications you have recieved, but those you have sent, and the recipient.

- [x] **Administrator: Extended Notifications Screen**
    - User Stories
        - [x] US 03.08.01 - "As an admin, I want to review logs of all notifications."
    - Requirements
        - [ ] Add a tab to view every notification sent

- [x] **All: Messages Screen**
    - User Stories
        - [x] US 02.12.01 - "As a campsite owner, I want to message a user who is reserving my campsite."
    - Requirements
        - [ ] Screen for messages you have recieved

- [x] **Administrator: Extended Messages Screen**
    - User Stories
        - [x] US 03.12.01 - "As an admin, I want to review logs of all messages from campsite owners to entrants who reserved their campsite."
    - Requirements
        - [ ] Admin should be able to view all messages that have been sent, not just those they have receieved

- [x] **All: Profile Screen**
    - User Stories
        - [x] US 01.07.03 - "As an entrant, I want to update my personal information, such as name, email, and phone number, on my profile."
        - [x] US 01.08.01 - "As an entrant, I want to delete my profile."
    - Requirements
        - [ ] A slide up/pop up screen that shows up after clicking on a user, or other flow
        - [ ] Should include an edit icon, such that the user can edit the profile feilds if it is their own profile they are viewing (US 01.07.03)
        - [ ] Should include a delete profile icon if the profile belongs to the user. A confirmation pop up should follow.

- [x] **Administrator: Extended Profile Screen**
    - User Stories
        - [x] US 03.02.01 - "As an admin, I want to remove profiles."
        - [x] US 03.07.01 - "As an admin, I want to remove campsite owners that violate app policy."
    - Requirements
        - [ ] Additional button to delete user/profile and confirm deletion.

- [x] **Administrator: Browse Profiles Screen**
    - User Stories
        - [x] US 03.04.01 - "As an admin, I want to browse campsites."
    - Requirements
        - [ ] Allow admins to browse all profiles.
        - [ ] When they click a profile card, they can view and delete the profile.

- [x] **Administrator: Browse Images Screen**
    - User Stories
        - [x] US 03.06.01 - "As an admin, I want to browse uploaded images so I can remove them if necessary."
    - Requirements
        - [ ] Option to confirm and delete images.

- [x] **All: Account Screen**
    - User Stories
        - [x] US 01.07.03 - "As an entrant, I want to update my personal information, such as name, email, and phone number, on my profile."
        - [x] US 01.08.01 - "As an entrant, I want to delete my profile."
        - [x] US 01.10.01 - "As an entrant, I want to opt out of receiving notifications."
        - [x] US 01.11.01 - "As an entrant, I want to see the app policy and guidelines."
    - Requirements
        - [ ] Options to opt out of notifications
        - [ ] Option to view/edit profile. Could pop up the users profile screen, or embed it here.
        - [ ] Small text to link to app policy

- [x] **All: QR Code Scan Screen**
    - User Stories
        - [x] US 01.12.01 - "As an entrant, I want to view campsite details by scanning the promotional QR code."
    - Requirements
        - [ ] Screen to scan a QR code
        - [ ] When scanned, navigates you to "Browse" and automatically opens the corresponding campsite screen/pop up

- [x] **All: App Policy Screen**
    - User Stories
        - [x] US 01.11.01 - "As an entrant, I want to see the app policy and guidelines."
    - Requirements
        - [ ] Screen/pop up to display app policy
### Proposed Layout

- -> Search//Filter/Browse Campsites
    - -> Options: All Campsites, My Campsites (If Campsite Owner)

- -> Detailed Campsite Screen
    - -> Options: Mange Campsite & Lotteries (If Campsite Owner/Administrator)
    - -> Reservations List Also Displayed Here For This Particular Campsite (If Campsite Owner/Administrator)
    - -> Lotteries List Also Displayed Here For This Particular Campsite

- -> Detailed Lottery Screen
    - -> Options: Manage Lottery (If Campsite Owner/Administrator)

- -> Reservations List Screen
    - -> Options: My Reservations, Reservations With Me (If Campsite Owner), All Reservations (If Administrator)
    - -> Split Up By: Active, Past, Cancelled, Confirmed, Pending

- -> Lotteries List Screen
    - -> Options: Entered Lotteries, All Lotteries, My Lotteries (If Campsite Owner)
    - -> Split Up By: Waitlisted, Won

- -> Notifications
    - -> Options: My Notifications, Sent Notifications (If Campsite Owner), All Notifications (If Administrator)
-->

### User Interface Mockups
Diagram the layout of your main user interface and major dialogs, with comments describing the important elements.
To keep things simple, we omit confirmation dialogues, as these are reusable elements, but it can be assumed that safegaurds are in place. Other input is also implicit, such as send message which would prompt a dialog box.

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part2/mockup/final-mockup-flat.pdf]]

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part2/mockup/final-mockup-flat.jpg]]
`The above files contain the most up to date descriptions and User Story references.`

### Storyboard Sequences
Diagram storyboard sequences of using your application, with transitions between different states of the user interface, caused by the user manipulating the controls or providing input.

To keep things simple, we omit confirmation dialogues, as these are reusable elements, but it can be assumed that safegaurds are in place. Other input is also implied, such as send message which would prompt a dialog box.

The list of story boards bellow is not exhastive, but includes the most important interactions outlined in the project description. More specific user flows can be inferred from the user interface mock ups, which inslude the relevant user stories and description.

<!--

**Storyboard 1: User Signs Up, Enters Lottery, Wins Lottery and Makes Booking**

Relevant user stories under each frame.

**Storyboard 2: Admin Signs Up, Finds Violating Content, Goes To Remove Cotnent, Goes Back To Confirm It Is Gone**

Relevant user stories under each frame.

**Storyboard 3: Cmapsite Owner Signs Up, Skips FIlling In Information, Attempts To Register Camp, Must Fill Profile First**

Relevant user stories under each frame.

**Storyboard 4: Send waitlisted notif**

Relevant user stories under each frame.

**Storyboard 5: Send reserving message**

Relevant user stories under each frame.

-->

**Storyboard 1: Entrant Make Reservation**

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part2/storyboards/story1-Entrant_Make_Reservation.pdf]]

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part2/storyboards/story1-Entrant_Make_Reservation.png]]

**Storyboard 2: Entrant Manage & Cancel Reservation**

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part2/storyboards/story2-Entrant_Manage_and_Cancel_Reservation.pdf]]

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part2/storyboards/story2-Entrant_Manage_and_Cancel_Reservation.png]]

**Storyboard 3: Entrant Browse & View Lottery Details**

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part2/storyboards/story3-Entrant_Browse_View_Details_Join_Lotteries_and_Wait_Lists.pdf]]

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part2/storyboards/story3-Entrant_Browse_View_Details_Join_Lotteries_and_Wait_Lists.png]]

**Storyboard 4: Account Registration & Account Managment**

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part2/storyboards/story4-Landing_and_Account_Setup+Management.pdf]]

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part2/storyboards/story4-Landing_and_Account_SetupManagement.png]]

**Storyboard 5: Owner Browse, Create Campsites and Start Lotteries**

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part2/storyboards/story5-Owner-browse-and-lottery.pdf]]

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part2/storyboards/story5-Owner-browse-and-lottery.png]]

**Storyboard 6: Owner's Reservations Management and Alerts**

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part2/storyboards/story6-Owner manage reservations and alerts.pdf]]

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part2/storyboards/story6-Owner manage reservations and alerts.png]]

**Storyboard 7: Entrant Browse Alerts (Messages & Notifications)**

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part2/storyboards/story7-entrant-alerts.pdf]]

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part2/storyboards/story7-entrant-alerts.png]]

**Storyboard 8: Admin Browse and Moderate Campsites, Users & Images**

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part2/storyboards/story8-admin-moderate.pdf]]

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part2/storyboards/story8-admin-moderate.png]]

**Storyboard 9 Admin View Logged Messages & Notifications**

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part2/storyboards/story9-admin-logs.pdf]]

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part2/storyboards/story9-admin-logs.png]]

**Storyboard 10**

**Storyboard 11**

**Storyboard 12**

### AI Citation

Figma's AI model was accessed on October 19th to generate the basis of the UI-Mockup, with the following prompts:

*1. Campsite booking app. Tree possible users: user , campsite owner, admin. Log in with the device no usernam or password. Future logins authenticate the device. Search campsite, add ,delete, etc. Rating*

That created 8 screen template

*2. Add a cancelation screen :  Show information that ensures the users cancellation has been registered by the system Big ass grey check mark Date, site, price refunded, etc Should include a button to download a cancellation CSV*

What it generated was incomplete and in some places incorrect, but it provided us with a foundation and some basics screens to build upon, expand, and fit to our criteria.