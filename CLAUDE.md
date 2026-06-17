# CLAUDE.md — New Words for Old People

Guidance for future Claude Code sessions working on this project.

## What this is

A single-file browser party game. **The entire app is `index.html`** — HTML structure, a `<style>` block, and a `<script>` block of vanilla JavaScript. No build, no dependencies, no backend, no framework. Edit the one file; that's the whole codebase.

## Hard constraints (keep it this way)

- **Stay single-file.** Do not introduce npm packages, a bundler, external CSS/JS, or a build step. Portability ("open the file, it works") is the point.
- **Vanilla JS only.** No React/Vue/etc.
- **Mobile-first.** It's played by passing one phone around a table. Keep touch targets large, inputs ≥16px font (prevents iOS zoom-on-focus), and test narrow widths. There are `@media` queries near the end of the `<style>` block.

## Architecture

The UI is a set of `<section class="screen">` panels; exactly one has `.active` at a time. `go(id)` swaps the active screen.

**Screen flow:** `s-title → s-how / s-setup → s-verify → s-round → s-play → s-score → s-board → (loop) → s-end`

**State** lives in module-level `let` variables (top of the `<script>`): `players[]`, `secs`, `totalRounds`, `round`, `usedWords` (Set), `deckPool`/`usedDeck`, `giverIdx`/`guesserIdx`, `currentWord`/`currentDef`/`guessDef`, `isBonus`, timer/verification queues.

**Data tables** (also top of script):
- `RESCUE` — `[word, meaning]` pairs for the Rescue Deck.
- `OLDIE_Q` — `[question, [options], correctIndex]` for the Oldie Test.

**Key functions:**
- `addPlayer` / `renderPlayers` / `setAge` / `delPlayer` — setup screen.
- `beginVerify` → `nextVerify` → `askOldie` → `judgeOldie` — Oldie Test. Failing re-asks (must pass to proceed); passing shows a "Certified" stamp.
- `pickRoles` — assigns giver/guesser. Normal rounds: young→old. Bonus (final round): old→young.
- `nextRound` / `showRescue` / `onWordType` — the giving screen.
- `startTimer` / `stopTimer` — countdown + capturing the guess. Validates word + meaning present and word not already used.
- `award` / `showBoard` / `showFinal` / `confetti` — scoring and end.

## Invariants to preserve when editing

- **No repeated words.** `usedWords` (lowercased) is checked in `startTimer`; the Rescue Deck (`showRescue`) excludes both already-drawn (`usedDeck`) and already-played (`usedWords`) words.
- **A real meaning always exists at scoring.** The giver must enter a meaning (or draw a deck word that supplies one); `stopTimer` reveals it. Don't remove this without providing another definition source.
- **Oldie Test is a gate, not a label.** A wrong answer must block progress and offer a retry — players can't enter the game as an unverified "old" player.
- **Bonus round = the last round** (`isBonus = round === totalRounds`) and reverses giver/guesser roles.

## Deploy

Hosted on **Cloudflare Pages**, connected to the GitHub repo (`shahzadabbas-personal/new-words-for-old-people`). Pushing to `main` auto-deploys in ~30s. No build command; output directory is `/`. Live at https://new-words-for-old-people.shahzad-abbas.workers.dev/

## Verifying changes

There are no automated tests. To verify, open `index.html` in a browser and play a full round (including the Oldie Test retry path and the bonus round). When changing layout, check a narrow mobile viewport.
