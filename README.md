# 🧓 New Words for Old People 🧒

A party word-game where the **kids are the teachers**. The young players feed modern slang to the "old" players, who have to guess what it means. Built for a family game night (Ebrahim, Joooooon, Qus-Qus, and Fauji) and made to share.

**▶ Play it live:** https://new-words-for-old-people.shahzad-abbas.workers.dev/

No install. Open the link on any phone or laptop and play. Pass the device around the table.

## How to play

1. **Add 2–10 players.** Tag each as 🧒 **New Person** (young) or 🧓 **Old Person**.
2. **Oldie Verification.** Every 🧓 must pass the *Oldie Test* — a multiple-choice question only an old person would know (dial-up sounds, VHS, floppy disks…). Wrong answer = **DENIED**; they retry with a new question until they prove they're old.
3. **Each round:**
   - The **giver** types a word + its real meaning (or draws from the **Rescue Deck**), then passes the device.
   - The **guesser** sees the word + a countdown timer and types what they think it means.
   - The real meaning is revealed and the group scores the guess.
4. **Scoring** (group decides):
   | Result | Points to guesser |
   |---|---|
   | ✅ Got it right | +3 |
   | 🤏 Close enough | +2 |
   | 😂 Hilariously wrong | +1 |
   | ❌ Total miss | 0 |
   | ⭐ Great teaching | +2 to the **giver** |
5. **🔁 Bonus Reverse Round** (final round): the old people give words to the young.
6. **🚫 No repeats** — no word is ever used twice, including Rescue Deck draws.

Highest score wins. 🏆

## Tech

- A single self-contained `index.html` — HTML, CSS, and vanilla JavaScript. No build step, no dependencies, no backend.
- Mobile-first (fluid layout, large touch targets, 16px+ inputs to avoid iOS zoom).

## Deploying / editing

Hosted on **Cloudflare Pages**, connected to this GitHub repo. The deploy flow is automatic:

```
edit index.html  →  git commit  →  git push  →  live in ~30s
```

No build command; build output directory is the repo root (`/`).

To run locally, just open `index.html` in a browser — that's the whole app.
