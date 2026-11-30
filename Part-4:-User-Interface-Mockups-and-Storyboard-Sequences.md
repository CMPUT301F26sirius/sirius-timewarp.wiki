In this deliverable, we [update our storyboard](https://github.com/CMPUT301F26sirius/sirius-timewarp/issues/156) and [update our ui mock ups](https://github.com/CMPUT301F26sirius/sirius-timewarp/issues/157). Instead of uploading our [whole mock up](https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/Part-2:-User-Interface-Mockups-and-Storyboard-Sequences), we only elaborate on what changed. In this part, most changes were not done in mock-ups ahead of time. Therefore, we use this deliverable as an opportunity to review what changed from our initial mock ups to our final submission.

## User Interface Mockups Updates


Most Notable Changes:
- Addition of review interface #165, #33
- Refactored Messaging Interface
- Refactored Notification Interface
- New Lottery Sharing Interface
- Rating & Review user UI & admin delete options
- Split Alerts Into Messages & Notifications
- Log now has Images, Profiles, Messages
- Fully refactored admin log instead of moderate
- Form for creating lotteries changed

## Storyboard Sequences Updates

Most Notable Changes:
- Lottery form flow
Updated Create Lottery Flow: Now matches the flows in which you can create and edit lottery in the app:

[Updated-Create-Lottery](https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/Updated-Lottery-Form.pdf)

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/Updated-Lottery-Form.png]]

Updated Join Lottery Flow: Now matches the flow, that active and waitlist joins flows are identical:

Added Review Campsite Flow: Now shows review flow via campsite:

[Updated-Join-Lottery](https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/Updated-Entrant-Browse.pdf)

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/Updated-Entrant-Browse.png]]


## UI/Mockups updates
### Lottery creation and editing

The initial Create Lottery and Edit Lottery mockups put campsite selection, dates, winner count, and waitlist capacity on one long form. In Part 4, both flows use two steps. The owner first selects the campsites, then sets the winner count, waitlist capacity, and date ranges. Each period has a single date-range control. The edit flow opens with the lottery’s existing selections and settings filled in.

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/create_lottery.png|width=180px]]
[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/create_lottery_mult_camps.png|width=180px]]
[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/create_lottery_mult_camps2.png|width=180px]]

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/edit_lottery.png|width=180px]]
[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/edit_lottery2.png|width=180px]]

### Lottery details and waitlist status

The initial Lottery Details mockup showed start dates, end dates, winner count, and capacity in separate field-style boxes. Part 4 condenses them into a summary and shows waitlist usage as a count against capacity. Joining now leads to an explicit “You're on the waitlist” message and a Leave waitlist button. The booking-period screenshot shows a disabled Booking period action. On the management view, the inline entrant list from the mockup becomes a separate View Waitlist action.

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/lottery_details.png|width=180px]]
[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/join_lottery.png|width=180px]]
[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/leave_lottery.png|width=180px]]
[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/lottery_detaills2.png|width=180px]]

### Lottery editor access

The initial owner mockup showed an Edit lottery button on the details screen. Part 4 adds an Invite editors action that opens a dedicated screen for granting or revoking editing access for campsite owners and admins.

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/lottery_invite.png|width=180px]]

### Messages

The initial mockup grouped Messages and Notifications under one Alerts tab. Part 4 gives each a separate bottom navigation tab. The Messages screen groups direct messages by conversation and previews the latest message, with a `You:` prefix for outgoing replies. Opening a conversation shows the conversation history and a reply field.

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/message.png|width=180px]]
[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/messages.png|width=180px]]
[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/message_screenshot2.png|width=180px]]
[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/message_screenshot3.png|width=180px]]

### Notifications

The initial Alerts mockup already planned received, sent, and admin-wide views. In Part 4, those views appear on the dedicated Notifications screen as Incoming, Outgoing, and All Notifications, depending on the user's role. The cards shown in Part 4 present the message, sender, and recipient in a simpler layout.

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/notification.png|width=180px]]
[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/notification2.png|width=180px]]
[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/notification3.png|width=180px]]

### Admin log, profiles, and images

The initial design put Users and Images in Moderation and the message log in Alerts. Part 4 brings Profiles, Images, and Messages together under Log. Profile cards show each user's role and open a details dialog with the Delete Account action. Image moderation expands from removing images individually to selecting multiple uploads and deleting them as a batch.

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/admin_log.png|width=180px]]
[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/admin_log_messages.png|width=180px]]
[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/admin_delete_profiles.png|width=180px]]

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/admin_delete_profiles2.png|width=180px]]
[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/admin_delete_confirm.png|width=180px]]
[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/admin_delete_images.png|width=180px]]

### Campsite, rating, and review moderation

The initial admin Campsite Details mockup showed a Remove Campsite button. Part 4 adds a separate Remove Campsite Owner action and a confirmation dialog explaining what happens to the owner's campsites and related records. The original user mockup showed a star-rating dialog. The Part 4 admin screenshots show a Reviews section with written feedback, separate controls for removing reviews and ratings, and a permanent-deletion confirmation.

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/admin_remove_campsiteORowner.png|width=180px]]
[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/admin_remove_campsiteORowner2.png|width=180px]]
[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/admin_delete_campsite%26review.png|width=180px]]
[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/admin_delete_campsite%26review2.png|width=180px]]

### Account and profile

The initial Manage Account mockup included a notification preference and actions to update or delete a profile. Part 4 adds a User Type selector and displays the current notification setting as Notifications: On. The profile form keeps the original contact fields and photo control, adds character counts, and expands the displayed interest choices from Camping and Browsing to include Hiking and Other.

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/update_profile.png|width=180px]]
[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/update_profile2.png|width=180px]]

## AI Citation

**ChatGPT (OpenAI), November 30, 2026.** We used ChatGPT to compare the original Part 2 mockups and storyboards with our Part 4 app screenshots, draft descriptions of the major interface changes, and format the image links for the GitHub wiki.

**Prompt used**

> compare relatable screens from initial mock up and describe major changes for my screenshots

Figma's AI model was accessed on October 19th to generate the basis of the UI-Mockup, with the following prompts:

*1. Campsite booking app. Tree possible users: user , campsite owner, admin. Log in with the device no usernam or password. Future logins authenticate the device. Search campsite, add ,delete, etc. Rating*

That created 8 screen template

*2. Add a cancelation screen :  Show information that ensures the users cancellation has been registered by the system Big ass grey check mark Date, site, price refunded, etc Should include a button to download a cancellation CSV*

What it generated was incomplete and in some places incorrect, but it provided us with a foundation and some basics screens to build upon, expand, and fit to our criteria.