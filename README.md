# ReintegrAIt

**An AI copilot for reentry case managers in Chicago.**
It turns a short voice memo into a case note, finds services near the client that are most likely to take them this week, and drafts the quarterly grant report. The case manager reviews and approves every step.

### ▶ [Try the live demo](https://bhav17.github.io/reintegrait/) · no sign-up, no API key · [Step-by-step tutorial](docs/TUTORIAL.md)

![ReintegrAIt landing page](docs/images/landing.png)

---

## Why it exists

When someone comes home from prison, a case manager has days to line up housing, ID, medication, a job and benefits. Much of that time goes to paperwork and to phone calls with providers that turn out to be full or not a fit. ReintegrAIt is built to give that time back:

| The problem | What ReintegrAIt does |
|---|---|
| Notes take as long as the meeting | Record the conversation, and the AI drafts a standard intake note. Every line links to the moment in the recording it came from. |
| Directories list services, not openings | Ranks services by availability, track record and distance, and says how confident it is. |
| Old or thin data sends people to closed doors | Low-confidence listings ask the case manager to **call first** before a referral can be sent. |
| Funder reports are hand-counted | Counts come straight from the case files. The AI only writes the wording, and the case manager approves it. |

**Ground rules built into the design:** the AI drafts, the human decides. ReintegrAIt never scores a client's risk, never contacts a parole officer, and never shares anything without the client's consent.

## What you can do in the demo

| Screen | What it shows |
|---|---|
| ![Home](docs/images/home.png) | **Home.** Reminders due this week, "Did they show up?" check-ins, and buttons for a new or existing client. |
| ![Client note](docs/images/client-note.png) | **AI client note.** Transcript on the left, drafted note in the middle, review check on the right. Missing or half-heard facts are flagged and must be resolved before saving. |
| ![Matched services](docs/images/matched-services.png) | **Matched services.** Each need gets ranked services with an eligibility check, availability and a confidence line. |
| ![Service map](docs/images/service-map.png) | **Chicago service map.** 900+ services across the city's 77 community areas, built from City of Chicago open data, plus a referral pipeline. |
| ![Grant report](docs/images/grant-report.png) | **Grant report.** Quarterly numbers for an Illinois funder layout, counted from the case files. |

New here? The **[tutorial](docs/TUTORIAL.md)** walks through the whole demo in about 10 minutes.

## Run it on your own computer

You need Python 3.9 or newer. Nothing else is required for the demo.

```bash
git clone https://github.com/bhav17/reintegrait.git
cd reintegrait/app/step1-client-note
python3 -m http.server 8000
```

Open http://localhost:8000. This is the same simulated mode as the live demo.

### Optional: turn on the real AI

With your own API keys, uploaded recordings go to a real speech-to-text model (Whisper on Hugging Face), and Claude (Anthropic) drafts the note, reads ID documents and writes the grant report wording.

```bash
cd app/step1-client-note
cp backend/.env.example backend/.env     # then paste your HF_TOKEN and ANTHROPIC_API_KEY into it
python3 -m pip install anthropic         # on Windows or Linux, also install ffmpeg
python3 backend/server.py
```

Open http://localhost:8000 and use the **AI: Simulated · switch** button in the grey bar to switch to Real. The full guide, including how to get keys, is in [backend/README.md](app/step1-client-note/backend/README.md). To host it online with a passcode and a daily limit, see [deploy/README.md](deploy/README.md).

## How it works

```
Voice memo ─► Speech to text (Whisper) ─► Draft note (Claude) ─► Case manager reviews and approves
                                                                          │
              Chicago open data + partner list ─► Ranked services ◄───────┘
                                                        │
                       Referral outcomes (accepted, showed up) ─► better ranking next time
                                                        │
                                   Case files ─► Grant report (counted in code, worded by Claude)
```

- **Front end:** plain HTML, CSS and JavaScript, no build step. Records are kept in the browser (`localStorage`), using names that map to Salesforce Nonprofit Cloud.
- **Back end (optional):** a small Python server (`backend/server.py`) that calls the AI models and keeps keys off the browser. Prompts are plain-English files in `backend/prompts/`.
- **Safety nets:** every AI call has a time limit and falls back to the saved sample; a self-test checks each model on start-up.

## What is real and what is simulated

This is a class prototype. **No real client data is used anywhere.**

| Real | Simulated |
|---|---|
| Neighborhood data and service locations from the [City of Chicago Data Portal](https://data.cityofchicago.org/) | All clients, recordings, documents and phone numbers (made up) |
| A few hand-checked reentry listings from the city's reentry guide | The partner list, openings and the 900-referral acceptance history |
| AI output when you run the back end with your own keys | AI output in the live demo (saved responses, plus two saved real-AI runs) |

## Repository layout

```
reintegrait/
├── index.html                 Landing page (the live demo's front door)
├── app/step1-client-note/     The demo app
│   ├── index.html             Screens and logic
│   ├── *.js, *.css            Matched services, map, grant report, safeguards
│   ├── simulated_responses.json  Saved AI output used in simulated mode
│   ├── data/                  Chicago service data
│   ├── backend/               Optional Python server for real AI
│   └── acceptance-test*.js    Automated browser tests (Playwright)
├── deploy/                    Dockerfile and guide for hosting with real AI
├── docs/                      Tutorial, project plan, specs, screenshots
├── test-recordings/           Synthetic test conversations (audio + scripts) used to find AI failures
└── tools/network-data/        Script that builds the Chicago service data
```

## Tests

```bash
cd app/step1-client-note
python3 -m http.server 8000 &          # serve the app
npm i -D playwright && npx playwright install chromium
node acceptance-test.js                # one of several acceptance-test*.js suites
python3 -m unittest discover -s backend/tests   # grant report checks, no installs needed
```

## About

Built for **Building an AI Company** at the University of Chicago Booth School of Business, 2026. Ideas and feedback are welcome: open an issue, or see [CONTRIBUTING.md](CONTRIBUTING.md). The project goals and MVP plan are in [docs/PROJECT_PLAN.md](docs/PROJECT_PLAN.md).
