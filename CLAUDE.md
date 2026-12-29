# Pretty Kitty: Don't Get Caught

A small browser game for an illustrator's portfolio: a grumpy cat wrecks things in a room while its owner is not looking. Look and feel matter more than features.

- Play link (GitHub Pages, from `main`): https://savchuk-art.github.io/pretty-kitty/
- The whole game is one file, `index.html`. No build step. Font Baloo 2 loads from Google Fonts.
- The `design_*`, `card_design_options` and `test_pictures` folders are old option pictures. The game does not use them; do not read them unless asked.

## Working with the owner

The owner is an artist, not a developer.

- Short, plain English. No Git or code words. Show results as pictures or a page to open.
- Decide technical things yourself. Ask only about design and content.
- For a design or sound change, first offer numbered options (pictures, or one preview page with buttons), then apply the chosen one.
- Pushing to `main` changes the public play link: commit locally when work is done, push only when the owner says so.
- Before a push: no personal names, local paths or e-mail addresses in tracked text files; commits authored as `savchuk-art <savchuk-art@users.noreply.github.com>`.
- Ask before installing fonts or downloading files. Never guess the owner's portfolio address.
- You cannot hear sound: say so, and let the owner judge by ear.

## The game in brief

- Canvas 960x540 (`W`, `H`); rooms, HUD and cats are drawn in 1280x720 design space scaled by `DS = 0.75`.
- Pages (`state`): `gate` → `intro` → `menu` → `select` → `rooms` → `play` → `win` / `caught` / `timeout`, plus `bye`.
- Play: hold a thing to wreck it. Noise fills a ring by the owner's head; when full, or at random, the owner shows "?" (`warn`) and then looks (`look`). Holding during a look = caught = hug scene. "Try again" keeps wrecked things and costs a star.
- Three rooms in `LEVELS`, four cats in `CATS`. Progress is saved in `localStorage` (`pk_*`).
- Sounds are made in code (Web Audio), except the start-page cat sound `MEOW_SND`: a real recording, CC0 from Wikimedia Commons ("Maullido de gata hembra.ogg" by George Miquilena, "Cat hissing - Zabuhailo.wav" by Zabuhailo). Computer-made cat voices were rejected; use free real recordings for animal sounds.

## Decisions already made (ask before undoing)

Navy outlines, not black · "Mugshot" start page with speech bubble, no white flash · "Cat-head" cat cards · buttons act on release · caught ends in a friendly hug; the cat is angry at once and yowls when picked up · noise ring next to the owner · exit button asks first · kitchen owner in a plain yellow top · soft sounds, nothing harsh.

## Testing

- `window.PK` is a test hook; script-level names (`state`, `update`, `draw`, `things`, `owner`, `cat`, `startLevel`) are reachable from the browser console.
- Play cannot be tested in real time through tools. Step `update(1/60)` and `draw()` by hand, use bots with human reaction times, and look at rendered frames.
- After a change: walk every page, run a long random-click pass with drawing on, check the console for errors.

## Still open

- Add a button to the owner's portfolio on the closing page once the owner gives the address.
