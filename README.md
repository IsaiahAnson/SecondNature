<img src="https://raw.githubusercontent.com/IsaiahAnson/second-nature/main/docs/banner.svg" width="100%" alt="Second Nature, a learning app by Isaiah Anson. Build chunks, recall them, make them habits. One HTML file, No build step, Runs as a Claude artifact.">

A single-file learning app: build **chunks** of what you learn, recall them on a spaced schedule, and turn what you know into habits.

Everything is one HTML file (`second-nature.html`). Open it in a browser and it works, saving to that browser. Publish it as a [Claude artifact](https://claude.ai) and it gets a shared database, syncs between your devices, and can ask Claude to check your recall.

![Recall page](docs/recall.png)

![Method page](docs/method.png)

## What's inside

| Section | What it does |
|---|---|
| **Recall** | The cards due today, most overdue first. Predict how well you'll do, recall with nothing open, reveal your notes, score yourself. Relearn on the spot when you blank. A session you leave part-way is saved and resumed. |
| **Learn → Capture** | Jot ideas while you read, then turn one into a chunk in your own words. |
| **Learn → Collection** | Every chunk you've built: search, filter by subject, edit, practise its cards, and see the web of links between them. |
| **Learn → Traits** | Tie a technique to a moment in your day and practise it until it's automatic. |
| **Learn → Progress** | Does your confidence match your recall? What should you practise next? |
| **Learn → Method** | The five-stage chunk system the app is built on, as an illustrated reference page: working memory, chunking, the two modes, the neuromodulators, procrastination, spacing and recall, with the research behind each. |

Review gaps start at 1, 2, 4, 9, 19, 55 and 180 days. **Cold** moves a chunk to the next gap and **Mostly** keeps it on the gap it's on. **Fragments** steps it back one gap and **Blank** sends it back to the first; both come back tomorrow. From there each chunk drifts to its own pace.

The app ships with nine starter chunks from *Learning How to Learn* (Barbara Oakley and Terrence Sejnowski), so Recall has something to do on day one. Delete them once you have your own.

## Run it

**On its own.** Open `second-nature.html` in a browser. Everything is stored in that browser's local storage. The backup buttons at the bottom of Recall save and restore a JSON file, so you can move between browsers.

Opened as a file, everything works except the Claude buttons (recall checks and suggestions) and syncing between devices; those need the artifact version. Backups work both ways: in a plain browser tab the browser saves the file, and inside an artifact the `downloads` capability does.

**As a Claude artifact.** Publish the file as an artifact with these capabilities:

- `db` — a shared document database, so your data lives with the page and follows you between devices.
- `user` — your private folder in that database, used to sync a paused recall session between devices.
- `sample` — lets the page ask Claude for help: checking a recall against your notes, suggesting practice cards and links, checking a chunk before you save it, and drafting wizard fields. Optional; every Claude button disappears when it is not granted.
- `downloads` — the backup buttons.

The page checks for each capability at load and quietly falls back when one is missing, so it also runs fine with none of them.

## Make it yours

The file is plain HTML, CSS and JavaScript with no build step and no dependencies beyond one Google Fonts link.

- **Colours and type:** the tokens at the top of the `<style>` block (`:root`, then the dark and light overrides).
- **Starter chunks:** the `STARTERS` array near the top of the main script. Replace them with your own subject, or empty the array.
- **Review gaps and scores:** `GAPS`, `PRED` and `SCORES`, next to `STARTERS`.
- **Method page:** one `<template>` block (`methodTpl`), cloned straight into the page. Edit the copy there.

The main script is written in plain ES5-style JavaScript with no framework: one state object (`S`), a `store` object that talks to either the artifact database or local storage, `renderAll()` to redraw, and one delegated click handler that dispatches on `data-act` attributes.

## Privacy

- **As a file:** everything stays in that browser's local storage. The only outside request is the font stylesheet from Google Fonts. There is no analytics and no third-party script.
- **As a Claude artifact:** your chunks and inbox live in the artifact's database, under the Claude account that published it. Everyone the artifact is shared with sees and can edit the same chunks; only the paused recall session in your `user` folder is yours alone. The publisher may be able to view and delete what is stored there, so share a copy only with people you'd show your notes to.
- **Claude checks (`sample`):** when you reveal an answer you typed (12 characters or more), the page sends that answer and the chunk's notes to Claude to check it. Suggestions, chunk checks and wizard drafts send the text they work on. Claude handles it under Anthropic's terms. Publish without `sample` and nothing is sent to Claude.

## Contributing

Issues and pull requests are welcome; anything you send is shared under the same licence. Keep changes small and self-contained, and check the page still opens on its own (no artifact) after your change.

## License

[PolyForm Noncommercial 1.0.0](LICENSE). You can use, change and share Second Nature for free, for any purpose that does not make money. Selling it, or using it in paid work, needs my written permission.
