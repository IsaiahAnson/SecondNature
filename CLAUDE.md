# Second Nature

A single-file learning app by Mentalize. You build chunks of what you learn, recall them on a spaced schedule
and turn techniques into habits (traits). The whole app is `second-nature.html`. Opened as a file it saves to
that browser. Published as a Claude artifact it gets a shared database, device sync and Claude recall checks.
`README.md` covers features and privacy, `docs/customising.md` the code map, `docs/publishing.md` the artifact
capabilities and data layout.

## Parts

- `second-nature.html`: markup, CSS and one main script. Plain ES5-style JavaScript, no framework: one state
  object (`S`), a `store` object, `renderAll()`, and one delegated click handler on `data-act`.
- `CHANGELOG.md`: one dated entry per new version of the file.
- `docs/`: customising and publishing guides, README images.

## Commands

There is no build step, package file or test suite. To check a change, open `second-nature.html` directly in a
browser (no artifact) and use the pages you touched. Then check them again as an artifact if the change touches
storage, sync or Claude features.

## Rules for every change

1. **It works with no capabilities.** `db`, `user`, `sample` and `downloads` are each optional. The page checks
   for them at load and falls back. A Claude button is hidden, not broken, when `sample` is missing.
2. **Saved data is never lost.** An update does not delete or rewrite stored documents. Data from removed
   features stays in the database, unused. Old backups still restore.
3. **`store` is the only thing that touches storage.** Writes go through `store.setDoc`, and ids pass
   `validId`. Data read from local storage or a backup is checked before it is used.
4. **User text is escaped.** Chunk, card, inbox and trait text goes through `esc()` before it reaches
   `innerHTML`. Text from Claude is treated the same way.
5. **Privacy stays as the README says.** The only outside request is the Google Fonts stylesheet. No analytics,
   no third-party script, no new network call. Text is sent to Claude only through `sample`, only for the
   features the README lists, and only when the user acts.
6. **The schedule matches the README.** Gaps start at 1, 2, 4, 9, 19, 55 and 180 days, with the Cold, Mostly,
   Fragments and Blank moves the README describes. A change to `GAPS`, `PRED` or `SCORES` updates the README.
7. **Motion is opt-in.** New animation sits inside `@media (prefers-reduced-motion: no-preference)` and is off
   under `:root[data-motion="calm"]`.
8. **One file, no dependencies.** No build step, framework or library. The one Google Fonts link stays the
   only external resource.
9. **Times of day use the 12-hour clock** ("7:30 AM"). Timers and durations are unchanged.

## Working rules

- One topic per branch and pull request. Keep changes small and self-contained.
- Each new version of the file gets a dated `CHANGELOG.md` entry in plain words.
- A new page follows the steps in `docs/customising.md` (nav button, section, both tab lists, `renderAll`).

## Reviewing a pull request

- Check the change against the nine rules first, then look for bugs.
- Say which rule a finding breaks and name the file and line.
- There are no automated tests. Flag a change to storage, backup or restore that does not say how it was
  checked with existing data.
- Skip style and naming, and problems that were there before the pull request.
