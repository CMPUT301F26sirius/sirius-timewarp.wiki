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

**Start a lottery.** The Lotteries screen has a Create lottery button above the Entered and Booking tabs, giving owners a direct way to start the form.

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/create_lottery.png|width=180px]]

**Choose campsites.** The first step uses checkboxes so an owner can include multiple campsites in one lottery. The button is disabled until a campsite is selected.

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/create_lottery_mult_camps.png|width=180px]]

**Complete the lottery form.** The second step collects the winner count, waitlist capacity, and separate date ranges for registration and booking.

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/create_lottery_mult_camps2.png|width=180px]]

**Edit campsite selection.** The edit flow highlights the campsite already included in the lottery and shows checkboxes for the other available campsites.

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/edit_lottery.png|width=180px]]

**Review existing lottery settings.** The second editing step loads the current winner count, waitlist capacity, registration dates, and booking dates before the owner saves their changes.

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/edit_lottery2.png|width=180px]]

### Lottery participation and sharing

**Lottery details and management.** The details screen groups registration dates, booking dates, winner count, waitlist usage, and included campsites. It also provides entry points for editing, viewing the waitlist, and inviting editors.

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/lottery_details.png|width=180px]]

**Join a lottery.** When entry is available, applicants can use the Join lottery button directly from the details screen.

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/join_lottery.png|width=180px]]

**Leave the waitlist.** After joining, the screen shows the applicant's waitlist status, updates the waitlist count, and changes the primary action to Leave waitlist.

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/leave_lottery.png|width=180px]]

**Booking-period state.** Once the lottery reaches its booking period, the details screen shows a disabled Booking period button where the entry action normally appears.

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/lottery_detaills2.png|width=180px]]

**Share editing access.** The Lottery Invite screen lists eligible campsite owners and admins, with controls to invite an editor or revoke existing access.

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/lottery_invite.png|width=180px]]

### Messages and notifications

**Separate navigation tabs.** The Browse screen shows Messages and Notifications as separate destinations in the bottom navigation.

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/message.png|width=180px]]

**Messages inbox.** The dedicated Messages screen groups direct messages by conversation and shows the latest message in each conversation card.

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/messages.png|width=180px]]

**Conversation previews.** The inbox uses a `You:` prefix when the latest message was sent by the signed-in user, so users can tell at a glance who replied last.

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/message_screenshot2.png|width=180px]]

**Direct message thread.** Opening a conversation shows incoming and outgoing messages on opposite sides, with a reply field and Send button at the bottom.

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/message_screenshot3.png|width=180px]]

**Dedicated notifications screen.** Notifications appear in their own list, with the message, sender, and recipient shown on each card.

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/notification.png|width=180px]]

**Admin notification filters.** The admin view adds an All Notifications option alongside Incoming and Outgoing.

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/notification2.png|width=180px]]

**Outgoing notification view.** The Outgoing filter lets users switch from notifications they received to notifications they sent.

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/notification3.png|width=180px]]

### Admin log and moderation

**Admin Log.** The redesigned Log groups moderation tools into Profiles, Images, and Messages tabs.

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/admin_log.png|width=180px]]

**Messages tab in the Log.** The Messages tab is accessible from the same screen as the Profiles and Images tabs.

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/admin_log_messages.png|width=180px]]

**Browse profiles.** The Profiles tab displays user cards with role labels so admins can identify entrants, campsite owners, and admins.

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/admin_delete_profiles.png|width=180px]]

**Open profile details.** Selecting a user opens a dialog with their profile information and a Delete Account action.

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/admin_delete_profiles2.png|width=180px]]

**Review the account before deleting.** The profile dialog keeps the selected user's details visible alongside the Delete Account and Close controls.

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/admin_delete_confirm.png|width=180px]]

**Delete multiple images.** The Images tab lets admins select uploads and shows the number selected on the bulk-delete button. Each entry identifies its uploader.

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/admin_delete_images.png|width=180px]]

**Moderate a campsite or its owner.** Campsite details give admins separate actions for removing the campsite and removing the campsite owner.

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/admin_remove_campsiteORowner.png|width=180px]]

**Confirm owner removal.** The confirmation dialog explains that removing an owner also deletes their campsites and associated records, and gives the admin a chance to cancel.

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/admin_remove_campsiteORowner2.png|width=180px]]

**Moderate ratings and reviews.** The Reviews section gives admins separate Remove review and Remove rating controls on a campsite review card.

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/admin_delete_campsite%26review.png|width=180px]]

**Confirm rating and review deletion.** The confirmation dialog tells the admin that the rating and review will be permanently deleted before they choose Cancel or Delete.

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/admin_delete_campsite%26review2.png|width=180px]]

### Account and profile

**Manage Account.** The account screen groups notification preferences, the user-type selector, and separate Update profile and Delete profile actions.

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/update_profile.png|width=180px]]

**Edit profile details.** The Update Profile screen brings name, email, phone, profile photo, and interests into one form, with character counts beneath the text fields.

[[https://github.com/CMPUT301F26sirius/sirius-timewarp/wiki/media/part4/storyboard/update_profile2.png|width=180px]]

## AI Citation

Figma's AI model was accessed on October 19th to generate the basis of the UI-Mockup, with the following prompts:

*1. Campsite booking app. Tree possible users: user , campsite owner, admin. Log in with the device no usernam or password. Future logins authenticate the device. Search campsite, add ,delete, etc. Rating*

That created 8 screen template

*2. Add a cancelation screen :  Show information that ensures the users cancellation has been registered by the system Big ass grey check mark Date, site, price refunded, etc Should include a button to download a cancellation CSV*

What it generated was incomplete and in some places incorrect, but it provided us with a foundation and some basics screens to build upon, expand, and fit to our criteria.