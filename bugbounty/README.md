# Bug Bounty Workspace — mojasart

Private working space for authorized bug bounty / vulnerability-disclosure work.

## The one rule that makes this legal

Everything here only applies to targets where testing is **explicitly authorized** —
i.e. a public or invited program whose policy lists the asset as *in scope*.

Before touching any target:

1. Read the program's policy end to end.
2. Copy its **in-scope** and **out-of-scope** assets into `programs/<handle>/scope.md`.
3. Respect every rule: no DoS/load testing, no social engineering, no touching
   other users' data, honor rate limits, use their test accounts if required.
4. If an asset isn't clearly in scope, treat it as **out of scope**.

Out-of-scope or unauthorized testing isn't bug bounty — it's an intrusion, and it
burns your HackerOne reputation (and worse). Staying in scope is the whole game.

## What "not so hardened" should mean here

Picking targets that are *more likely to have findable bugs* is a normal, smart
strategy — but the legitimate version of it is:

- **Newer / recently launched** programs (less picked-over).
- **Wide scope** (wildcards like `*.example.com`, many assets) = more surface.
- **Responsive teams** with reasonable resolution times.
- Programs that match bug classes you're good at.

It does **not** mean attacking whatever looks weak regardless of authorization.
Same techniques, but only where you're invited.

## Layout

- `methodology.md` — recon → test checklist by bug class.
- `programs/<handle>/scope.md` — one folder per program you're working.
- `templates/report.md` — report skeleton to paste into HackerOne.
- `recon/` — scratch notes, asset lists (gitignored dumps stay local).

## Never commit

Secrets, session cookies/tokens, raw scanner output, or any data pulled from a
target. See `.gitignore`.
