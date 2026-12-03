# DRAMA STUDY — Thérèse vs Nicholas r3 vs Damascene r2 (Dec 2, 2026)

Cris's order: "Study all three side by side first, then rebuild both." No generations were spent on this study. Every claim below is tied to a frame, a curve, or a count measured on the shipped/staged files themselves:

- **Thérèse (the standard):** `ship-therese-remake/intro.mp4` (225f, 7.5s, md5 6802fb70…) + her loop (236f).
- **Nicholas round 3 keeper (rejected on drama):** `nicholas-work/staged-v3/` intro 299f/9.97s, loop 270f.
- **Damascene round 2 keeper (rejected: "forced," "little flames," "not dramatic"):** `damascene-work/staged-v2/` intro 256f/8.53s, loop 270f.

Contact sheet: `~/workspace/home-prototype/drama-study-contact-20261202.png` (sign alone / the peak / the loop / what actually moves in the loop, side by side).

---

## 1. The light arc: hers is a two-act structure; theirs are ramps and a sag

Per-frame mean luminance, 30fps (full curves measured; key points quoted):

**Thérèse.** Pure black f0–f5. Slow build to a plateau of 37–40 by f105 (3.5s). The sign stands alone on that plateau f105–f148. Then the film's one violent event: **+36.7 luminance points in 25 frames (0.83s), f149–f175**, peaking at 76.9. The surge is *golden*: frame warmth (R−B) jumps from +29 to +66 across the same frames. She is revealed at the peak (f172–f195) and the settle eases to ~57–59. Peak/settle ratio 1.31. Her sign is alone on screen for **73%** of the film (f6→f172 of 225).

**Nicholas r3.** A single gentle ramp. The frame **never exceeds mean 24.9 in the entire film** — his brightest moment is one third of hers. His steepest 25-frame rise anywhere is **+9.4**, and it happens at f30, during the waking, not at his entrance. The "peak" (f196, 24.9) is a ratio of only 1.13 over his settle, and the light then **dips to 20.0 at f225 while he gathers** — the film gets darker during the very act the light should crown. Sign alone: 33%.

**Damascene r2.** The arc runs backwards. The dawn build is front-loaded: plateau 30.0–30.4 is reached by **f75 (2.5s)** — and from there the mean falls monotonically for the remaining six seconds, 30.4 → 26.2. **The light peaks before he enters (~f120) and is dying throughout his entrance and his settle.** His steepest rise (+14.8 at f43) is the dawn arriving in an empty room; at the moment he steps out of the doorway there is no event left to announce him.

**Where the tension is lost, exactly:** drama in her film is a *stored* brightness gap — a long plateau held well below a sudden peak, released in under a second, in gold. Nicholas never stores a gap (max 24.9, ratio 1.13). Damascene spends his gap in the first 2.5 seconds on an empty room and settles in a sag.

## 2. Her held beat is alive; theirs are still photographs with a dimmer moving

Motion inside the sign's own zone during the "sign alone" beat (MAD between frames 1.0s apart):

- Thérèse, wreath zone, f105→f135: **MAD 20.1** (f135→f148: 16.5). Petals are still streaming in, the glow pulses — the sign is *doing* something while it waits.
- Damascene, panel zone, f90→f120: **MAD 2.15**. The icon hangs motionless; only the light creeps.
- Nicholas, sill zone, f90→f120: **MAD 3.08**, decaying to 1.49 by f120→f150. Three still balls and a slowly brightening glow.

A held beat only holds if the sign itself carries motion. A frozen object plus rising light reads as a slideshow fade, which is what both new films' first movements are.

## 3. Scale: her sign fills the frame; theirs are small objects in wide dark rooms

At phone size (see the contact sheet): Thérèse's wreath spans nearly the full frame width and her settle is a medium close-up, face large, settle mean luminance ~57. Nicholas's three balls occupy a few percent of the frame on a sill in a wide shot (settle mean ~22); at his "peak" (f196) he stands *beside* the sill, head bowed over the balls — the announcement frame is a bowed head at the frame's edge, not a reveal. Damascene's panel hangs small on a far wall, the saint a dark figure at the frame's right edge (settle mean ~26); roughly 40% of his frame is empty stone wall and floor. Drama scales with the sign's share of the frame; both new films staged *rooms*, she staged *the sign*.

## 4. Motion inventory

**Thérèse, intro:** sign-born motion throughout (petals streaming, wreath assembling, ribbon drifting), then a sourced light event (the sunburst erupts *from the wreath's heart*, f168: visible rays with a centre), then the figure's reveal, then an eased settle. Camera still. **Loop:** a living generated video — regional MAD (f60→f120) of 12–40 across the subject zone (face, hands, wreath, glow), 1.7–3.6 at the edges; the whole subject breathes; loop mean ~55 with a 3.8-point range. Petals at the edges drift slowly.

**Nicholas, intro:** glow creep on a still life; a figure who waits at the edge (a staging beat, genuinely his), a walk, a gather — all under a light that ramps gently and dips mid-gather. **Loop:** composite freeze. Frame-to-frame MAD across the whole loop averages **0.10**; the busiest grid cell is 0.47. The loop is, measurably, a still photograph. The only motion present is the added mote field (below).

**Damascene, intro:** dawn light creep on a still room; the figure emerges from a doorway he is already standing in at f105 (easy to miss — he is a dark shape at the edge from early on), crosses, settles. **Loop:** composite freeze + shaft breathing + motes. Regional MAD (f60→f120): 0.93–2.01 in the shaft/room columns — and **exactly 0.00 in the entire left column and the bottom rows**. The environment layer's mask is a rectangle, and its border is measurable to the pixel.

## 5. The particles: why Damascene's motes read as "little flames coming from the sky"

The loop's added motes (~130 by the build recipe) measured on loop f60 at native resolution:

- **They exist where no light is.** 210 distinct bright specks sit in zones whose local background luminance is under 25 — over the black doorway, the unlit floor, the saint's dark robe. Real dust is only visible *inside* light. A bright point in darkness reads as self-luminous, and a self-luminous warm point is an ember.
- **Shape and size:** median speck ≈7px native ≈ **3.5px at phone width** — small, hard, round points. Dust in a shaft reads soft and low-contrast; a hard round dot is the shape of a spark.
- **Colour:** warm amber-white (speck mean RGB ≈ 108/85/61, R−B +47, cores near-white) at extreme local contrast against near-black stone.
- **Behaviour:** in the shaft crop, ~29% of tracked specks change position per 0.5s, with a **downward bias (17% down vs 12% up)**, and the rest appear/vanish in place (the one-cycle turnover). Fade in, fall a little, vanish: that is the life cycle of a spark, not of dust.
- **Distribution:** uniform density across the whole masked rectangle, ignoring the scene's light geography — as many over the black doorway as inside the shaft. The eye reads a uniform field as an *overlay*, not as air.

All five together are why Cris saw little flames falling from the sky. He was precise.

**Thérèse's particles are a different species:** rose petals — median blob 16px, p90 194px native; pink (R−B +69 with real chroma); irregular, soft-edged; *born from the wreath itself* and drifting at its edges; plus a fine golden sparkle that hugs the lit subject. Only 44 bright specks sit in her dark zones, mostly petal edges. Her particles are (a) large, (b) coloured like her sign, (c) sourced from her sign, (d) sparse.

**Nicholas's loop has the same disease, milder only because dimmer:** the same full-frame added field (147 dark-zone specks), scattered even across the pitch-black right half of his frame where no light pool exists. Because his loop is otherwise perfectly frozen (MAD 0.10), the faint sparkle is the *only* motion — a still photograph with glitter on it.

## 6. What "forced" is made of (Damascene, with Nicholas sharing two of the four)

The amplified difference between loop f0 and f90 (contact sheet, bottom row) shows it in one image: **in Damascene's loop the only moving thing in the entire frame is the dot field.** The saint is a pure black silhouette — frozen to the pixel for nine seconds — while a rectangle of twinkling embers performs around him. Four components:

1. **A statue in a living room.** The figure carries zero motion (composite freeze) while the environment animates. Her loop's figure carries the *most* motion in the frame.
2. **A rectangular mask with hard borders.** Motion is exactly 0.00 outside the shaft box. Real air does not have corners.
3. **Light that moves without a source.** The shaft "breathes" on a cycle although nothing in the scene changes — no flame, no cloud, a static window. Light moving because the timeline says so reads as an effect, not as weather.
4. **The intro's backwards dawn** (§1): the light event happens to an empty room and decays under the entrance, so even the intro's motion argues against its own drama.

Nicholas shares 1 and 3 in weaker form (his loop is frozen + sparkle; his intro light at least rises, but dips during the gather).

## 7. Grade and register

Both new films settle a full exposure class below hers (settle means ~22 and ~26 vs her ~57) and in wide architectural compositions. Nothing in the laws requires the settle to be dim and distant — hers is bright, close, and warm (settle warmth +48 to +66 vs Nicholas +24, Damascene +19). The painterly register itself is fine in all three; what differs at phone size is *presence*: her face and sign are large and lit; theirs are small and in the dark.

---

# REBUILD SPEC A — ST. JOHN DAMASCENE (governs the rebuild)

Mechanic unchanged and settled: the icon already hanging in his cell at Mar Saba, standing-before, no take-down, NO silver hand, plate v2 (plain peg mount). What changes is composition, arc, and loop construction.

**Composition (the fix for §3).** Reframe tighter on the panel-and-saint group before generating: at the settle, panel + saint occupy the central ~70% of frame width; the saint's head ≥ 11% of frame height; empty wall/floor cut to ≤25% of the frame. The panel must read at 390px the way the wreath reads.

**Beat and light targets (10s master, 30fps; verify on the take's own luminance curve before any eye review):**
- Black open 0–0.4s (mean < 2).
- Dawn build 0.4–2.6s, rising to a plateau of mean 30–33.
- Icon alone 2.6–5.2s (≥26% of the film) with the plateau still *rising* at ≥ +0.4 lum/s. A plateau that sags during the held beat fails the take outright.
- **The surge, 5.2–6.2s: a sourced event** — first direct sun through the slit window strengthening onto the panel: mean +≥40% within ≤1.0s. Prompt the cause (sun clearing the ridge, the ray arriving), not the brightness.
- Entrance 5.6–7.4s, overlapping the surge's tail: he steps from the doorway *into* the strengthened light, turning frontal as he comes (round 2's portrait-convention wording stands).
- Settle 7.4–10s: light eases ≤15% from peak and ends **no lower than the held-beat plateau**. Any take whose curve peaks before f150, or decays >15% across the settle, is rejected on the curve without a review file (the round-2 failure, mechanised).

**Loop construction (the fix for §§5–6).**
- **No synthetic mote field. None.** No added particles of any kind.
- **No rectangular shaft-breathing overlay.** The loop's permitted motion, in order of preference: (a) the cell's lamp — light it honestly in the loop's base frame and animate only the flame's own glow, localised to the lamp and the wall beside it (radius ≤15% of frame width); or (b) if the lamp cannot be lit honestly, one slow shaft brightening of ±4–5%, one cycle per loop, masked to the shaft's *actual diagonal polygon traced from the plate*, feathered ≥40px. A mask whose border can be found by a diff grid fails.
- Figure and panel frozen (the law stands); the wrap must be seamless by construction.
- **Audit gates on the built loop:** diff-x6 sheet (f0 vs f90) must show motion only inside the shaft polygon / lamp zone, figure silhouette clean, no dot field anywhere; dark-zone speck count (bg <25, excess >28) on loop f60 must be **< 60** (round 2 measured 210); regional MAD grid must show no 0.00-bordered rectangle.

**Medallion:** round 2's verified medallion (6 red + 6 blue, strict alternation) stands; do not repaint.

# REBUILD SPEC B — ST. NICHOLAS (applies if round 4 misses; round 4 already carries the gift's-arrival opening and the mote-free loop)

Round 4's staging is the right answer to §1–§2 (a moving sign: the gold arriving one ball at a time). If it misses, it misses against these numbers, which the next round inherits:

- **Beat targets:** darkness 0–0.5s; the three arrivals spaced ≥1.2s apart so each registers as its own event; sign-first span (first glint → his first appearance) **≥45% of the intro** (round 3: 33%; her 73% is the aspiration, 45% the floor).
- **The surge belongs to the third ball:** within 1.0s of the third ball's rest, mean +≥50% and warmth +≥8 (R−B) in the same window — her surge is a *golden* event (+36.7 lum, +37 warmth), not a neutral brightening.
- **He is revealed by the surge:** first fully-lit frame within 0.5s of the surge peak; by the settle he is frontal, head lifted to the viewer. Round 3's peak frame (bowed over the sill at the frame's edge) is the named anti-pattern.
- **No sag:** the light may not dip below the pre-surge plateau at any point during approach and gather (round 3 dipped 24.7 → 20.0 at f225, mid-gather — visible, and fatal to the arc). Settle ends ≥ (surge peak −15%).
- **Composition:** at the settle, Nicholas + the held sign ≥55% of frame width; the three-ball cluster at his breast ≥16% of frame width so the sign reads at 390px.
- **Loop:** as round 4 — no mote field; motion only from the sill glow's own light pool breathing (±4–5%, one cycle, masked to the pool, feathered). If a particle is ever proposed again for any saint, it must be *sign-born* (gold dust off the balls, inside their light pool only) and pass the dark-zone test (<60).
- **Curve gate before eye gate**, same as Spec A: peak position, surge slope, and settle decay printed with every take; a take that fails the curve is not rendered into a review file.

---

## Standing rules this study adds (also appended to FILM-LESSONS.md)

1. **Drama is a stored gap, released.** A plateau held well below a sudden, sourced, golden surge. Measure it: peak/settle ≥ ~1.3 and a 25-frame rise of the +35 class. A ramp is not an arc.
2. **Light never peaks before the entrance, and never sags across the settle (>15% decay = reject on the curve, before any eye review).**
3. **A held beat must be alive in the sign itself** (sign-zone MAD of the 15–20 class across 1s). A still object plus a dimmer is a slideshow.
4. **The sign must be big.** Drama scales with the sign's share of the frame; stage the sign, not the room.
5. **Added motes are banned.** Particles may exist only if they are sign-born, coloured like the sign, confined to lit zones, and pass the dark-zone test (bright specks over bg <25: hers 44, Damascene's 210). Warm hard dots in darkness read as falling embers, always.
6. **A loop's motion must follow the scene's light geography.** A rectangular mask leaves measurable 0.00 borders and reads as forced; mask to the light's real shape, feathered, or do not move it.
7. **The composite-freeze loop has a named cost:** the figure is a statue while the room performs. Mitigate by keeping loop motion sourced and local (a flame, the shaft's air) at low amplitude — never by adding weather.
