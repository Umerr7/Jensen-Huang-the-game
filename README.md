# Jensen Done Wrong

A 3D action-story game made in **Godot 4.7** for **Hack Club Harvest**.

Jensen wakes up exiled after a scandal and has to fight his way across a giant circuit board — through 555 timers, DIP chips and MOSFETs — to reach Alice. When you get there, you **talk to her in your own words**: Alice's replies are generated live by an AI model, and what you say decides which of four endings you get.

▶ **Play in your browser:** https://abdulrahmaniam.itch.io/huang-rights-his-wrongs

## Features

- Third-person shooter movement: run, sprint, strafe, jump, backflip
- Electronic-component enemies with their own attacks
- Intro cutscene with music
- Free-text conversation with Alice, powered by Google Gemma
- 4 endings: Reconciliation, Sacrifice, Betrayal, Revenge

## Controls

| Action | Key |
|---|---|
| Move | WASD |
| Look | Mouse |
| Jump | Space |
| Shoot | Left click |
| Skip intro | Space / Enter / click |
| Talk to Alice | Walk up to her, then type |

<!-- TODO: check these match your input map -->

## How the AI dialogue works

`scripts/gemma_client.gd` sends the conversation to a Cloudflare Worker (`cloudflare-worker/worker.js`), which adds the API key and calls Gemma. The game never ships a key. If the AI is unreachable, Alice falls back to written lines so the game still works.

## Running from source

1. Install Godot **4.7.2**.
2. Open `jensen-huang-the-game/project.godot`.
3. Press **F5**.

## Web export notes

- Export with the **Web** preset (multi-threaded).
- On itch.io, turn on **SharedArrayBuffer support** in the embed options.
- itch.io cuts long downloads off after ~60 s, so the published build splits `index.pck` / `index.wasm` into 4 MB parts that a small loader in `index.html` stitches back together.

## Credits

All asset sources are listed in [CREDITS.md](CREDITS.md).

## Team

AbdulRahman
Umer Farooq
Ibrahim Bin Osman
