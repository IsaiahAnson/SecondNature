# Changelog

Second Nature is one HTML file, so each entry here is one new version of that file. Each entry is headed by its date. The app does not show a version number.

## 2026-11-02 — Recall and chunks only
- The Quests page and the whole quest game are gone: daily quests, runs, fuel, streaks, XP, ranks, medals, trails, the character card, days, habits and checklists.
- Pip, the companion bunny, is gone, along with the Snowball (the Starter page and the Motivation page) and the Focus pages (My day, Focus room and Toolkit).
- The Today menu is gone. The bar now holds Recall and the Learn menu (Capture, Collection, Traits, Progress, Method).
- Recall is now the first item on the bar and the page the app opens on.
- The strip at the top now shows two cards: what is due for recall, and your recalls on each of the last seven days.
- Fixed: Recall no longer stops with an error when a due chunk has no gist or picture yet.
- The page loads one font stylesheet instead of two.
- Traits works without quests: moments, Did it / Missed it, the weekly automaticity check, the six-week review and graduation. It no longer links to quests or shows practices on a board.
- Saved data is untouched: old quest data sits unused in the database, nothing is deleted, and backups still restore.

## 2026-10-16 — a shorter menu bar
- The top bar now has three items: Today (My day, Quests, Starter, Focus room, Toolkit, Motivation), Recall with its due count, and Learn (Capture, Collection, Traits, Progress, Method). Every page is still there; only where it sits in the menu changed.
- A small dot on Today or Learn means something inside wants your attention.
- On phones the bar fits on one row, and menus open upwards when there is more room above, so nothing runs off the screen.
- Menus now close as soon as you pick a page, press Escape or tap the open tab again.

## 2026-10-16 — old dread and expedition XP no longer counts
- XP earned on dreads and expeditions before they were removed no longer counts towards your total XP, your quest rank or the Momentum card. Each expedition step took 20 off and each summit 60; the automatic "Plan the route" step never gave XP, so nothing comes off for it.
- Nothing saved is changed: the app simply leaves that XP out when it adds up your total. While your old expeditions load, the rank card says "Adding up your XP…" for a moment, so the number never jumps.
- The Quests menu line now reads "today's run, quests and trails" instead of mentioning the old map.

## 2026-10-16 — the Journal is gone
- The Journal panel on the Quests page has been removed, together with everything that lived only there: dreads, expeditions, chapters (with their paths and vows) and the regions map.
- Their medals (Dread feller, Summiteer, Storyteller, Explorer) are gone, so there are 16 medals now. Dread and expedition steps no longer appear in plans, cost fuel or give XP and effects, and Pip no longer talks about them.
- Trail stages on quest rows and landmarks from Recall stay. XP already earned stays in your rank.
- Saved dreads, expeditions and chapters are left untouched in the database; the app just no longer shows or changes them.

## 2026-09-30 — 12-hour clock
- Every time of day the app shows is now on a 12-hour clock with AM and PM ("7:30 AM", "2:10 PM", "12:00 PM" at noon), the same in every browser and language setting. Hour labels read "9 AM".
- Timers, countdowns and durations ("25:00", "15:46", "1h 20m") are unchanged, and so are saved data and the time pickers.
- If-then plans read typed times either way ("14:30" or "2:30 pm"), and show them as "2:30 PM".

## 2026-09-29 — Focus: a daily plan, a focus room and a toolkit
A new Focus group in the tab bar, built on research about motivation, attention and time. Every step and tool shows how solid its evidence is (68 findings, each with an honest grade), and tapping a grade shows what the studies found and what they don't show.
- My day: one card that always shows the next step, with one big Start button and Smaller, Later and Skip. Every step has a smaller version that counts in full. The day adapts to your fuel (Low, Some, Full) and the time you get up: daylight, food, moving before your first focus block, your one thing and its first move, focus blocks, a walk after lunch, a short block of dull jobs, recall, an evening shutdown that writes tomorrow's first step, and a wind-down. Steps you do elsewhere (a Starter push, a walk quest, a recall) tick themselves.
- Focus room: a gently moving scene you can change (eight of them), a mixer of twelve ambient sounds made in the browser (rain, fire, stream, brown noise and more) with presets and saved mixes, a big timer with Sprint, Short, Long and Flow modes, break cards that suggest a quick move, Pip working beside you, a place to park stray thoughts, stats with a heatmap, and a full-screen focus view. Sound is off until you turn it on. Calm motion shows a still scene.
- Toolkit: 21 tools you tap and do, grouped by what's happening (can't start, drifting, time slipping, head too full, feeling bad, can't stop, can't sleep): a two-minute start, a task slicer, if-then plans, want and should pairs, a prize shelf, move now, time guessing, a brain dump and more, plus myth cards and the full evidence library.
- Focus sessions and moves feed XP, your effects, Pip's feelings and the best-hour curve, with daily caps. Nothing is ever taken away for a missed step.

## 2026-09-27 — next snowballs, ranks and medals, and more of Pip's feelings
- Snowball: the goal you typed stays pinned at the top of every screen, with the steps you have done under it.
- When a push ends, three suggested next snowballs show straight away, built from that goal. With Claude available, its own ideas replace them a moment later; Other ideas asks again, Type my own lets you write one, and I'm done with this goal closes it out.
- Picking a prize no longer clears the first-step box.
- Loud alarm: when the timer runs out, a rising three-note chime plays three times (about 2.5 seconds) and phones vibrate. It is scheduled ahead, so it still sounds when the tab is in the background, and only one open tab rings. Ending a push early yourself plays one quiet chime instead. The bell button switches the alarm off.
- Quests: Add a quest opens about 40 everyday ideas grouped into Body, Mind, Work, Home and Habits, with search. You can still write your own.
- Ranks and medals: XP now earns a rank with an emblem, and 20 achievements come in bronze, silver and gold. They count what you have already done, so existing progress shows at once.
- Quest rows carry category icons and colours.
- The "keeps not happening", Next best and Plan for today panels are hidden from the Quests page for now.
- Pip has 19 feelings now (hopeful, proud, determined, missing you, restless, curious, cosy and more), driven by the kinds of quests you do, streaks, the time of day, your fuel, recalls and snowballs. Pip can show two at once, and How I feel says why.

## 2026-09-26 — smooth on every computer
- The background glows no longer blur on every frame. On computers without graphics acceleration (acceleration switched off, older laptops, virtual machines, remote desktops) a first visit ran at about 13 frames a second; it now runs at 60. It looks the same.
- If a device still draws slowly, a first visit switches to Calm motion by itself and says so once. Anyone who has tapped Motion keeps their choice.
- The background stops moving while the tab is hidden.

## 2026-09-26 — a plan for the day, and a check that learns
- Day plan: the fuel you pick (Low, Some, Full) now shapes a plan for the rest of the day. It learns the hours you actually get things done from the last six weeks, puts the hardest recall in your best hour and the dread’s first step in the next best, and shrinks to three small things on a low day.
- The Claude recall check learns from you: Fair, Too harsh and Too soft votes under each check, plus the gap between your scores and Claude’s, tune how generous it is.
- Maintenance pass: once a week, Progress queues up to five suggested rewrites, better pictures, splits or new cards for chunks that keep slipping or need work. You apply or dismiss each one; nothing changes on its own.

## 2026-09-25 — tidy-ups
- Marking a practice card no longer jumps the page to the top.
- The "Make a card" buttons under the Claude check are gone.
- The Snowball tab group is folded into a Quests menu (Quests, Starter, Motivation) to save room in the tab bar.

## 2026-09-25 — a kinder recall check, cards after each recall
- The Claude recall check now scores on three parts (the idea, the why, the when). The metaphor and links to other chunks are memory aids: welcome, never required, never counted as misses. When torn between two scores it now picks the higher one if the core idea is there, and lists at most two or three misses that matter.
- The self-scoring copy says the same: Cold is the idea, the why and the when; the fourth point on the recall card is marked optional.
- A chunk's practice cards now run straight after its recall (Mostly or Cold), inside the same session, and the session resumes at the next chunk when the round is done.

## 2026-09-25 — Method figures keep their hover, lose the pointer light
- The Method page figures no longer carry the pointer-following light; the hover border, lift and glow stay.

## 2026-09-25 — Progress charts and effect bars
- Four new charts on Progress: where your chunks sit on the gap ladder (split by last score), a 12-week recall activity heatmap, weekly recalls stacked by score, and a per-subject Cold share with overdue counts. All have hover and keyboard tooltips and work in both themes.
- Effect cards on the Quests page: the fade bar shared a class name with the Claude feedback box and inherited its padding and border. It now has its own class and a slim gradient bar.

## 2026-09-24 — audit fixes, smarter recall, Claude features

### Recall and scheduling
- Scoring Fragments brings the chunk back tomorrow one rung down, instead of advancing it.
- Late recalls earn partial credit for the time the memory held.
- Recalling a chunk before it is due is logged as practice: no pips, no quest tick, no run completion, and it stays out of stats and XP.
- Calibration is now "Cold or not": you predict whether the recall will come back cold, and the app scores that prediction with confidence bands that widen when there are few data points. It reports after 8 scored recalls.
- The due list sorts by relative overdueness (days late divided by the gap) and interleaves subjects.
- Gaps are spread by about 5 percent per chunk so a batch added together does not all come due on one day.
- After a relearn the chunk gets a retest, recorded as a retest rather than a fresh score.
- Chunks that keep slipping get a leech tag, a "Keeps slipping" coach card on Today, and an "Illusions" list on Progress.
- Practice cards carry a date and are picked oldest-first.

### Quests, Snowball and the character
- Starting a task from a quest opens the Snowball with a link token, so finishing there closes the quest. A busy Snowball shows a toast instead of dropping the task.
- Two open tabs no longer fight over quest claims; one claims, the other adopts its state.
- The day turns over at midnight while the page is open.
- Quest counts read from stored day records, recall progress checks after every recall, and runs can be undone.
- Weekend reviews have stable ids so they cannot be answered twice.
- Boons are removed. Runs are put down with plain fuel and effect cost is computed per path.
- Struggling quests are detected and offered a reshape, a snooze, or an archive.
- Chapters show what is owed and a guess at who helped.

### Data, storage and polish
- Backup version 2: the file holds every collection, and restore shows a plan first, writes in batches with retries, and prunes dangling links.
- Records carry an updated timestamp so an older backup cannot overwrite newer work on restore.
- Storage full is reported honestly, and the inbox keeps your text if a save fails.
- Duplicate detection when adding a chunk, automatic subject guessing, and a stale badge on chunks not touched in a long time.
- Rendering is batched per frame, game maths and day records are cached, and search is debounced.
- The Add button waits for the database to connect, with a note after 20 seconds on a slow connection.
- Accessibility: toast announcements, Theme and Motion labels, current-step marking, 40 px touch targets on touch devices.

### Claude features (optional, hidden when Claude is not granted)
- One shared helper handles every call, with a consistent box: idle, busy with Stop, error with Try again, done. A refusal hides every Claude button for the page.
- Suggest practice cards, in the editor and on the wizard.
- Suggest links to other chunks, with a Tick button per suggestion and nothing ticked for you.
- Keep the check: "Make a card" from a missed recall, misses recorded on the chunk's history, and a drift note on Progress when your scores and Claude's disagree.
- Check this chunk: quality problems listed in the editor with an "Apply suggestion" that never saves.
- Wizard assists on the picture, cue, notes and name steps.
- Leech doctor on the "Keeps slipping" card: rewrite the gist, rewrite the picture, or split the chunk.
- Quests: reshape a struggling quest, draft a first step for a dreaded task, draft expedition steps, write a chapter story.
- Snowball "Smaller" button that asks for a smaller version of the current step.

### Known gaps
- The projection reads the ladder only.
- CSV export averages include early recalls.
- JSON export refuses when there are no chunks.
- Snowball links in flight from before this version have no token.
- The leech doctor appears only on the Today coach card.

## 2026-09-24 — Method figures and hover glow
- Nine new Method-page figures drawn from the course, plus a tidy of the existing ones.
- Octopus of attention redrawn, held slots in teal, diffuse mode as dot-to-dot links.
- Hover glow on figures is filter-only (a CSS transform on SVG groups that carry a transform attribute makes them jump).
- Smoother aurora background and no dark band when scrolling.

## 2026-09-23 — first public template
- Stripped of the owner's personal sections and data; sample character is "Sam", default name is "You".
- Links grouped by topic; Bestiary removed.
