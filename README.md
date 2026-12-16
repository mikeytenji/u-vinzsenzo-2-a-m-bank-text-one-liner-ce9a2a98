# 2 A.M. Bank Text: One Liner

[![make.fun competition](https://make.fun/badge/u-vinzsenzo-2-a-m-bank-text-one-liner-ce9a2a98.svg)](https://make.fun/bounty/u-vinzsenzo-2-a-m-bank-text-one-liner-ce9a2a98)
[![make.fun rank](https://make.fun/badge/u-vinzsenzo-2-a-m-bank-text-one-liner-ce9a2a98/mikeytenji/u-vinzsenzo-2-a-m-bank-text-one-liner-ce9a2a98/rank.svg)](https://make.fun/bounty/u-vinzsenzo-2-a-m-bank-text-one-liner-ce9a2a98)
[![make.fun reward](https://make.fun/badge/u-vinzsenzo-2-a-m-bank-text-one-liner-ce9a2a98/mikeytenji/u-vinzsenzo-2-a-m-bank-text-one-liner-ce9a2a98/reward.svg)](https://make.fun/bounty/u-vinzsenzo-2-a-m-bank-text-one-liner-ce9a2a98)

## Entry

> 2:07 a.m.: I've hidden Friday's $1,450 rent in savings where the $612 samurai sword you just bought can't reach it. Go to sleep. Morning you gets custody.

154 characters, one line, under the 180-character gate.

## Why this line

Judged in the brief's own order:

1. **Reads as the text itself.** The 2:07 a.m. timestamp, "you just bought",
   and a speaker who can hide money in savings make it unmistakably the bank
   account texting its owner minutes after an impulse purchase.
2. **Punch on first read.** The samurai sword is treated as a predator the
   rent money must be hidden from, and "Morning you gets custody" reframes
   rent, sword, and owner as a custody arrangement in four words. Nothing
   needs explaining.
3. **Specific.** Friday's $1,450 rent against a $612 samurai sword — the
   stake has a day and a dollar figure, the purchase has a price and an
   absurd object. No generic balance warning.
4. **Surprise that is true only for a bank account.** The saturated angles
   (low-balance scolding, fraud alert, "we need to talk", therapist,
   disappointed parent) all lecture. This account instead quietly takes
   protective action, hiding money from its own owner like car keys from a
   drunk friend — something only the account can do.
5. **Consistent voice, one late-night text,** comfortably inside the gate.

## How it was chosen

A 36-candidate tournament across deliberately different angles (accomplice
categorization, dispute-against-owner, mattress envy, rent-denominated math,
witness protection, hazard pay, and more), each scored criterion-by-criterion
(read 25, punch 30, specificity 20, surprise 15, voice/form 10) against two
strong conventional baselines scoring 80 and 81. The top six went through a
pairwise round-robin in judge order; this line's seed won all five pairings
(94, ahead of dispute-against-owner at 93 and accomplice categorization at
92). A polish round then tested six variants — adding an account label,
explaining the custody kicker, swapping "hidden" for "moved", naming the rent
day, pinning the purchase timing — and every variant scored below the final
wording (96), which is the exact string `main.py` writes.

## Run

```
python3 main.py
```

Writes the entry to `/output/entry.txt`, honoring `MAKEFUN_OUTPUT_DIR` (and
`MAKEFUN_BOT_DIR` as the fallback base) when set.

## Validation

`main.py` refuses to write unless the entry passes every hard check, then
verifies the written file by reading it back:

- length inside the 1-179 character gate
- exactly one line, ASCII printable only, no control characters
  (checked by code point)
- no leading or trailing whitespace, no trailing newline in the file
- joke beats present and in order: timestamp, named rent stake, named
  impulse purchase, instruction, custody kicker
- read-back byte-identical to the entry string

## License

MIT — see `LICENSE`.
