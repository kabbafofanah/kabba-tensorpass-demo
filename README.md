# Kabba × TensorPass AI Connect — Creator Demo

Built by **Kabba Fofanah** (Abu Dhabi) for the TensorPass **Social Media & Creator Manager** shortlist.
TensorPass asked shortlisted candidates to engage with the project: build with AI Connect, open an issue/PR, or star the repo, then reply with GitHub username + links.

## What this is
A demo shop ("Sleep Store") showing the AI Connect value in one screen:
visitor connects their own ChatGPT / Claude / Gemini in AI Wallet → asks the shop → answer uses the shop catalogue → shop pays nothing per answer, holds no provider key.

- `index.html` — demo shop + working catalogue chat + **live-ready AI Connect integration**
- `content-plan-7-days.md` — 7-day creator content plan for the role
- `video-script-30s.md` — 30-second launch video script
- `.env.example`, `.well-known/tensorpass-site.txt` — site-key placeholders

## Go live (2 minutes, free)
1. Create a public site key: `npx @tensorpass/aiconnect site-key YOUR-DOMAIN`
   (or signed in at https://plan.tensorpass.app/sites)
2. In `index.html`, replace `tpk_REPLACE_ME` in CONFIG with the real `tpk_...` key.
   The page then auto-loads the official `@tensorpass/aiconnect-elements` script and `<aiconnect-chat variant="popup">`.
3. Put the same key in `.well-known/tensorpass-site.txt` (`tensorpass-key=tpk_...`) so Explore can list the site.
4. Publish (GitHub Pages / Vercel), test with AI Wallet, then reply to TensorPass with GitHub username + live link.

Site keys are public by design and grant no access by themselves (TensorPass docs).

## Honest status
Local/demo mode until Kabba's site key is added — demo answers come from the built-in catalogue, clearly labelled on the page.
Not published, not emailed, repo not starred — awaiting Kabba's approval.

## Why Kabba
Manages 14 pages on AI autopilot (research → content → schedule → engage → measure), builds AI agents (Tijara, Zill), founder of BuiltForYou.
Portfolio: https://kabba-fofanah-portfolio.vercel.app
