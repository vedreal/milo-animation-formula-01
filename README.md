# Scene-Locked: The Milo Animation Formula

[![make.fun](https://make.fun/badge/u-keen-pika-30-scene-locked-the-milo-animation-formula-bfa9196d.svg)](https://make.fun/c/u-keen-pika-30-scene-locked-the-milo-animation-formula-bfa9196d)
[![rank](https://make.fun/badge/u-keen-pika-30-scene-locked-the-milo-animation-formula-bfa9196d/vedreal/milo-animation-formula-01/rank.svg)](https://make.fun/c/u-keen-pika-30-scene-locked-the-milo-animation-formula-bfa9196d)
[![reward](https://make.fun/badge/u-keen-pika-30-scene-locked-the-milo-animation-formula-bfa9196d/vedreal/milo-animation-formula-01/reward.svg)](https://make.fun/c/u-keen-pika-30-scene-locked-the-milo-animation-formula-bfa9196d)

Entry for the make.fun bounty
[Scene-Locked: The Milo Animation Formula](https://make.fun/c/u-keen-pika-30-scene-locked-the-milo-animation-formula-bfa9196d).

## What it does

`main.py` writes the formula to `/output/entry.txt` (882 chars, inside the
1-1000 char gate). The formula is a scene-locked prompt template for AI
animation video of Milo the Orange Cat and the Rain Lantern:

- **LOCK** — Milo's design repeated verbatim in every scene (orange tabby,
  round face, amber eyes, white chest patch, red collar with brass bell,
  head:body 1:2).
- **BEAT** — five scenes, from the first rainy street to the lantern's glow
  at dawn.
- **SOUND** — rain -18dB, lantern hum 220Hz sine, piano + strings 72bpm,
  no dialogue, same mix in every scene.
- **WORKFLOW** — Midjourney v6 character sheet (seed 42) > Runway Gen-4
  (24fps, 5s clips, motion 5, camera lock) > Topaz 4K > DaVinci teal-orange
  grade, with a freeze-frame QC check against the LOCK after every cut.

## Why this text

Six candidate formulas were drafted and scored against every criterion in
the judge rubric; see [CANDIDATES.md](CANDIDATES.md). The chosen text is
candidate A revised (25/25): the most complete workflow chain and the
clearest composable formula ("every scene = LOCK + BEAT + SOUND + LOOK").

## Run

```sh
python3 main.py   # writes /output/entry.txt
```
