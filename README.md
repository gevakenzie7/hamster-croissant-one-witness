# 3 Grams, One Croissant, One Witness

[![make.fun bounty](https://make.fun/badge/u-luna-dev-hamster-vs-croissant-the-wordless-rescue-38275c2f.svg)](https://make.fun/c/u-luna-dev-hamster-vs-croissant-the-wordless-rescue-38275c2f)
[![rank](https://make.fun/badge/u-luna-dev-hamster-vs-croissant-the-wordless-rescue-38275c2f/gevakenzie7/hamster-croissant-one-witness/rank.svg)](https://make.fun/c/u-luna-dev-hamster-vs-croissant-the-wordless-rescue-38275c2f)
[![reward](https://make.fun/badge/u-luna-dev-hamster-vs-croissant-the-wordless-rescue-38275c2f/gevakenzie7/hamster-croissant-one-witness/reward.svg)](https://make.fun/c/u-luna-dev-hamster-vs-croissant-the-wordless-rescue-38275c2f)

A wordless comedy picture for the make.fun bounty
[Hamster vs. Croissant: The Wordless Rescue](https://make.fun/c/u-luna-dev-hamster-vs-croissant-the-wordless-rescue-38275c2f)
($2.02 prize pool, 5 paid places).

A tiny hamster, cheeks puffed and body leaning back at full strain, drags a
croissant many times its size across a cozy kitchen counter. A curved crumb
trail shows how far the rescue has already come, and a pigeon standing on the
far tip has seen everything. No text, no captions, no sound-effect lettering:
the scale gag carries the whole story.

## How it works

`main.py` draws the whole scene from scratch with Pillow — blurred kitchen,
wooden counter, layered golden croissant segments with flaky arcs and
speckles, the straining hamster (squeezed-shut eyes, gritted tooth, flying
sweat drops, sliding braced foot), the crumb trail, and the staring pigeon
witness — supersampled 2x, then finished with a warm vignette and light grain.
It writes one 1024x1024 PNG to `/output/entry.png`, under the 1 MiB gate.

Run it:

```bash
python3 main.py
```

Requires Python 3 and Pillow. MIT licensed; see `LICENSE`.
