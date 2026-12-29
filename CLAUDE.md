# Pretty Kitty: Don't Get Caught

A small browser game: a grumpy cat wrecks things in a room while its owner is not looking. It is part of an illustrator's portfolio, so how it looks and feels matters more than features.

- Play link (GitHub Pages, served from `main`, root folder): https://savchuk-art.github.io/pretty-kitty/
- The whole game is one file, `index.html`. No build step, no dependencies. The font (Baloo 2) loads from Google Fonts.
- The `design_*`, `card_design_options` and `test_pictures` folders are design pictures kept for reference. They are not used by the game.

## Working with the owner

The owner is an artist, not a developer.

- Use short, plain English. No Git or code words. Show results as pictures or a page to open.
- Make technical decisions yourself and say briefly what you chose. Ask only about design and content.
- For a design change, offer several options to pick from (pictures, or a preview page) before changing the game.
- Pushing to `main` changes the public play link. Commit locally whenever work is finished, but push only after the owner says so ("Put it online").
- Before a push: check that no personal names, local paths or e-mail addresses are in tracked text files, and that commits are authored as `savchuk-art <savchuk-art@users.noreply.github.com>`.
- Do not install fonts or download files without asking first.
- You cannot hear sound. Say so, and let the owner judge every sound by ear.
- Do not guess the address of the owner's portfolio site.

## How the game is put together

- Canvas is 960x540 logical pixels (`W`, `H`). Rooms, HUD and cats are drawn in a 1280x720 design space scaled by `DS = 0.75`. Cat scale `CS = 1.3`.
- Pages (`state`): `gate` (click to start) → `intro` (logo, loading bar) → `menu` (mugshot start page) → `select` (pick a cat) → `rooms` (pick a room) → `play` → `win` / `caught` / `timeout`, plus `bye` (closing page).
- `LEVELS`: living room, kitchen, bedroom. Each has a time limit, work speed (`wx`), noise speed, and how long the warning lasts (`warn`).
- Play loop: hold a thing to wreck it. Wrecking fills the noise ring by the owner's head. When it is full, or at random, the owner shows a "?" (`warn`) and then looks (`look`). Holding during a look means caught, which plays a hug scene. One chance per try (`CHANCES = 1`).
- "Try again" keeps the things already wrecked and costs one star (`startLevel(i, true)`, `hugs`).
- Pressing a thing while the owner looks does not lose: the cat waits and starts when the look ends (`cat.wait`).
- While the owner looks, a pink eye ring by their head shows how long the look still lasts (`lookChip`).
- The exit button asks "Leave the game?" first (`askExit`).
- Cats: `CATS[0..3]` are Bumble, Party Pooper, Miss Claws, Roary, drawn by `drawCatAt`.
- Prizes and progress are saved in `localStorage` (`pk_prizes`, `pk_level`, `pk_best`, `pk_cat`).

## Sound

- All sounds are made in code with Web Audio, except the start-page cat sound.
- The start-page cat sound (`MEOW_SND`, played by `meow()`) is a real recording embedded as MP3: a grown female cat's meow with an angry hiss under it. Both sources are CC0 from Wikimedia Commons: "Maullido de gata hembra.ogg" by George Miquilena and "Cat hissing - Zabuhailo.wav" by Zabuhailo.
- Computer-made cat voices were tried and rejected by the owner as not cat-like. Use real recordings that are free to use for any new animal sound.
- Buttons use a soft "bubble" click. The owner dislikes harsh or buzzy sounds.

## Design decisions already made (do not undo without asking)

- Outlines are navy, not black.
- The start page is the "Mugshot" design with a speech bubble, no white flash, and the cat sound as the cat pops up.
- Cat cards are the "Cat-head" design without the dark outline.
- Buttons work on release over the same button; clicks elsewhere do nothing.
- Being caught ends in a friendly hug, not anger from the owner. The cat is angry the moment it is seen and yowls when picked up.
- The noise sign sits next to the owner (a ring), not in the top bar.
- The kitchen owner wears a plain yellow top (no apron).

## Testing

- `window.PK` is a test hook (`tick`, `hold`, `look`, `pick`, `startLevel`, ...). Script-level names such as `state`, `update`, `draw`, `things`, `owner`, `cat` can be reached from the browser console.
- Real-time play through tools is not practical. Test by stepping `update(1/60)` and `draw()` by hand, by bots that hold and release with human reaction times, and by looking at rendered frames.
- After every change: step through gate → intro → menu → select → rooms → play → win / caught / timeout / bye, run a long random-click pass with drawing on, and check the console for errors.
- Not testable by an assistant: how sounds actually sound, and a real phone.

## Still open

- When the owner gives the final portfolio address, add a second button on the closing page that links to it.
- Ideas offered and not yet answered: keep half-finished things after a hug too; make the end panel smaller so the hug stays visible; restyle the room-choice page.
