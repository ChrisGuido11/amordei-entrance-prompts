# INSTRUCTIONS FOR GROK — AmorDei Saint Entrance Films

You are generating the entrance films for the saints of AmorDei, a Catholic prayer app. Each film is the saint's entrance: ten seconds that play when his feast arrives. This repo holds everything you need. Read this file once, fully, before starting.

## THE STANDING ORDER — RE-READ THE LAWS AT EVERY SAINT

Every prompt file in `prompts/` opens with a LAWS BLOCK. **Before you generate any saint's plate or film, re-read the laws block at the top of his file, in full, every time, no exceptions.** The laws are printed inside every single prompt precisely so the work never drifts from saint to saint. If anything in a saint's plate or animation prompt ever seems to conflict with the laws block, the laws block wins.

## HOW TO WORK THE LIST

1. Open `LIST.md`. It is in **urgency order**: soonest upcoming feast first, counting from December 2, 2026.
2. Work **strictly top to bottom, ONE saint at a time**. Never batch saints. Never skip ahead. Never start the next saint before the current saint's film is finished and delivered.
3. For the current saint, open his file in `prompts/` and:
   a. Re-read the LAWS BLOCK at the top of the file.
   b. Generate his **PLATE** from the PLATE PROMPT (a still image). Two saints — St. John Damascene and St. Nicholas — already have their plates made; their files say so, and carry the plate prompt anyway so this repo stands alone.
   c. Generate his **FILM** from the ANIMATION PROMPT, as an **image-to-video** generation starting from the plate you just made.
   d. Run the self-check below. If the film fails any line of it, regenerate the film (not the plate) until it passes.
   e. Deliver the finished film. Only then move to the next saint on the list.

## SETTINGS FOR EVERY FILM

- Image-to-video, starting from the generated plate.
- Duration: **10 seconds**.
- Format: **vertical 9:16 (786×1704)**.
- **Silent.** No audio of any kind.
- One continuous generation. Fixed, locked composition: the camera never moves.

## THE RECIPE, IN BRIEF

Every entrance follows the same recipe; each saint's prompt spells out his own version of it.

1. **Darkness first.** The film opens dark. The saint's SIGN stands alone, the only lit thing, BIG in the frame, for a long held beat. This beat is the drama of the film: a technically clean film without it fails.
2. **The sign performs.** Inside the held beat, the sign performs real events in sequence — events from the saint's own story — each landing with consequence, the tension rising. The scene's light grows FROM these events, in steps, never as a smooth dimmer ramp, and never peaks before the saint enters.
3. **The saint is revealed at the peak.** At the moment the sign's light reaches its height, the saint walks in — physically, on his own feet, never fading in, never materializing, never descending from the sky — already in relation to his sign. Every saint has his OWN entrance mechanic, drawn from his story; no two are alike.
4. **The settle stays alive.** After the entrance, the saint and his sign remain alive to the final frame: breathing, a living gaze, the sign's own small motion. A settle that freezes into a photograph fails. The light holds near its peak and never sags.

## SELF-CHECK BEFORE DELIVERING EACH FILM

- [ ] The sign's count is EXACT at every beat (three balls means three, never four, never two), and the sign never doubles.
- [ ] Nothing travels airborne; everything moves low, grounded, supported.
- [ ] The saint's eyes are OPEN in the final frame.
- [ ] The settle is alive at the end — not a frozen photograph.
- [ ] No text, letters or words anywhere in any frame.
- [ ] No mote fields (fields of tiny bright specks) in the dark zones.
- [ ] No rays, no beaming halo; glow only where the saint touches the sign.
- [ ] The light built in steps from the sign's events, not a smooth ramp, and did not peak before the saint entered.
- [ ] Silent, 10 seconds, vertical 9:16.

## FILES

- `LIST.md` — the work order (urgency: soonest feast first).
- `prompts/<saint>.md` — one file per saint: his laws block, plate prompt, and animation prompt.
- `ALL-PROMPTS.md` — the same 167 entries in one document, in feast-date order.

The first two saints on the list, St. John Damascene (Dec 4) and St. Nicholas (Dec 6), were already handed to you in chat on Dec 2, 2026; they are included here so the repo is complete and you can re-read the instructions and laws here.

## Plates already made

Two plates are finished and sit in this repo under `plates/`. Use them as the starting frame for their films instead of generating a plate:

- St. Nicholas: `plates/nicholas-plate-r4-bare.webp`
- St. John Damascene: `plates/damascene-plate-cell-v6.webp`

Every other saint: generate his plate from his plate prompt first, as above.
