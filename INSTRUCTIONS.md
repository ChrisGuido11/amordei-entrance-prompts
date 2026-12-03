# INSTRUCTIONS FOR GROK — AmorDei Saint Entrance Films

You are generating the entrance films for the saints of AmorDei, a Catholic prayer app. Each film is the saint's entrance: ten seconds that play when his feast arrives. Every saint's package is THREE deliverables, built together before you move on: his plate, his entrance film, and his painted medallion. This repo holds everything you need. Read this file once, fully, before starting.

## THE STANDING ORDER — RE-READ THE LAWS AT EVERY SAINT

Every prompt file in `prompts/` opens with a LAWS BLOCK. **Before you generate any saint's plate or film, re-read the laws block at the top of his file, in full, every time, no exceptions.** The laws are printed inside every single prompt precisely so the work never drifts from saint to saint. If anything in a saint's plate or animation prompt ever seems to conflict with the laws block, the laws block wins.

**Read `METHOD.md` before the laws, at the start of every saint.** It is the working order the laws serve: how Sainty builds a film, step by step — the settled painting painted and approved first, then the film animated from that painting and only from that painting. The laws are the rules; `METHOD.md` is the order of work that keeps them, and a film built out of that order has failed before it begins.

**Every generation follows `PROMPT-TEMPLATE.md`.** It is the consolidated four-step prompt structure (research, paint the settled painting, animate the painting, the loop) that Cris ruled perfect on Dec 3, 2026, on Grok Imagine's Nicholas film, and it is kept for all future generations: fill its placeholders from the saint's own record and keep its wording and order exactly as written.

**THE ARC IS THE LAW; THE STAGING IS THE SAINT'S OWN.** The style of this set is defined by THE THREE STANDARDS in `references/` — the early films: Thérèse, Peter, and Francis de Sales. The laws exist to reproduce what those films do; the whole point of the current laws is to go back to that style. Any clause, here or in a prompt, that would forbid the standards' own manner is void; where a prompt's letter and a standard's example disagree, the standard wins and the letter is read in the standard's sense. What is fixed is the arc — darkness first, the sign alone performing, the light stored and released, the saint revealed at the peak, the settle alive. How the arc is staged is the saint's own.

## HOW TO WORK THE LIST

1. Open `LIST.md`. It is in **urgency order**: soonest upcoming feast first, counting from December 2, 2026.
2. Work **strictly top to bottom, ONE saint at a time**. Never batch saints. Never skip ahead. Never start the next saint before the current saint's whole package — plate, film and medallion — is finished and delivered.
3. For the current saint, open his file in `prompts/` and:
   a. Re-read the LAWS BLOCK at the top of the file.
   b. Generate his **PLATE** from the PLATE PROMPT (a still image). Two saints — St. John Damascene and St. Nicholas — already have their plates made; their files say so, and carry the plate prompt anyway so this repo stands alone.
   c. Generate his **FILM** from the ANIMATION PROMPT, as an **image-to-video** generation starting from the plate you just made.
   c2. **Where the generation tool accepts a reference video, load one of THE THREE STANDARDS as the motion and light reference for the film generation — do not generate from text alone.** Load `references/standard-therese-entrance.mp4`, `references/standard-peter-entrance.mp4`, or `references/standard-francis-de-sales-entrance.mp4` — whichever stands closest to this saint's mechanic. Their arc is the standard the words alone have failed to carry: darkness first, the sign alone performing, the eruption at the reveal, the settle alive to the last frame. The reference carries the shape in time; the prompt carries the saint.
   d. Generate his **MEDALLION** from the MEDALLION PROMPT (a square still image). The medallion carries his own emblem at its centre. Generate every medallion WITH the approved medallion examples open in front of you as the visual standard (`references/medallion-example-therese.webp`, `references/medallion-example-anthony.webp`, `references/medallion-example-augustine.webp`) — match their gold, their field, their gems and their finish exactly. The goal is to replicate those medallions 100%: one emblem in gold relief on a hand-painted field, a thick impasto gold ring, painted cabochon gems. If your medallion looks smoother, glossier or more like a product render than the examples, it is wrong — regenerate it. Where his emblem line says the emblem was *created for AmorDei*, it is our own design, not tradition — generate it exactly as described, and never present it as a traditional emblem.
   e. Run the self-check below. If the film fails any line of it, regenerate the film (not the plate) until it passes. If the medallion fails its lines, regenerate the medallion.
   f. Deliver the finished package — plate, film and medallion. Only then move to the next saint on the list.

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
3. **The saint is revealed at the peak.** At the moment the sign's light reaches its height, the saint arrives as his own mechanic names — walking in on his own feet, rising, or revealed through the sign's own light as Thérèse and Peter are — already in relation to his sign, receiving it. He may arrive during the sign's final event, at its climax; he never interrupts the sequence early and never enters after the event is over. Every saint has his OWN entrance mechanic, drawn from his story; no two are alike.
4. **The settle stays alive.** After the entrance, the saint and his sign remain alive to the final frame: breathing, a living gaze, the sign's own small motion. A settle that freezes into a photograph fails. The light holds near its peak and never sags.

## ANTI-SLOP — PART OF THE LAWS, REPRODUCED HERE

These clauses close the laws block inside every saint's prompt; they are reproduced here so they can be checked without opening a prompt file. They carry the same force as the laws themselves.

**ANTI-SLOP — WHAT MAKES A FILM LOOK GENERATED, AND IS BANNED**

16. **PAINTERLY OIL ONLY.** Every frame is an oil painting: matte mineral pigment, visible brushwork, craquelure in the paint, a muted earth palette. Never a 3D render, never a glossy digital illustration, never airbrushed smoothness; stone, cloth and skin are painted, not rendered.
17. **FLAMES ARE REAL AND SMALL.** A lamp or candle flame stays its true size for the whole film: small, warm amber, steady. It never grows into a torch, never flares into a bonfire, never burns blue like a gas jet, never erupts; the light it casts stays as modest as a real flame's.
18. **NO INVENTED GLOW.** No glow creeps along edges, no under-lighting, no neon strips, no smoldering borders, no light effect that is not a named event in the sign. Light changes only at the sign's own events, and only in steps.
19. **HIS GAZE IS CALM, NEVER A STARE.** Through the entrance his gaze rests on his sign or is lowered in prayer; he never addresses the lens, and his face never wears surprise, alarm or a startled, wide-eyed expression. At the settle his eyes may close in prayer, and may open again calmly toward the viewer — gentle, prayerful, a blessing, as Francis de Sales' do. That calm opening is allowed; the startled stare is banned in every frame, the final frame included.
20. **HIS DRESS IS EXACTLY AS WRITTEN.** His clothing is precisely what his entry describes: no added stripes, cords, zippers, bands, pendants or modern details of any kind, and nothing appears on him that his entry did not name.
21. **HE IS REVEALED AT THE PEAK.** The saint enters while the sign's light is still building and arrives as it peaks. He never walks into a room that is already fully lit, and the light never finishes its climb before he comes.
22. **THE SETTLE LIVES IN HIM.** At the settle the life is in the figure: his breath, his gaze, his hand resting where his prompt places it. A settle whose only motion is a flame fails; any flame at the settle stays small and quiet, never the largest moving thing in the frame.
23. **NO GLOBAL RAMP.** The frame's exposure NEVER rises as a whole. The walls, the floor and the air keep the darkness they are given until the sign's own light reaches them; every increase of light in the film is LOCAL — it begins inside the sign itself, at its performance's named steps, and spreads only as far as that light would truly fall. If the bare surroundings brighten together with the sign, the film has failed, however bright the sign becomes.
24. **THE SIGN PERFORMS FIRST; HE ARRIVES AT ITS CLIMAX.** The sign's performance is the film's first event: while it performs, the saint is nowhere in the frame — not a shoulder, not a shadow, not a hem — and the held beat is long enough to store the release. He arrives AT the climax, not after the show is over: he may come during the performance's final event, revealed through its light as it peaks, already in relation to the sign and receiving it — as Peter rises while the keys still blaze above him, and as de Sales is found already holding the heart the dark has built. What stays banned is the early interruption — he never cuts the sign's sequence short — and the late arrival: he never enters a room where the event already happened and the light has finished.
25. **THE HALO IS PAINTED.** Where his prompt gives him a halo, it is painted flat in gold leaf on the picture's own surface: a thin, still disc of the painting itself, plain, with no sparkles and no lights on it. Never a wire, never a metal hoop, never a thin outline ring floating in the air around his head. The halo is paint, not an object.
26. **SKIN IS FLESH, NEVER GILT.** A saint's face and hands are painted living flesh, warm natural skin tones with the blood in them, never gold, bronze or metal, never the material of his sign or his halo. Gold leaf belongs only where his prompt names it — a panel's ground, a halo — and even there it never washes onto his skin: the sign's golden light may fall on him, but it never gilds him. A saint rendered as a gilded statue has failed.

## SELF-CHECK BEFORE DELIVERING EACH SAINT

The film:

- [ ] The sign's count is EXACT at every beat (three balls means three, never four, never two), and the sign never doubles.
- [ ] The sign travels only as its named event (descending, rising from its element, carried, gathering out of light); nothing drifts or hovers uncaused.
- [ ] The saint's eyes are ALIVE at the end — open, or closing and opening in prayer; never a dead, shut face through the whole settle.
- [ ] The settle is alive at the end — not a frozen photograph.
- [ ] No text, letters or words anywhere in any frame.
- [ ] No mote fields (fields of tiny bright specks) in the dark zones; particles only as the sign's own matter, in the lit zones.
- [ ] Light effects only where the sign's events cause them (the climax burst, the sign's own trails, the touch-glow); no decorative rays, no beaming halo.
- [ ] The light built in steps from the sign's events, not a smooth ramp, and did not peak before the saint entered.
- [ ] Silent, 10 seconds, vertical 9:16.
- [ ] Painterly oil in every frame — matte, brushwork, craquelure; no 3D render, no glossy or airbrushed surface.
- [ ] Any flame is small, warm amber and steady — never a torch, never blue, never erupting.
- [ ] The saint's gaze is calm, never a startled stare or lens address during the entrance, and his dress carries nothing his prompt did not name.
- [ ] His face and hands are living flesh — warm natural skin tones with the blood in them, never gold, bronze or metal; the sign's golden light falls on him but never gilds him into a statue.

The medallion:

- [ ] EXACTLY 12 gems in the ring, alternating red and blue, six of each, counted one by one — never two of the same colour side by side.
- [ ] The emblem at the centre is THIS saint's emblem, exactly as his MEDALLION PROMPT describes it.
- [ ] ONE emblem only — no figures, no faces, no scene, no portrait anywhere on the medallion.
- [ ] No inner frame, no framed panel, no picture inside the medallion; the emblem sits directly on the painted field.
- [ ] The ring's gold is IMPASTO — thick, chipped, cracked, worn, every patch different — not smooth, not satiny, not airbrushed.
- [ ] The field is hand-painted and broken up — broken brushwork, uneven colour — not a smooth gradient, not a flat rendered disc.
- [ ] The gems are PAINTED cabochons in chunky raised bezels, each stone lit differently — not glossy glass marbles, not plastic, not carrying identical highlight dots.
- [ ] The relief is crisp — edges and details read sharply — not melted, not waxy, not blurred.
- [ ] No text, letters or words anywhere on the medallion.
- [ ] Painterly oil, matte, visible brushwork — not glossy, not airbrushed.
- [ ] Square, the medallion filling the frame, candlelit on near-darkness — not a centred product render on a soft studio gradient.

## REFERENCES — STUDY THESE FIRST

Before the first saint, study the `references/` folder. Do not just read about the standard — look at it.

- **Watch THE THREE STANDARDS — the early films that define this set's style.** The arc is the law; the staging is the saint's own. The rules in this repo exist to reproduce what these three films do — the goal is to go back to their style — and where any written clause and a standard's example disagree, the standard wins.
  - `references/standard-therese-entrance.mp4` — **Thérèse.** Darkness first, her sign alone in the light performing for a long held beat, the light building from the sign's own events, the saint revealed at the peak out of the light, and a settle that stays alive to the last frame, her eyes closing in prayer. If a take you generate feels quieter than this one, it is wrong — regenerate it.
  - `references/standard-peter-entrance.mp4` — **Peter.** His gold key and his silver key arrive separately on trails of light, cross above the sea, and burst where they join; Peter is revealed at the peak, rising through the sign's light below them, gazing up at the keys; the keys descend into his hands and he receives them, his eyes closing in prayer at the settle. The sign may travel, float in its own light, and burst at its climax — this film is the proof.
  - `references/standard-francis-de-sales-entrance.mp4` — **Francis de Sales.** The heart is BUILT in the dark by real events in sequence — the arrows strike it, the thorn crown wraps it, the cross descends — and he is revealed already holding it; at the settle his eyes close in prayer and open again, calmly, toward the viewer. The sign built by events, the saint revealed through it, the settle alive in his face: that is the manner to return to.
- **Watch the two further exhibits** (`references/exhibit-anthony-of-padua-entrance.mp4`, `references/exhibit-francis-of-assisi-entrance.mp4`). These are approved keepers of the same standard, each with its own mechanic drawn from the saint's story. (The de Sales film also remains in the folder under its exhibit name; it is the same film as the standard.)
- **Look at the medallion examples** (`references/medallion-example-therese.webp`, `references/medallion-example-anthony.webp`, `references/medallion-example-augustine.webp`). These are the app's already-approved painterly medallions. That antique gold ring, those 12 gems alternating red and blue, that emblem in gold relief at the centre, that matte painterly surface — that is the exact medallion standard for every medallion you generate.
- **Read `references/DRAMA-STUDY.md`** for the measured study behind the standard, and `references/FILM-LESSONS.md` for the full lessons log the laws were distilled from.

Re-check these references whenever a take or a medallion feels off. The feeling is the signal; the references are the measure.

## FILES

- `LIST.md` — the work order (urgency: soonest feast first).
- `prompts/<saint>.md` — one file per saint: his laws block, plate prompt, animation prompt, and medallion prompt.
- `ALL-PROMPTS.md` — the same 167 entries in one document, in feast-date order.
- `CREATED-EMBLEMS.md` — the register of emblems created for AmorDei for the saints whose records name no emblem. These designs are fixed: reuse them identically, never redesign them, and never present one as a traditional emblem.
- `references/` — the standard itself, to watch and look at: THE THREE STANDARDS (Thérèse, Peter, Francis de Sales), two further keeper films, the approved medallion examples, the drama study, and the film lessons log.

The first two saints on the list, St. John Damascene (Dec 4) and St. Nicholas (Dec 6), were already handed to you in chat on Dec 2, 2026; they are included here so the repo is complete and you can re-read the instructions and laws here.

## Plates already made

Two plates are finished and sit in this repo under `plates/`. Use them as the starting frame for their films instead of generating a plate:

- St. Nicholas: `plates/nicholas-plate-r4-bare.webp`
- St. John Damascene: `plates/damascene-plate-cell-v6.webp`

Every other saint: generate his plate from his plate prompt first, as above.
