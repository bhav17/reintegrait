# Hosting ReintegrAIt with real AI (Render)

GitHub Pages can only show the simulated mode, because it cannot run `backend/server.py`. This puts the whole prototype, including the AI helper, at a cloud URL such as `https://reintegrait.onrender.com`.

## How it behaves

- **Anyone with the link** gets the full demo with saved AI output, the same as GitHub Pages.
- **Whoever enters the class passcode** at `/unlock` gets real speech-to-text, note drafting, document reading and report wording in that browser for 7 days.
- **Daily limit:** after `DAILY_AI_LIMIT` (default 60) real AI calls in a day (UTC), everyone falls back to saved output until midnight UTC. One recording uses about 2 calls.
- **Shared case file:** off on a hosted server, so no client records are stored there. The Grant report uses the browser's own data.
- Keys live only in Render's environment settings. They are never in GitHub and never sent to the browser.

## Set it up (about 10 minutes, once)

1. Go to https://render.com, click **Get Started** and sign up with GitHub.
2. Click **+ New → Web Service → Public Git Repository**, paste `https://github.com/bhav17/reintegrait` and click **Connect**.
3. Fill in:
   - Name: `reintegrait`
   - Language: **Docker**
   - Branch: `main`
   - Root Directory: leave blank
   - Dockerfile Path: `./deploy/Dockerfile`
   - Instance type: **Free**
4. Under **Environment Variables**, add:
   - `HF_TOKEN`: your Hugging Face token (the same as in `backend/.env`)
   - `ANTHROPIC_API_KEY`: your Anthropic key
   - `DEMO_PASSCODE`: a passcode you choose. Share it only with your team.
5. Click **Deploy Web Service**. The first build takes about 5 minutes. Your URL appears at the top of the page.
6. Open `<your URL>/unlock`, enter the passcode, and the AI switch in the top bar can turn on Real.

## Updating

Render redeploys automatically when `main` changes. To redeploy by hand: **Manual Deploy → Deploy latest commit**.

## Notes

- A free Render service sleeps after 15 minutes with no visitors and takes about a minute to wake. Open it a few minutes before presenting.
- Use made-up recordings only. Nothing real about a client should go into the hosted demo.
- To change the limit, add `DAILY_AI_LIMIT` under **Environment**.
