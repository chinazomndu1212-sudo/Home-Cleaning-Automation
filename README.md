# Home Cleaning Booking Automation (n8n + Gemini)

Takes a cleaning request from form submission to a confirmed or reschedule reply, blocks double bookings, then sends reminders and feedback requests and alerts me when a run fails.

![Workflow screenshot](workflow-screenshot.png)

## The problem
- Requests are checked and answered by hand, so replies are slow.
- Two customers can be booked into the same slot.
- Urgent requests are easy to miss.
- Reminders and feedback follow-ups get forgotten.

## What is automated
Request acknowledgement, company alert, urgency scoring, status tracking, calendar check, event creation, confirmation or reschedule emails, appointment reminders, feedback requests, and failure alerts.

## Workflows included
| File | What it does |
|---|---|
| `home-cleaning-booking-workflow.json` | Main booking flow: scores urgency, checks the calendar, then confirms or asks to reschedule. Blocks double bookings. |
| `cleaning-appointment-reminder.json` | Runs daily at 9 AM. Emails customers with a Confirmed booking the day before, then marks `Reminder Sent` so no one gets two. |
| `feedback-follow-up.json` | Runs daily at 9 AM. Emails customers with a Completed job a feedback form link, then marks `Feedback Sent` so no one gets two. |
| `cleaning-error-workflow-alert.json` | Error workflow. Emails me the workflow name, failed node, error message and execution link when any of the other three fails. |

## Workflow and data flow
```mermaid
flowchart TD
  A[Google Form] --> B[Google Sheet] --> C[Trigger] --> D[Filter: blank Status]
  D --> E[Edit Fields] --> F[Gemini urgency score] --> G[Request Received email]
  G --> H[Company alert] --> I[Sheet: Pending] --> J[Loop: one booking at a time]
  J --> K[Check calendar: 3-hour slot] --> L{Free?}
  L -- Yes --> M[Create event] --> N[Sheet: Confirmed] --> O[Wait 5 min] --> P[Confirmation email] --> J
  L -- No --> Q[Sheet: Reschedule] --> R[Wait 5 min] --> S[Reschedule email] --> J
```

**Reminder:** Schedule (9 AM) → Confirmed rows → If date is tomorrow and `Reminder Sent` is not Yes → Reminder email → Sheet: `Reminder Sent` = Yes.

**Feedback:** Schedule (9 AM) → Completed rows → If `Feedback Sent` is not Yes → Feedback email → Sheet: `Feedback Sent` = Yes.

**Error alert:** Error Trigger → Gmail alert to me.

## Tools
| Tool | Role |
|---|---|
| n8n (self-hosted) | Runs the workflows |
| Google Forms and Sheets | Intake and status tracking |
| Gemini (free tier) | Urgency score and reason |
| Google Calendar | Availability and events |
| Gmail | Customer emails and failure alerts |

## AI vs rule-based steps
| AI | Rule-based |
|---|---|
| Reads the date and extra details, then returns urgency, score and a short reason | Filtering, calendar check, If branches, status updates, waits, reminders, feedback emails, error alerts |

AI advises on priority. It does **not** decide whether a booking is confirmed; the calendar check does.

## Expected benefits
Faster replies, fewer double bookings, clear booking status, fewer no-shows, more customer feedback, less admin work, and failures that do not go unnoticed.

## Testing
- Same slot, one booking at a time: first confirmed, second sent to reschedule.
- Two bookings submitted back to back on the published workflow: one confirmed, one reschedule.
- Single confirmed booking with the confirmation wait: succeeded in about 5 minutes.
- Reminder and feedback: a second run sends nothing, because the `Reminder Sent` and `Feedback Sent` flags block repeats.

## Setup
1. Import all four JSON files into n8n. Import `cleaning-error-workflow-alert.json` first.
2. Connect your Google Sheets, Gmail, Calendar and Gemini credentials.
3. Replace every `YOUR_...` placeholder: the sheet ID, the alert email address, the form links and any example email addresses.
4. Use a sheet tab named `Form Responses 1` with these columns: Timestamp, Name, Phone Number, Email, Service Adress, Service Requested, Home size, Preferred Date, Preferred Time, Extra Details, Urgency, Score, Reason, Status, Reminder Sent, Feedback Sent.
5. In each of the other three workflows, open Settings and set **Error workflow** to the alert workflow.
6. Set the timezone (built for Africa/Lagos), test, then publish each workflow.

## Limitations and next steps
- The 5-minute waits sit inside the loop, so three bookings in one batch take about 15 minutes.
- Self-hosted on a laptop: it must stay on, online and running n8n.
- Cancelled bookings need the calendar event removed manually.
- Status is changed to Completed by hand after a job, which is what triggers the feedback email.
- The reminder matches `Preferred Date` in `M/d/yyyy` format, so the sheet's locale must match.
- Home size is collected but not yet used.
- Next: dropdowns and email validation on the form, and cloud hosting.
