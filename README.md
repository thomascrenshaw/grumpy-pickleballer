# grumpypickleballer.com

The sincere site. One of three doors into the same guy:

| Site | Who's talking | Voice |
|---|---|---|
| **grumpypickleballer.com** | **Tom, for real** | **Sincere, a little cranky, all heart** |
| doyouevendinkbro.com | Tom, in costume | Supremely confident, always wrong |
| howcanyounothavefunplayingpickleball.com | Kristen, watching | Fond, wry, affectionate |

## Why this exists

A field guide for playing smart rec pickleball without wrecking your body. Warm up without hurting your knees, move so the court does the work, keep your head right, and actually get better. Written by a guy about a year into the game who won't stop playing.

The whole philosophy fits on a paddle: the score is information, not identity. Play the person, not your ego. Take another one. Tap the paddle, mean it.

## Voice

- People: only stated people get names or gendered pronouns (Tyson McGuffin, the scout, the Grumpy Pickleballer, Sonya, Kristen). Everyone else is "they" and "someone I play with," so the crew can't work out who it is.
- Rules of thumb, not laws. Say "generally" or "usually" and leave room for the exceptions a coach would raise.

- First person, conversational, a little cranky, never mean.
- Organize what Tom actually said. Don't invent opinions for him.
- Humble by disclaimer, not by title: "this is *my* routine, about a year in, yours might look nothing like it."
- The profanity on Why You Play is load-bearing. Leave it.
- **Cite facts.** Anything that's a fact rather than Tom's opinion (a rule, a measurement, a date) gets a numbered citation that jumps to a Sources list at the bottom of the page. Markup: `<sup class="cite"><a href="#src-1" id="cite-1">1</a></sup>` in the text, and `<section class="sources">` with an `<ol>` of `<li id="src-1">… <a class="back" href="#cite-1">↩</a></li>` just above the footer. The styles live in `nav.js`. Prefer the primary source (the rulebook itself) over a summary site.
- The mirror image of the bro site: every sincere tip here has a scout version there. If a line here starts sounding like the scout, it's on the wrong site.

## Design

- Palette: warm paper `#eceadf`, ink `#1c2321`, kitchen orange `#c9843f`, pickleball green `#9bc24a`.
- Mobile first. Static HTML/CSS/SVG. No build step, no GIFs.
- Mascot: **Mr. PBSF** (Pickle Ball Stick Figure). Green pickleball body with holes, tiny head, stick limbs.

### Mr. PBSF drawing rules

- **Side view:** one arm, one leg (the legs overlap). Exception: the walking lunge, where the stagger separates them.
- **Front view:** two arms, two legs.
- The hole pattern is defined once as `#pholes` in a hidden `<defs>` and reused on every body with `<use>`.

### Animation system (warmup.html)

- All timing comes from one `:root` block: `--swing-speed: 1.7s`, `--swing-range: 55deg`, `--circle-speed: 1.7s`.
- One technique per kind of motion: continuous rotate for swings and arm circles, `translateX` for shuffles, rotate for the torso, and a two-frame opacity toggle for calf raises, squats, and lunges.
- `prefers-reduced-motion` is respected.

## Pages

| File | What it is |
|---|---|
| `index.html` | Hub with a featured sayings card and quote-led tiles, grouped: Before you play, Positioning, Playing the game, The paddle, The head game, Getting better, Advanced |
| `warmup.html` | Animated 6–8 min dynamic warm-up with knee-friendly and full versions. `?solo=<move>[,<move>]` shows just those figures (that's what the Watch popups load) |
| `knee-foot-routine.html` | Bottom-to-top, slow-to-fast joint routine. Not medical advice. Warm-up rows have a Watch button that pops the matching animation up in a dialog |
| `positioning-basics.html` | Six diagrammed doubles fundamentals |
| `strategy-the-rope.html` | Move with your partner like you're tied together |
| `strategy-the-reset.html` | The attrition shot. Get it over once more, let them miss |
| `strategy-stacking.html` | Under Advanced. Stacking on the return and the serve at even and odd scores (R and L, no names), four diagrams, third-shot options |
| `sayings.html` | Things I Say on the Court: thirteen sayings (newest: "There is no sorry in pickleball"), each opening into origin, meaning, and the principle behind it. Featured at the top of the hub |
| `grips.html` | Continental to western, a tappable bevel diagram, and which grip Tom uses where |
| `nav.js` | The one list of sections and pages. Adds the section link to each page's top bar and the "You might also like" block, and holds the UPDATES list behind What's New. New page? Add it here, to the hub, and one line to UPDATES |
| `round-robin.html` | Tools: round robin generator (popcorn, rotating partners, fixed partners), fair sit-outs, tap-to-swap, copy for the group chat. **Mid-session:** Start on the round being played locks it and everything before; Out/Back on a player (late, leaving, sitting a stretch) and any other change rebuild only the rounds after it, sharing sit-outs by rounds actually present; adding a round never touches existing ones; Previous shuffle undoes the last reshuffle; Start over clears it all. Removing a player who has already played is blocked (use Out). **Partner requests** (popcorn and rotating): pick a pair, how many games together, spread out or at the end, and optional opponents; the pair partners only in those games and is tagged "Requested" instead of counted as a repeat. Saves the roster and schedule in the visitor's browser under `gp_roundrobin` (same `gp_` naming as `gp_lastVisit`). Saved data is per device: a roster set up at home won't be on your phone at the court. **Session links:** `round-robin#play=Tom,Lee,Diane%20C` sets who's playing and adds only new names to the roster (matches any capitalization; a bare first name matches one saved "First X"; two candidates = asks; a repeated name = flags it). Names sit after the `#`, so they never reach the server, and the `#` is cleared after loading. Claude builds these from any Pickleheads session Tom can see (organizer, co-host, or player): first name plus last initial ("Rob M"); two letters of the last name when two people in the session would otherwise match ("Diane Co" / "Diane Ca"). Never a full last name. A possible same person (Rob M vs. Robert M, Tom C vs. Thomas C, Rob M vs. Rob Mo, Tom vs. Tom C) is flagged with Same person / Different buttons; there's no nickname list, and nothing merges without a tap. Public since Oct 31 (survived its first real session): indexed, in `sitemap.xml`, with a how-to guide, FAQ, and WebApplication + FAQPage structured data aimed at "pickleball round robin generator" and "Pickleheads alternative" searches. **Games to (v1.17):** setup dropdown, `S.to`: Auto (7 when someone sits, else 11), 7, 9, 11, 15 or 21. Drives the "to N" on each court and the target saved with a night (GruPR uses it to weigh partial games). **Strong players (v1.15):** each earlier meeting between two Strong players adds +8 to a rematch (`skillCost` gets the opponent matrix), so the same two Strong players don't face each other every round. Found Dec 12: with 2 Strong, 4 Steady and 2 Getting there, "Strong + Steady vs Strong + Steady" (7 vs 7) looked perfectly even, so the two Strong players met in 4 of 5 games every time; now 1–2. Per group, a checkbox lets two Strong players partner against two Steady-or-stronger (`S.strongPair`, on for Fast, off for Crew); a Strong pair against anyone weaker still counts as a Tough draw. **Late arrivals (v1.14):** rounds missed while marked Out count as sit-outs in the fairness math (`genMix` adds `R.away` to the sit tally), so someone who arrives late doesn't sit again until everyone else has missed as many rounds as they did. Before v1.14 a late arrival who made the count odd often sat right away. Fixed partners already handled this (fewest games played goes first). **Scores (v1.13):** optional score boxes under each court (`R.score[court] = [left, right]`, either side can be blank). Partial scores are fine for timed days; nothing checks for 11. Each court shows "to 11", or "to 7" when anyone sits that round. A round with any score counts as played (`lockedFrom()` includes it), so no reshuffle, Out or Remove ever rebuilds it, and its Reshuffle button disappears. Stats table adds PF, PA and +/− for the session (games with both scores only), in roster order: no ranking, no awards. "Closest game" and "Longest round" notes above the table. Round length comes from Start taps (`R.t`, set on Start, cleared on undo); a round shows "18 min" once the next one is started. Start over asks for a second tap when scores exist and clears them. Scores never go in view-only links or copy text. **Version:** shown at the bottom of the page ("Round Robin v1.17"); bump it with the comment on line 1 so "wrong file" is the first thing ruled out. **Skill balance (v1.12):** optional levels per player: 1 Newer, 2 Getting there, 3 Steady (untagged), 4 Strong, saved by name in `S.levels[group]` with groups Crew and Fast (`S.group`), so one person can be a 4 in the crew game and a 3 in the fast game. Scored inside `arrange`/`arrangeTeams` via `skillCost`: +5000 when a 1+1 team faces a team with a 4, +1500 per 4+4 team, +3 × the gap in team totals. Popcorn gets 400 tries when levels are on. "Tough draw" tag + summary count on the organizer's screen when rule 1 or 2 can't be met (in Fixed partners only rule 1, since you chose the teams). Never in copy text or view-only links. Keeping Strong players apart costs repeat partners (8 players with 2 Strong: 2 repeats minimum). **Share view-only link:** button by Copy. The whole schedule rides in the link after `#view=` (`1/type/now/sent-time/round-count/names/rounds`; each player is one character from 0-9A-Za-z, a round is its courts' four players in a row, then `-sitting`, then `-out`). A snapshot, not live: a reshuffle or an Out means a new link. Viewers see the rounds read-only with a "Find me" picker (remembered as `gp_rr_me`); opening one never reads or writes `gp_roundrobin`, so the organizer can open their own link safely. A link cut short by a messaging app shows "looks cut off." On phones it opens the share sheet; on a computer it copies. **Remove from lineup:** the last choice in each player dropdown. Everyone below moves up and the count drops by one; in Fixed partners the last player (the sub, if any) fills the gap instead, so the other teams stay together. Blocked once that player has played or sat a round (use Out). **Partner request + hand swaps:** pairing the requested pair by hand in a round makes it one of their games (`S.req.at` keeps the list); if that's more than requested, their nearest unplayed game is reshuffled without them. Splitting them by hand frees that round. New shuffle and Reshuffle keep those rounds; changing the pair, games or When starts the placement fresh. **Home-screen app:** added from Safari's Share → Add to Home Screen, it opens full screen as "Round Robin" with the grumpy pickle icon (`/apple-touch-icon.png` at the site root, which iPhone also checks on its own for every page; bump the `?v=` on the page's link when the icon changes). No web manifest: on iPhone it can override the touch icon and leave a letter icon instead. A Refresh button shows in the top bar only there, since home-screen apps have no reload; it's safe because everything is saved on the device. An icon or name change only shows after deleting the home-screen icon and adding it again |
| `team-match.html` | Tools: Team Match v1.0, MLP-style without genders. Two teams of four (typed in, loaded with `team-match#play=` eight names where the first four are one team, or **Auto-create teams**, which spreads Strong players first, then evens level totals, then spreads Newer players, using Round Robin's levels for Crew or Fast, read-only from `gp_roundrobin`). Each round, both teams split into pairs (four players split three ways, so 3 rounds = everyone partners each teammate once) and play on two courts; the split and matchups are picked to avoid repeat partners, then repeat opponents, then uneven games. Tap a name on each team (teams card) to trade them; tap two teammates in a round to switch who partners whom. Score boxes per game (partial OK, "to N" from the Games to setting); a scored round is locked and teams lock once anything is scored. Scoreboard of games won; when every game is scored and it's tied, a **Singles tiebreaker** box appears (score, plus optional who played or tag team). Points table: team games won and points, player PF/PA/+/−, closest game. Copy for the group chat includes scores and the result. Saves to `gp_teammatch` on the device. **Noindexed** until it's been tried with the crew; then drop the `noindex`, add to `sitemap.xml`, and consider a view-only link and Start-tap timing like Round Robin |
| `stats.html` | Tools: **Stats & GruPR** v1.0 (Grumpy Pickleballer Rating). Reads saved nights from `gp_rr_history`, written by Round Robin's **Save night** button (v1.16): played rounds only (started or scored), stored by name, with the group (Crew/Fast), format, round lengths, and a snapshot of that night's levels. Re-saving updates the same night; Start over warns when scores aren't saved. **GruPR**, per group (recomputed from all saved nights on every load): everyone starts from their *current* Round Robin tag, retroactively (v1.2; falls back to the tag saved with the night, then Steady), so retagging re-scores the past (Newer 3.00, Getting there 3.25, Steady 3.50, Strong 3.75); for each scored game, team strength = average of the two players, expected point share = 1/(1+10^(−gap/0.8)), and all four players move by K × weight × (actual − expected), K 0.30 for a player's first 10 games ("new"), 0.15 after; partial games weigh (total points ÷ 1.5 × target), capped at 1. Point share shown alongside. After 20 games, a GruPR in a different level band than the tag shows "Plays like …?" (bands at 3.125 / 3.375 / 3.625). Sort by tapping a column; alphabetical by default. **Saved nights**: open to fix scores, exclude from stats (kept, not counted), move to the other group, delete (two taps). **Backup**: Export (share sheet on phones, download on computers; file `grupr-backup-YYYY-MM-DD.json`) and Import (merges by night id); a banner nags when saved nights are more than a week un-backed-up. **Merge names** for the same person saved two ways. **Before you try something new** (collapsible, bottom): the gotchas, written for Tom's setup (home-screen app only, fixed name list, a last initial only for a new person who shares a name). Noindexed; nothing ever leaves the device |
| `whats-new.html` | The full What's New log, grouped by month. Filled in by nav.js from UPDATES |
| `pre-snap-read.html` | Returning serve like a quarterback reads a defense: formation, snap, call, conditions, knowing your crew |
| `who-gets-the-lob.html` | Generally, the opposite side calls it and gets it and the lobbed player switches, with an exceptions note. Two court diagrams: the lob and getting pulled wide |
| `communication.html` | Talk to Your Partner: the one-word calls and how to use them |
| `finding-your-paddle.html` | The best paddle is the one that works for you; how to try before you buy |
| `weighting.html` | Where to add weight and what it changes, with a tappable paddle diagram and a three-question quiz |
| `why-you-play.html` | The ethos: who you are on the court and how you treat people |
| `mental-game.html` | In-match technique: the serve routine as a kit, the silent head |
| `game-within-the-game.html` | The head game: fumbling the ball, the second chase during the routine, "BALL ON!", even the pros play it (reps). Notes footnote credits Sonya (first name only) for the term |
| `line-calls.html` | Playing the Game: if you think it was out, it was in; partners disagree, it's in; call it the best you can; don't play line judge from 29 or 44 feet away. Rulebook aside, now cited: four numbered footnotes (USA Pickleball 2026 rulebook, Rules 8.A, 8.D, 8.H, 3.A) with a Sources list at the bottom. Also "An out call comes from one of three places" (it was out; it was in and they erred; it was in and they want the point) and the rule of thumb that one call isn't worth the lost pickleball time, except for an egregious repeat offender. Rec-game framing, not tournament |
| `lose-like-a-winner.html` | Sportsmanship in Playing the Game: don't slam it just because you can, lose like a winner, same posture every game |
| `getting-better.html` | The learning ladder, the ATP, luck cuts both ways |
| `_template.html` | Starting point for new pages. Noindexed and redirected away |

## What's New

Every change worth telling people about is one line in the `UPDATES` list near the top of `nav.js`, newest first:

```
["page-slug", "2026-10-14", "new", "One short line about what changed."],
```

Use `"new"` for a new page and `"updated"` for a change to an existing one. That one line drives four things:

- **The hub strip:** the latest three entries, under the intro.
- **Since your last visit:** returning visitors see "N new things since your last visit" instead. Their last visit date is kept only in their own browser (localStorage). Nothing is sent anywhere.
- **Tile badges:** a New or Updated pill on the hub tile for 30 days (`BADGE_DAYS`), or longer for someone who hasn't been back since.
- **whats-new.html:** the full log, grouped by month.

Skip typo fixes and wording tweaks. Add a line when a regular would want to go look.


## Rants already on the site

Tom's rules of pickleball that already have a home. Check here before writing a new page; a new rant often belongs on an existing one.

- **Warm up, don't wreck your knees.** Never static-stretch a cold knee. → Dynamic Warm-Up, Knee & Foot Routine
- **Let the court do the work.** The serving team starts on defense; the middle usually goes to the forehand. → Positioning Basics
- **Move like you're tied together.** → The Rope
- **Get it over once more and let them miss.** → The Reset
- **Read the return like a quarterback.** → The Pre-Snap Read
- **Who gets the lob:** generally, the other side calls it and gets it, and the lobbed player switches. → Who Gets the Lob
- **Talk to your partner.** Mine, Yours, Switch, Stay, Out, Bounce. Advanced: the wide dink, edge line to edge line. → Talk to Your Partner
- **If you think it was out, it was in.** Partners disagree, it's in. Call it the best you can. Don't play line judge from 29 or 44 feet away. → Line Calls
- **Don't slam it just because you can.** Lose like a winner, same posture every game. → Lose Like a Winner
- **The best paddle is the one that works for you.** Try before you buy. → Finding Your Paddle, Grips, Weighting
- **The score is information, not identity.** Play the person, not your ego. Playing down is a gift. Take another one (net, long or wide). Tap the paddle, mean it. → Why You Play
- **The ritual and the silent head.** Close your eyes, wait for the sound. → The Mental Game
- **Fumble it, kick it, chase it, BALL ON!** Even the pros play it. → The Game Within the Game
- **Every step of learning a shot is the hardest part.** Luck cuts both ways. → Getting Better
- **Stacking**, for when you're ready. → Stacking
- **The one-liners** live on the sayings page. → Things I Say on the Court

### Ranted, not posted yet

- **Low tennis slices and spinny serves:** the grumpy version waits until Tom is less grumpy. (The scout's version is live as Case Files 05 and 06.)
- **Sayings in the parking lot:** "A routine isn't a routine if you don't do it regularly." "Nice serve." "You!" (and the matching fix on Talk to Your Partner). "Played harder at 0–7 than 0–1." "Brains are pretty fast."
- **Deep dives:** Take another one, Luck cuts both ways, The silent head.

## To do

- **Round Robin, next:** Tom sorts nice-to-haves from must-haves. Candidates: a live-updating version (the snapshot share link is built: Share view-only link) (needs a small Cloudflare store, names on a server, sessions auto-delete after a few hours); scores and standings; a generic public version without the grumpy branding. Pickleheads MCP can't send messages, so it can't post rounds.
- **Stats, next:** a per-player page (their nights, partners and GruPR over time), and GruPR in Team Match. Built Dec 18: Save night, Stats & GruPR, point share, exclude, backup, merge, level nudges.
- **Team Match, GruPR-balanced (idea, Dec 18; build when Tom is ready to try the format):** Auto-create uses GruPR for the chosen group (falls back to the tag for anyone unrated). Instead of equal totals, test all 35 ways to split 8 into two teams of 4, play each out in the math (schedule the rounds, predict every game from GruPR), and pick the split closest to a 50/50 chance of winning the match. Equal totals aren't enough: one ace plus three weaker players plays differently from four middle players. Show the prediction ("Expected 3.1–2.9 games; Team A wins 53%"), and say so when no split gets within 45–55%. Add Save night to Team Match so its games feed GruPR. Multi-team league nights: not now (too much to run alongside a job); saved nights and GruPR are the groundwork if it ever happens. Team Match stays its own page.
- **Stats, small tweaks (parked Dec 18 on purpose: let the current features settle first):** (1) **Recent Share**: show point share over the last 20 games (or last 6 nights) instead of lifetime, since a lifetime average barely moves after 100 games; GruPR doesn't have this problem (each game moves it the same amount, ×0.15 after 10 games; an improving regular closes about half the gap in 3 nights, most of it in 6–8). (2) **Returning players**: after about 6 weeks away, a player's first few games back move at the "new" rate (×0.30), so a rating frozen during a long absence catches up quickly.
- **GruPR as a predictor (idea, Dec 18; wait for a few weeks of nights):** GruPR already computes an expected point share for every game. Build in this order: (1) a report card on Stats (how often the favorite won, average miss in points) so Tom can tell whether to trust it, and a signal to retune K and the 0.8 scale from his backups; (2) "Upset of the night": the game that beat its prediction by the most (celebrates the underdog, not a leaderboard); (3) an expected score under each court in Round Robin, organizer's phone only, never in copy text or view-only links; (4) the Team Match win-chance prediction uses the same math.
- **Crew ↔ Fast exchange rate (idea, Dec 18):** keep the two GruPRs separate (crew games never move a Fast rating). Use the players who play both (mostly lower, middle and lower-upper Fast players who also play crew) to measure the average gap between the scales (e.g. crew runs +0.20 for the same person). Uses: (1) a crew regular's first Fast night starts from crew GruPR minus the gap instead of their tag; (2) a "Fast-equivalent" column on the Crew tab; (3) flag anyone whose personal gap is far from the norm. Don't blend crew games into Fast ratings. Trigger: about 3 overlap players with 10+ games in both groups; until then the Stats page shows "not enough overlap yet."
- **Fast game name:** still open (The Deep End, Heat Check, Sweat Session, Fast Lane, or keep PB AF).
- **Team Match, after the first trial:** remove `noindex` and add to the sitemap if people like the format; view-only link; Start-tap round timing; league play (12–16 players over several sessions) if it catches on.
- **Round Robin, later:** a "goes by" note per name, kept on the device, so Pickleheads names (Helena C) load as the name people use (Linka). Mid-game scores for comeback stats (probably too much).

- **Blendering (Tom's term, Oct 24):** moving your opponents around so much they don't remember which side they started the point on. A search found no prior use. Candidate saying ("Blender them") with the real tactic: side to side, hit where they just left; ties to Who Gets the Lob (switches). Scout option: claims he invented it, then blenders himself and serves from the wrong side.
- **Banked line (Point Break, modified):** "Pickleball is the source. It can change your life. Swear to Mr. PBSF." Home TBD: maybe the Mr. PBSF introduction, or merch.

- **Weighting, My build:** update as the hybrid test on the elongated paddle settles.
- **Sayings:** only Tom's own lines go on the sayings page and in hub tile quotes. Add new ones as they come up at the court.

- **Warm-up video slots:** footage drops in when it exists.
- **Parked, on purpose:** leg-length consistency across figures, tap-to-open benefits on warm-up moves.
- **Grips:** confirm whether the over-the-shoulder shift is a true overhead or a high forehand put-away, then settle the aside.
- **Maybe:** a pickleball journey blog. If it happens, Astro can pass these pages through untouched.

## Tom's to-do

- **Sayings:** review the "what I mean" and "why I think it works" text (Claude wrote most of it), and add "Brains are pretty fast."
- **Deep dives:** Take another one, Luck cuts both ways, The silent head.
- **Mr. PBSF:** leg-length consistency across figures, tap-to-open benefits on warm-up moves. Also give him a proper introduction somewhere on the site, so readers know who the stick figure is.
- **Mascot cleanup:** a human-drawn vector version of the grumpy pickle (fixes the headband knot covering the P, the hands, and the stray holes) before it goes on anything for sale.

## SEO

- Every indexable page has a keyword-first title, a meta description, a canonical URL, and Open Graph tags. The preview image is `img/og.png`.
- `sitemap.xml` lists the twenty-two indexable pages. `robots.txt` points to it.
- Canonical URLs have no `.html` because Cloudflare Pages drops the extension.
- When Stacking is written: remove its `noindex`, add it to `sitemap.xml`.

## Deploy

Cloudflare Pages, connected to this repo. Framework preset: None. Build command: empty. Output directory: root. Push to `main` and it redeploys.

`_redirects` keeps this README and the template off the public site.

Local preview: run `./pages` in this folder.
