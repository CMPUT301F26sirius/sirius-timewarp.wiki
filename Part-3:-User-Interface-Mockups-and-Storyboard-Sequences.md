In this deliverable, we address [feedback on our storyboard](https://github.com/CMPUT301F26sirius/sirius-timewarp/issues/82) and [feedback on our ui mock ups](https://github.com/CMPUT301F26sirius/sirius-timewarp/issues/81). Instead of uploading our [whole mock up](https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/Part-2:-User-Interface-Mockups-and-Storyboard-Sequences) again, we address the feedback, bullet by bullet, for screens which have to be tweaked.

## User Interface Mockups Updates

Feedback: **Users should not be allowed to register as an admin...**

Action: **Added admin pin**

<img src="https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part3/mockup/individual/admin-pin.png" width="130">

<hr>

Feedback: **“Pet Friendly” is the best term to use**

Action: **Fixed mock up**

<img src="https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part3/mockup/individual/pet-friendly.png" width="130">

<hr>

Feedback: **User and campsite look similar**

Action: **Permissions are handled appropriately in app**

<hr>

Feedback: **"Booked and Booking might be confusing for users. Try “Reserved” and “Pending” or come up with something else with the team"**

Action: **Addressed in app. Mock below.**

<img src="https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part3/mockup/individual/booking.png" width="130">

<hr>

Feedback: **“You are on your way!” and other headings are larger than the actual header...sizing and a match between pages matters.s**

Action: **Addressed in app. We use a composable to enforce consistent style.**

<hr>

Feedback: **“The dates of the stay aren’t explicitly stated at first glance on the reservation card"**

Action: **Dates of stay are highlighted in green on our present mock up, including month dates and the month. However, we will probably implement this differently in the actual app.**

<hr>

Feedback: **"The notifications seem to be missing a button on the user side because the owner has a ‘Sent’ tab, making the UI look awkward."**

Action: **Exclude receive tab in entrant ui**

<img src="https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part3/mockup/individual/no-recv.png" width="130">

<hr>

Feedback: **“optionally add more into “What’s here” during production"**

Action: **Will likely add in production.**

<hr>

Feedback: **“When rejecting reservations, softer wording is recommended"**

Action: **To be addressed in app. Mock up that includes softer wording.**

<img src="https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part3/mockup/individual/softer-wording.png" width="130">

## Storyboard Sequences Updates

Feedback: **Make sure the user doesn’t receive “you cancelled before …” as a notification if the owner is cancelling their reservation. It will not make sense if that is the case. Minor issue, optional.**

Action: **Will be addressed in app. You cancelled, is in the case that you cancel your own reservation. There will be a different notification if a owner cancels/rejects a users notification.**

<hr>

Feedback: **For Admin, try to have confirmation dialogs pop up before they delete, otherwise you may accidentally delete campsites while testing.**

Action: **Were omitted from storyboards for the sake of simplicity. Confirmation dialogues will be mandated for any sensitive user actions for our final product.**

Issue: [Confirmation Dialogues For Sensitive User Actions](https://github.com/CMPUT301F26sirius/sirius-timewarp/issues/137)

<hr>

Feedback: **The full log could have export functionality for admins.**

Action: **Will be integrated into product. A simple button will do, and does not require mock up.**

Issue: [Admin Export Log Functionality](https://github.com/CMPUT301F26sirius/sirius-timewarp/issues/138)

## AI Citation

Figma's AI model was accessed on October 19th to generate the basis of the UI-Mockup, with the following prompts:

*1. Campsite booking app. Tree possible users: user , campsite owner, admin. Log in with the device no usernam or password. Future logins authenticate the device. Search campsite, add ,delete, etc. Rating*

That created 8 screen template

*2. Add a cancelation screen :  Show information that ensures the users cancellation has been registered by the system Big ass grey check mark Date, site, price refunded, etc Should include a button to download a cancellation CSV*

What it generated was incomplete and in some places incorrect, but it provided us with a foundation and some basics screens to build upon, expand, and fit to our criteria.