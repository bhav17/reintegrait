# Tutorial: try ReintegrAIt in 10 minutes

This walks you through the demo as **Denise**, a case manager at a Chicago reentry organization. You will take a new client from a recorded intake meeting to a referral, check on an existing client, and produce a grant report.

Everything runs in your browser with made-up clients. You don't need an account or an API key, and nothing you type leaves your computer.

**Open the demo:** https://bhav17.github.io/reintegrait/ and click **Try the demo**.
(Or run it locally: `python3 -m http.server 8000` inside `app/step1-client-note`, then open http://localhost:8000.)

> **Tip:** Click **Reset sample data** in the grey bar at any time to start over with the five sample clients.

---

## 1. Look around the home screen (30 seconds)

![Home screen](images/home.png)

- **New client**, **Existing client** and **Matched services** are the three main jobs.
- **Did they show up?** lists appointments that have passed, so you can record whether the client went.
- **Reminders due today and this week** lists follow-ups, each with a **Log response** button.

The grey bar at the top says the demo is a prototype and that AI output comes from saved responses.

## 2. Turn a recorded meeting into a client note (3 minutes)

1. Click **New client**. A pop-up asks for the voice note from your first meeting.
2. Click **Use the sample recording**. (You can also choose your own audio file, or **type notes instead**. In the online demo, the AI output is always the sample for Andre.)
3. Click **Process with AI**. Four checks run: recording quality, voice to text, errors and missing information, and template match. Then click **Review the note**.

![Client note](images/client-note.png)

You now see three columns:

- **Transcript** (left). Click any time stamp in the note to jump to the line it came from. The "consent" tags show where Andre agreed to be recorded.
- **Key information, needs and next steps** (middle). This is the AI's draft. Click **Edit note** to change anything.
- **Review check** (right). It lists what still has to be done before you can save.

Now finish the review:

4. **Resolve the two flags at the top.** The AI flags what it could not hear clearly rather than guessing.
   - *Missing: Gender.* Choose **Male**, and for "Where did this come from?" choose **Asked client**. Click **Save**.
   - *Unclear: Contact phone.* The last two digits were cut off. Type `773-555-0186` and click **Save**.
5. **Give a reason for any declined suggestion.** If the review check says an urgent suggestion was declined without a reason, pick one from the drop-down next to it.
6. **Confirm the key facts with Andre.** Tick his name, release date and top need.
7. Tick **I checked this note against the recording myself**.
8. Click **Approve and save to case file**. If you approve very quickly without opening any time stamps, ReintegrAIt asks "Approve without listening?" Click **Approve anyway** for the demo.

Andre is now one of your clients, with his note in the case file and a reminder for Friday.

## 3. Find services that will take Andre (2 minutes)

After saving, ReintegrAIt opens Andre's **Matched services**. On the left are his needs in priority order. Click **Housing**.

![Matched services](images/matched-services.png)

Each service card shows:

- **Rank and source.** "Real listing" means it comes from the city's public reentry guide. "Simulated listing" is a made-up partner for the demo.
- **Confidence.** How fresh the openings data is and how many past referrals it is based on.
- **Availability, eligibility check and track record.** Each eligibility rule shows where it came from and which part of Andre's file it matched.

To send a referral:

1. Click **Refer** on the top card.
2. Tick the box confirming Andre gave consent. Without it, nothing can be sent.
3. Click **Send message**.

Further down is a **New to you** card: a nearby service from the city directory that is not a partner yet. Because ReintegrAIt knows little about it, it asks you to **call first** before you can send.

## 4. Explore the Chicago service map (1 minute)

Click **Matched services** in the top menu.

![Service map](images/service-map.png)

- **Neighborhoods** shades Chicago's 77 community areas by hardship, arrests, income or unemployment, from City of Chicago open data. Pick an area to see likely needs and the services in and near it.
- **Directory** lists all 900+ services.
- **Referral pipeline** follows every referral from sent to accepted to showed up.

## 5. Update an existing client (1 minute)

1. Click **Home**, then **Existing client**, and select **Marcus Reed**.
2. Click **Upload new information**, pick an update type (for example *Referral check*), and use the sample.
3. Click **Process with AI**, then **Review the update**. Check the changes the AI suggests, tick the review box and click **Add to case file**.

His status, needs and next reminder update.

**Close the loop:** back on **Home**, under *Did they show up?*, click **Text Marcus to ask**. A simulated text asks "Reply 1 yes, 2 no". Click **2 (no)**. The no-show is recorded, a follow-up call is added, and the provider's show-up rate in the referral pipeline updates.

## 6. Draft a grant report (1 minute)

Click **Grant report**.

![Grant report](images/grant-report.png)

1. Choose a **Reporting period** and a **Funder layout** (for example ICJIA R3, the Illinois Restore, Reinvest, Renew program).
2. The numbers (clients served, contacts, referrals, accepted, showed up) are counted directly from the case files. Rows the case file doesn't track yet are marked **Not tracked**, so you know what to fill in by hand.
3. Read the wording, tick **I checked these numbers and this wording against the case files**, and click **Approve and save report**.

With the real AI turned on, a **Draft wording with AI** button appears. Claude writes the narrative, but the numbers always come from code, and the draft is checked so it can't change them.

## 7. See how it handles mistakes (optional, 3 minutes)

AI makes mistakes. The **Class demo…** menu in the grey bar shows how ReintegrAIt catches them. Two of these replay real AI runs that went wrong.

| Pick | What happens | What to do |
|---|---|---|
| **Misheard intake** | Rosa said "Tuesday, I think", but the AI saved a date as certain. It also used "La Villita", which isn't an official Chicago neighborhood. | Click **Not confirmed, leave blank** on the date and **Use Little Village (South Lawndale)** for the neighborhood. |
| **Shaky Urgent** | Medication is marked Urgent, but Darius has about ten days of pills left. | Choose **Keep Urgent** or **Change to Soon**. |
| **Stale match** | Approve Andre's note, then open Housing. The top service's openings data is 41 days old, so it drops in the ranking. | Click **Refer**. **Send** stays off until you confirm you called and they have an opening. |

Click **Activity log** in the top menu to see every edit, flag and decision recorded with a time stamp.

---

## Want the real AI?

The online demo uses saved AI responses. To send your own recordings to real models (Whisper for speech to text, Claude for the note, documents and report wording), run the small Python server with your own API keys. See [the backend guide](../app/step1-client-note/backend/README.md).
