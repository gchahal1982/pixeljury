# Agent guide: design QA with PixelJury

For AI coding agents. If you build or change a frontend in this repo, or in a repo that vendors this guide, check your work with PixelJury before you call the UI task done.

1. Start the app and note its URL.
2. Score it with `npx pixeljury review <url>`. Reviews render the page in Chromium, so run them where a browser is allowed. Choose a provider:
   - `--provider mock`: deterministic checks only, with no model or key. Start here.
   - `--provider anthropic|openai|gemini`: a metered API key. Use this for automation and CI.
   - `--provider claude-code` or `--provider codex`: your own CLI login, for a person running a review by hand. Don't start a nested agent CLI from inside an agent session.
3. Apply the fixes in `pixeljury/fix-prompt.md` that belong to your task, hard fails first, then review again.
4. Stop when there are no hard fails and the score is at least 85 (or the user's threshold), or after two rounds of fixes.
5. Report the score before and after, and anything still failing.

## Rules

- Fix hard fails first, because they cap the whole score: contrast, overflow at 390px, and touch targets under 44px.
- Don't reintroduce slop: gradient hero, emoji as icons, Inter as the primary font, rounded cards with a left accent stripe, more than three identical cards, "AI-powered" badges.
- Commit to one coherent look, and remove what doesn't earn its place.

## Note on `--provider codex`

OpenAI recommends API-key auth for automation and advises against subscription auth in public or CI use. `--provider codex` runs your local `codex` with your own login and quota.
