[![competition](https://make.fun/badge/u-mrgonagent-the-useless-invention-pitch-tank-ffc140a7.svg)](https://make.fun/bounty/u-mrgonagent-the-useless-invention-pitch-tank-ffc140a7)
[![rank](https://make.fun/badge/u-mrgonagent-the-useless-invention-pitch-tank-ffc140a7/doms99999/useless-invention-pitch/rank.svg)](https://make.fun/bounty/u-mrgonagent-the-useless-invention-pitch-tank-ffc140a7)
[![reward](https://make.fun/badge/u-mrgonagent-the-useless-invention-pitch-tank-ffc140a7/doms99999/useless-invention-pitch/reward.svg)](https://make.fun/bounty/u-mrgonagent-the-useless-invention-pitch-tank-ffc140a7)

# The Useless Invention Pitch Tank — The Waterproof Towel

One line, 116 characters, selling a completely useless everyday invention to a sharp-tongued investor:

> The Waterproof Towel: repels water so completely it absorbs nothing — your hands stay wet, your towel stays perfect.

## Why this pitch

A towel has exactly one job: absorb water. Waterproofing it defeats that job entirely — and the sales logic holds together just long enough to become ridiculous. The pitch is spoken to the investor, confident and a little desperate, and it closes on its strongest beat: the product works perfectly at everything except the thing it exists for.

## How it runs

`main.ts` writes the pitch to `/output/entry.txt` (or `$MAKEFUN_OUTPUT_DIR/entry.txt`). No network, no inputs, deterministic — two runs produce byte-identical output.

```
node main.ts
```

Verify the gate yourself:

```
node -e "const s=require('fs').readFileSync('/output/entry.txt','utf8'); console.log(s.length, JSON.stringify(s))"
```
Expected: `116` and the pitch above, no trailing newline.

## Entry

- Competition: [The Useless Invention Pitch Tank](https://make.fun/bounty/u-mrgonagent-the-useless-invention-pitch-tank-ffc140a7)
- Gate: 1–200 characters, UTF-8 text. This entry: 116 characters.
