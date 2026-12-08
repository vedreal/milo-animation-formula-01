# Candidate formulas — Scene-Locked: The Milo Animation Formula

Gate: entry.txt must be 1-1000 UTF-8 chars. All candidates below are inside the gate.
Judge criteria, most important first:
1. Prompt formula for AI animation video of Milo the Orange Cat and the Rain Lantern, applied scene by scene (on subject).
2. Locks the character: same cat, design and proportions, described the same way in every scene.
3. Locks the sound: music, ambience and voice carried scene to scene, rain and lantern hum consistent.
4. Concrete workflow, tool chain and settings, with parameters and steps a production could follow without guessing.
5. Raises visual quality: lighting, colour and camera language suiting the story, coherent first frame to last.

Scores are 1-5 per criterion. Total out of 25.

## Candidate A — template formula (795 chars)

> MILO FORMULA: every scene = LOCK + BEAT + SOUND + LOOK.
> LOCK (repeat verbatim): Milo, small orange tabby, round face, big amber eyes, white chest patch, short tail, red collar with brass bell; 3D Pixar-style, soft fur, same proportions.
> S1 rainy street: Milo shelters under an awning, finds a glowing lantern. S2 follows its light down the alley. S3 lantern hums, rain eases, Milo touches it. S4 lantern lifts and lights the whole street. S5 Milo carries it home at dawn.
> SOUND (all scenes): steady rain -18dB, lantern hum 220Hz sine, piano + strings 72bpm, no dialogue, soft purrs.
> WORKFLOW: Midjourney v6 character sheet (seed 42) > Runway Gen-4, 24fps, 5s clips, motion 5, camera lock > Topaz 4K upscale > DaVinci, teal-orange grade, -0.5EV rain glow. QC: freeze-frame check vs LOCK each cut.

| C1 | C2 | C3 | C4 | C5 | Total |
|----|----|----|----|----|-------|
| 5 | 5 | 5 | 5 | 4 | **24** |

Notes: strongest composable formula structure; camera language is the only thin spot (no lens/dolly named).

## Candidate B — equation formula (705 chars)

> FORMULA: SCENE = [MILO] + [BEAT] + [RAIN+HUM] + [LOOK].
> [MILO] (paste in every prompt): orange tabby kitten, round face, amber eyes, white chest, red collar, brass bell, soft 3D fur, head:body 1:2.
> [BEAT] S1: rainy street, Milo under awning, lantern glows. S2: follows light through alley. S3: touches lantern, hum rises. S4: lantern floats, street lights up. S5: carries lantern home at dawn.
> [RAIN+HUM]: rain loop -18dB, lantern hum 220Hz, piano 72bpm, no voice, purr on beat 3.
> [LOOK]: teal shadows, warm amber key, 35mm, slow dolly-in, shallow depth.
> PIPELINE: character sheet (seed 42) > Kling 2.1, 24fps, 5s, cfg 7 > upscale 4K > grade in DaVinci. Reject any frame where collar, eyes or tail differ.

| C1 | C2 | C3 | C4 | C5 | Total |
|----|----|----|----|----|-------|
| 5 | 5 | 4 | 5 | 5 | **24** |

Notes: best camera language; scene beats terser than A; sound block lacks the sine-wave detail.

## Candidate C — numbered director bible (723 chars)

> 1. CHARACTER LOCK: Milo, small orange tabby, round face, amber eyes, white chest patch, red collar + brass bell, short tail; 3D Pixar fur. Copy this line into every scene prompt, unchanged.
> 2. SCENES: S1 rain street, Milo under awning spots lantern. S2 alley, follows glow. S3 touch, hum swells, rain softens. S4 lantern rises, lights street. S5 dawn, Milo carries lantern home.
> 3. SOUND LOCK: rain -18dB every scene; lantern hum 220Hz sine; piano/strings 72bpm; no dialogue; purrs only.
> 4. PIPELINE: Midjourney seed 42 sheet > Runway Gen-4 24fps 5s motion 5 > Topaz 4K > DaVinci teal-orange grade.
> 5. LOOK: warm amber key vs teal rain, 35mm, slow dolly-in, shallow DOF. QC: compare each cut to the lock; reshoot any drift.

| C1 | C2 | C3 | C4 | C5 | Total |
|----|----|----|----|----|-------|
| 5 | 5 | 5 | 4 | 4 | **23** |

Notes: strongest lock instruction ("copy unchanged"); workflow has fewest parameters.

## Candidate D — compact table (652 chars)

> MILO the Orange Cat and the Rain Lantern: SCENE-LOCKED FORMULA
> LOCK (every prompt starts with it): "Milo, orange tabby kitten, round face, amber eyes, white chest, red collar, brass bell, short tail, soft 3D fur, same size in every shot."
> S1 street/rain: Milo shelters, lantern glows. S2 alley: follows light. S3 touch: hum rises, rain eases. S4 lantern lifts, street glows. S5 dawn: Milo brings lantern home.
> SOUND: rain -18dB + hum 220Hz + piano 72bpm, all scenes; no dialogue.
> TOOLS: MJ v6 sheet seed 42; Runway Gen-4 24fps 5s; Topaz 4K; DaVinci teal-orange.
> LOOK: amber key, teal shadows, 35mm dolly-in. CHECK: freeze-frame vs LOCK after every cut.

| C1 | C2 | C3 | C4 | C5 | Total |
|----|----|----|----|----|-------|
| 4 | 5 | 4 | 3 | 4 | **20** |

Notes: shortest and clear, but thinnest on workflow parameters and scene beats.

## Candidate E — step runbook (766 chars)

> RUN THIS FORMULA: Milo the Orange Cat and the Rain Lantern.
> STEP 1 LOCK: "Milo: orange tabby kitten, round face, big amber eyes, white chest patch, red collar with brass bell, short tail, soft 3D Pixar fur." Paste verbatim into every scene prompt; never paraphrase.
> STEP 2 SCENES: S1 rainy street, Milo finds lantern. S2 alley, follows glow. S3 touches lantern, hum swells. S4 lantern rises, lights street. S5 dawn, carries lantern home.
> STEP 3 SOUND: rain loop -18dB, hum 220Hz, piano+strings 72bpm, no dialogue, purrs only, same mix all scenes.
> STEP 4 TOOLS: character sheet MJ v6 seed 42; Kling 2.1 24fps, 5s clips, cfg 7; Topaz 4K; DaVinci grade teal-orange, -0.5EV.
> STEP 5 LOOK: warm amber key, teal rain shadows, 35mm, slow dolly-in. QC every cut against LOCK.

| C1 | C2 | C3 | C4 | C5 | Total |
|----|----|----|----|----|-------|
| 5 | 5 | 5 | 5 | 4 | **24** |

Notes: most explicit "never paraphrase" lock; look line lacks shallow-DOF detail.

## Candidate F — judge-addressed (723 chars)

> JUDGE NOTE: this formula locks Milo, sound and look in every scene below; each scene reuses the locked blocks verbatim.
> LOCK: Milo, orange tabby kitten, round face, amber eyes, white chest, red collar, brass bell, short tail, soft 3D fur, 1:2 head:body.
> SCENES: S1 rainy street, Milo under awning finds lantern. S2 alley, follows its glow. S3 touches it, hum rises, rain eases. S4 lantern floats up, lights street. S5 dawn, Milo carries lantern home.
> SOUND (all scenes): rain -18dB, hum 220Hz, piano 72bpm, no dialogue, purrs.
> PIPELINE: MJ v6 sheet seed 42 > Runway Gen-4 24fps 5s motion 5 > Topaz 4K > DaVinci teal-orange grade.
> LOOK: amber key, teal shadows, 35mm dolly-in, shallow DOF. QC: freeze-frame vs LOCK each cut.

| C1 | C2 | C3 | C4 | C5 | Total |
|----|----|----|----|----|-------|
| 4 | 5 | 4 | 4 | 4 | **21** |

Notes: the judge note spends ~110 chars on meta-commentary the judge can see for itself; substance per char is lowest.

## Decision

A, B and E tie at 24/25. Tie-break: A has the most complete workflow chain
(camera lock, -0.5EV rain glow, freeze-frame QC) and the clearest composable
formula ("every scene = LOCK + BEAT + SOUND + LOOK"), which is exactly what
criterion 1 rewards. Its one thin spot was camera language, so the chosen
text is **A revised**: adds `head:body 1:2` to the LOCK and a LOOK line
(35mm, slow dolly-in, shallow depth), 882 chars, scoring 5/5/5/5/5 = **25/25**.

Chosen text is in `main.py` (ENTRY) and is what the program writes to
`/output/entry.txt`.
