# GHL workflow triggers and actions

Last checked against HighLevel's help pages: 23 December 2026. HighLevel adds and renames these often, so treat this as a guide and not the full list.

How to use it:
- Prefer the names under "Confirmed". Each one appears in HighLevel's own help pages.
- If something isn't here, don't say GHL can't do it. Say you can't confirm it, and send the user to the search box in the workflow builder or HighLevel's help pages.

---

## Triggers

A workflow can have more than one trigger. Each trigger is a separate way in, so check that every step makes sense whichever one started it.

### Confirmed

**Contacts, notes and tasks**
- Contact Created
- Contact Changed
- Contact Tag: a tag is added or removed. Filter it to one tag, or it can fire for any of them.
- Contact DND
- Contact Engagement Score
- Birthday Reminder
- Custom Date Reminder
- Trigger Link Clicked
- Note Added
- Note Changed
- Task Added
- Task Completed
- Task Reminder

**Forms and pages**
- Form Submitted
- Survey Submitted
- Funnel/Website Page View
- Facebook Lead Form Submitted
- LinkedIn Lead Form Submitted
- TikTok Form Submitted

**Messages and calls**
- Customer Replied: a contact replies to a message. Filters include reply channel, phrases and tags. HighLevel's page doesn't say whether someone's very first message counts, so tell the user to test that.
- Inbound Email: any email received in the mailbox, including from people who aren't contacts yet
- User Replied: someone on the team sends a message from the conversation view. Messages sent by workflows don't fire it.
- Email Events: opened, clicked, unsubscribed, bounced
- Messaging Error - SMS: a text came back undelivered with one of the listed error codes
- Call Details: filter by direction and status, such as busy, no answer or voicemail
- Transcript Generated
- Facebook Comment(s) On A Post
- Instagram Comment(s) On A Post

**Appointments**
- Appointment Status: filter by New, Confirmed, Cancelled, Showed, No-show or Invalid. One HighLevel page also mentions Rescheduled, so look for it in the account. There is no "Booked" status.
- Customer Booked Appointment: only fires when the customer books for themselves. It doesn't fire for bookings made by the team or for recurring appointments, so use Appointment Status if those matter.

**Opportunities**
- Opportunity Created
- Opportunity Changed
- Opportunity Status Changed
- Pipeline Stage Changed

**Payments and shop**
- Invoice: filter by status, such as sent, paid or overdue
- Payment Received
- Order Submitted
- Subscription
- Refund
- Estimates
- Abandoned Checkout
- Product Review Submitted
- Coupon Code Applied, Coupon Code Redeemed, Coupon Code Expired, Coupon Redemption Limit Reached
- Shopify Abandoned Cart

**Courses, communities and client portal**
- Offer Access Granted, Offer Access Removed
- Product Access Granted, Product Access Removed
- Category Completed, Product Completed
- Courses New Sign Up
- Group Access Granted, Group Access Revoked
- Client Portal File Uploaded
- Client Portal User Signup
- Loyalty triggers, such as Loyalty Points Earned

**System**
- Inbound Webhook: an outside system sends data to the workflow's URL. It's a premium trigger.
- Scheduler: runs on a schedule and doesn't need a contact

---

## Actions

### Confirmed

**Contacts**
- Create Contact, Find Contact, Update Contact Field, Delete Contact
- Add Contact Tag, Remove Contact Tag
- Assign to User, Remove Assigned User
- Add/Remove Contact Followers
- Add Note, Add Task
- Edit Conversation
- Disable/Enable DND
- Copy Contact: copies the contact to another sub-account
- Modify Contact Engagement Score

**Messages**
- Send Email, Send SMS, WhatsApp, Messenger, Instagram DM, GMB Messaging, Send Live Chat Message
- Reply in Comments, Facebook Interactive Messenger, Instagram Interactive Messenger
- Call
- Voicemail: leaves a recorded message
- Manual Action: asks a team member to do something by hand
- Send Slack Message
- Send Internal Notification: messages your team by email, in-app notification, SMS or WhatsApp. The WhatsApp action above is for contacts.
- Send Review Request
- Conversation AI

**Sending data**
- Webhook and Custom Webhook
- Google Sheets: add, update or look up rows

**Logic and tools**
- If Else, Wait Step, Goal Event, Split, Drip Mode
- Go To: jumps to another step in the same workflow. It can't send a contact to a different workflow.
- Add to Workflow: puts the contact into a different workflow
- Remove from Workflow
- Update Custom Value, Arrays, Text Formatter, Math Operation, Custom Code
- AI Prompt

**Appointments and opportunities**
- Update Appointment Status
- Generate One Time Booking Link
- Create/Update Opportunity: also moves an opportunity to another stage
- Remove Opportunity

**Payments and documents**
- Stripe One-Time Charge
- Send Invoice
- Send Documents and Contracts

**Ads, affiliates, courses, communities and phone menus**
- Add to Google Analytics, Add to Google AdWords, Facebook Conversion API
- Add to Custom Audience (Facebook), Remove from Custom Audience (Facebook)
- Add to Affiliate Manager, Update Affiliate, Add/Remove from Affiliate Campaign
- Course Grant Offer, Course Revoke Offer
- Grant Group Access, Revoke Group Access
- Gather Input on Call, Play Message, Connect to Call, End Call, Record Voicemail

---

## Before you recommend a step

**Some steps cost extra.** HighLevel's help pages describe Google Sheets, Slack, Custom Webhook, Custom Code and the Inbound Webhook trigger as premium. Tell the user to check the current price in their account.

**Some steps need something set up first.** WhatsApp, Slack, Google Sheets, Stripe and social messages all need a connected account.

**Waits count from the step before.** If something should happen 3 days and 5 days after entry, the second wait is 2 days.

**To stop everything when someone replies, turn on Stop on Response** in the workflow's settings. It covers every channel the workflow uses.

**To do something different when someone replies, use the Wait step.** Choose "The contact to reply", pick the channel, and turn Timeout on with the longest you want to wait. There has to be a Send Email or Send SMS step before it. If they reply, the contact moves on straight away. If not, they move on when the time runs out. Put the follow-up on the timeout branch.

**Opportunity conditions need an opportunity trigger.** If/Else can use any opportunity field, including stage and status, but only when the workflow starts from an opportunity trigger such as Pipeline Stage Changed.

**Use filters.** Form Submitted can be limited to one form, and Pipeline Stage Changed to one pipeline and stage. A trigger with no filter fires for everything.

---

## Sources

- [HighLevel's list of workflow actions](https://help.gohighlevel.com/support/solutions/articles/155000002294)
- [Wait action](https://help.gohighlevel.com/support/solutions/articles/155000002470)
- [Go To action](https://help.gohighlevel.com/support/solutions/articles/155000003377)
- [Add to Workflow action](https://help.gohighlevel.com/support/solutions/articles/155000002554)
- [Contact triggers](https://help.gohighlevel.com/support/solutions/folders/155000001337)
- [HighLevel's workflow trigger folder](https://help.gohighlevel.com/support/solutions/folders/48000666397)
