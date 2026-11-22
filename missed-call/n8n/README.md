# Missed-call text-back: n8n template

Import `workflow.json` into n8n (Workflows → Import from file). It has two flows:

1. **Missed call → text back.** Twilio posts the call status to the `call-status` webhook. On `no-answer`, `busy` or `failed`, the caller gets a text with the booking link within seconds, and the lead is logged to a Google Sheet.
2. **Reply → AI → booking → follow-ups.** Replies come in on the `sms-in` webhook. The AI answers in two sentences, gives one safety step for active damage, and offers the next two slots. When the customer picks a slot, the job goes into Google Calendar and the owner gets a text. If nothing is booked, follow-ups go out on day 1, 3 and 7.

## Setup

- Twilio number: set the voice status callback to `https://<your-n8n>/webhook/call-status` and the messaging webhook to `https://<your-n8n>/webhook/sms-in`.
- Credentials in n8n: Twilio (HTTP Basic, account SID and auth token), Google Sheets, Google Calendar, OpenAI.
- Environment variables: `TWILIO_SID`, `BUSINESS_NUMBER`, `BUSINESS_NAME`, `TRADE`, `BOOKING_URL`, `OWNER_PHONE`, `CALENDAR_ID`, `LEADS_SHEET_ID`, `NEXT_SLOTS`.

## Before going live

This is a starting template, not yet run against a live Twilio account. For each client:

- Replace `NEXT_SLOTS` with a real availability lookup from their calendar.
- Make the follow-up branch stop when the lead replies or books (check the sheet status before each send).
- Check SMS consent rules for the client's country (US: A2P 10DLC registration; opt-out with STOP).
- Swap Sheets for their CRM (GoHighLevel, Jobber, HubSpot) if they have one.

Typical running cost: about $25–60 a month (Twilio number and SMS, n8n hosting, LLM).
