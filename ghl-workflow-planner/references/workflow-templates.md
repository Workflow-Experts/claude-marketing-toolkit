# Common Workflow Templates

These are patterns for the most common GHL workflows. Use them as starting points and adapt to the user's specific needs. Trigger and action names match `triggers-and-actions.md`, checked on 23 December 2026. Don't copy them blindly. Ask the user about their specific timing, messaging, and conditions before finalising.

---

## New Lead Follow-Up

**Purpose:** Respond to a new lead quickly, then follow up until they reply or book.

**Typical trigger:** Form Submitted or Contact Created. Pick one, so a form lead doesn't trigger both.

**Settings:** Turn on Stop on Response. The workflow then ends for anyone who replies to one of its messages, on any channel it uses.

```
Step 1: Send Email (immediate)
  Config: Welcome/confirmation email. Acknowledge what they signed up for.

Step 2: Wait 5 minutes

Step 3: Send SMS
  Config: Short personal message. "Hi [first name], just saw your enquiry about [topic]. Any questions I can help with?"

Step 4: Wait 1 day (from Step 3, not from entry)

Step 5: Send Email
  Config: Useful information related to their enquiry, not a hard sell.

Step 6: Wait 2 days (from Step 5)

Step 7: Send SMS
  Config: Gentle follow-up. "Hi [first name], just checking in. Still interested in [topic]?"

Step 8: Wait 3 days (from Step 7)

Step 9: Send Email
  Config: Final follow-up with a clear next step.
```

**Notes:**
- To stop when someone books, have the booking workflow remove them from this one. See Step 1 of the Appointment Reminder Sequence.
- Don't use a permanent "appointment-booked" tag as the stop check. It stays on after a no-show or an old appointment, so returning leads would get no follow-up.
- Use shorter gaps for urgent services (plumbing, emergency) and longer ones for considered purchases (coaching, consulting)
- If contacts can convert another way, that workflow needs a Remove from Workflow step too

---

## Appointment Reminder Sequence

**Purpose:** Reduce no-shows by reminding contacts about upcoming appointments.

**Typical trigger:** Appointment Status, filtered to the status new bookings get on that calendar: New or Confirmed. Choose one. If a booking moves from New to Confirmed, using both could start the workflow twice. Check that online bookings and bookings made by the team get the same status. If they don't, change that first, or some people will get no reminders.

**For rescheduled appointments:** Test this before going live. One HighLevel page says a rescheduled appointment counts as new and starts the workflow again. Another says it needs its own Appointment Status trigger filtered to Rescheduled, with Allow Re-entry on. Move a test appointment and see whether the reminders restart once, twice or not at all. Add the second trigger only if they don't restart.

```
Step 1: Remove from Workflow ("Another Workflow": New Lead Follow-Up)
  Reason: They've booked, so the follow-up should stop.

Step 2: Send Email (immediate)
  Config: Appointment confirmation with date, time, location/link, and any preparation instructions.

Step 3: Wait until 24 hours before the appointment
  Config: Wait type "An upcoming appointment or booking", set to 24 hours Before.
  If this date has already passed: "Skip all outbound communication actions till next wait or event start date action".

Step 4: Send SMS
  Config: "Hi [first name], just a reminder about your appointment tomorrow at [time]. See you then!"

Step 5: Wait until 1 hour before the appointment
  Config: Same wait type and the same "already passed" choice.

Step 6: Send SMS
  Config: "Hi [first name], your appointment is in 1 hour. [Location/link details]"
```

**Notes:**
- The "already passed" choice matters. With "Continue to next action", someone who books for today gets the "tomorrow" text straight away.
- HighLevel's help page says a contact is pulled out when the appointment is cancelled, marked invalid or no-show, or rescheduled. Test a cancellation and a reschedule before relying on it.
- Some users prefer email for the 24-hour reminder and SMS for the 1-hour one
- For virtual appointments, include the meeting link in every reminder

---

## No-Show Follow-Up

**Purpose:** Get people who missed an appointment to rebook, and stop when they do.

**Typical trigger:** Appointment Status (filtered to No-show)

**Settings:** Turn on Stop on Response.

```
Step 1: Wait 30 minutes
  Reason: Gives the team time to correct a status set by mistake.

Step 2: Send SMS
  Config: "Hi [first name], sorry we missed you today. You can pick a new time here: [calendar link]"

Step 3: Wait 1 day (from Step 2)

Step 4: Send Email
  Config: Short and friendly, with the booking link again.

Step 5: Wait 3 days (from Step 4)

Step 6: Send SMS
  Config: Last message. "Hi [first name], shall we find another time, or leave it for now?"
```

**Stopping when they rebook:** This needs a separate small workflow.
- Trigger: Appointment Status (filtered to New, Confirmed or Showed). Showed covers a no-show that was marked by mistake and then corrected.
- Action: Remove from Workflow, "Another Workflow", No-Show Follow-Up

**Notes:**
- The status has to be set to No-show for this to start. Ask who does that and when.
- Test it by marking a test appointment as a no-show, then rebooking the same contact

---

## Post-Service Review Request

**Purpose:** Ask for a Google review after a service is completed.

**Typical trigger:** Pipeline Stage Changed (filtered to "completed" or "service delivered") or Appointment Status (filtered to "showed")

```
Step 1: If/Else - has tag "review-requested"?
  YES: End workflow (they've already been asked)
  NO: Add Contact Tag ("review-requested"), then continue

Step 2: Wait 2 hours
  Reason: Give the contact time after the service. Don't ask for a review immediately.

Step 3: Send SMS
  Config: "Hi [first name], thanks for choosing [business name]. If you had a good experience, we'd really appreciate a quick Google review: [review link]"

Step 4: Wait 3 days (from Step 3)

Step 5: If/Else - has tag "review-left"?
  YES: Send Email (thank you message), end workflow
  NO: Continue

Step 6: Send Email
  Config: Friendly follow-up asking for the review. Include the direct review link. Keep it short.
```

**Notes:**
- The "review-left" tag check at Step 5 only works if someone adds that tag by hand when a review comes in. HighLevel's New Review Received trigger isn't linked to a contact, so it can't tag the reviewer.
- GHL also has a Send Review Request action. It can replace the SMS or email steps.
- Include the direct Google review link, not a link to the Google Business Profile page
- Each contact goes through this once and gets one request and one reminder. If the user wants to ask only once, delete Steps 4 to 6.
- To ask repeat customers again, remove both the "review-requested" and "review-left" tags after a few months. With a pipeline trigger, turn on Allow Re-entry too.

---

## Pipeline Stage Automation

**Purpose:** Automate internal actions when an opportunity moves through pipeline stages.

**Typical trigger:** Pipeline Stage Changed

```
Step 1: If/Else - which stage?

  Stage = "New Lead":
    Step 1a: Assign to User (round-robin or specific)
    Step 1b: Add Task ("Follow up with new lead within 24 hours")
    Step 1c: Send Internal Notification

  Stage = "Proposal Sent":
    Step 1d: Wait 3 days
    Step 1e: If/Else - still in "Proposal Sent"?
      YES: Add Task ("Follow up on proposal")
      NO: End (they've moved to another stage)

  Stage = "Won":
    Step 1f: Add Contact Tag ("client-active")
      Note: This tag starts the Client Onboarding Sequence. Don't use Add to Workflow as well.
    Step 1g: Send Internal Notification ("Deal won!")

  Stage = "Lost":
    Step 1h: Add Contact Tag ("deal-lost")
      Note: This tag starts the Re-engagement Sequence, which has its own 30-day wait. Don't add another wait here.
```

**Notes:**
- Build one workflow per stage where you can. In a combined one, a deal that moves during the 3-day wait can miss its next branch, so a won deal might never start onboarding.
- The "still in Proposal Sent?" check prevents follow-up tasks being created for deals that have already moved
- Won and Lost actions are where the user's other workflows get triggered, so tag naming matters here

---

## Client Onboarding Sequence

**Purpose:** Guide a new client through the onboarding process after they sign up or pay.

**Typical trigger:** Contact Tag (filtered to "client-active" added) or Invoice (filtered to "paid") or Opportunity Status Changed (filtered to "won"). Pick the one that fits.

```
Step 1: If/Else - has tag "onboarding-started"?
  YES: End workflow (they're already being onboarded)
  NO: Add Contact Tag ("onboarding-started"), then continue

Step 2: Send Email (immediate)
  Config: Welcome email with what to expect, next steps, and any forms they need to fill in.

Step 3: Add Task ("Set up client account")
  Config: Assign to the relevant team member.

Step 4: Send Internal Notification
  Config: Notify the team about the new client.

Step 5: Wait 1 day

Step 6: Send Email
  Config: Check-in email. "Have you had a chance to [complete the form / review the welcome pack]?"

Step 7: Wait 3 days (from Step 6)

Step 8: If/Else - has tag "onboarding-complete"?
  YES: Send Email (welcome to the team, here are your resources), end workflow
  NO: Continue

Step 9: Send SMS
  Config: "Hi [first name], just checking in on your onboarding. Need any help getting started?"

Step 10: Wait 4 days (from Step 9)

Step 11: If/Else - has tag "onboarding-complete"?
  YES: Send Email (welcome message), end workflow
  NO: Add Task ("Follow up with client - onboarding stalled"), Send Internal Notification
```

**Notes:**
- Keep Step 1, especially with an invoice trigger. HighLevel lets a contact in again for every invoice, whatever the re-entry setting says, so a second paid invoice would restart onboarding.
- The "onboarding-complete" tag needs to be added manually or by another workflow when the client finishes the required steps
- Adjust the number of follow-ups based on how involved the onboarding process is
- For high-value clients, the SMS and email follow-ups might be replaced with tasks for personal phone calls

---

## Re-engagement / Win-Back Sequence

**Purpose:** Re-engage contacts who went cold or deals that were lost.

**Typical trigger:** Contact Tag (filtered to "deal-lost" or "gone-cold" added), or Opportunity Status Changed (filtered to lost). Use one or the other for lost deals, so nobody enters twice.

```
Step 1: If/Else - has tag "re-engagement-complete"?
  YES: End workflow (they've already been through this)
  NO: Continue

Step 2: Wait 30 days
  Reason: Give it enough time that the contact doesn't feel pestered.

Step 3: Send Email
  Config: Low-pressure check-in. Not a sales email. "Hi [first name], just wanted to see how things are going with [their original need]."

Step 4: Wait for the contact to reply, with a 7-day timeout (from Step 3)
  REPLIED: Add Task ("Respond to re-engaged lead"), end workflow
  TIMED OUT: Continue

Step 5: Send Email
  Config: Value-add content. A useful resource, blog post, or tip related to their original interest.

Step 6: Wait for the contact to reply, with a 14-day timeout (from Step 5)
  REPLIED: Add Task ("Respond to re-engaged lead"), end workflow
  TIMED OUT: Continue

Step 7: Send Email
  Config: Soft offer. "If you're still looking for help with [topic], we'd love to chat. Here's a link to book a call: [calendar link]"

Step 8: Remove Contact Tag ("deal-lost" or "gone-cold")
Step 9: Add Contact Tag ("re-engagement-complete")
```

**Notes:**
- Stop it when someone books or buys. Add a Remove from Workflow step for this sequence to the booking and won-deal workflows.
- Keep the tone helpful, not desperate
- Three touchpoints over about 7-8 weeks is usually enough
- If they don't re-engage, don't keep emailing. The tag check in Step 1 stops anyone who has finished this sequence from getting it again
- Consider adding them to a long-term newsletter or monthly update list instead of another direct sequence
