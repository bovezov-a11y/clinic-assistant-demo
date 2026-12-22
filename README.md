# Assistant demos for small businesses

Three small browser demos showing how an assistant can handle messages and calls that a small
business would otherwise miss. All businesses in them are fictional.

| Demo | Live | What is real and what is simulated |
|---|---|---|
| Clinic chat assistant (PL/EN) | [open](https://bovezov-a11y.github.io/clinic-assistant-demo/) | Scripted: the replies are prepared for the demo, no AI model is called. |
| Missed-call text-back | [open](https://bovezov-a11y.github.io/clinic-assistant-demo/missed-call/) | A step-by-step simulation. No calls or texts are sent. |
| AI voice receptionist | [open](https://bovezov-a11y.github.io/clinic-assistant-demo/voice/) | A live voice call through Vapi with a sample plumbing business. Bookings are not real. |

![Missed-call text-back demo](missed-call/preview.png)

## Tools

- HTML, CSS and vanilla JavaScript, hosted on GitHub Pages
- [Vapi](https://vapi.ai) web SDK for the voice call
- An [n8n workflow template](missed-call/n8n/) for the missed-call flow (Twilio, Google Sheets,
  Google Calendar, OpenAI). It has not yet been run against a live Twilio account.

## Run locally

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>. The voice demo uses a public client key restricted to the
published site, so the call may not start from a local copy.
