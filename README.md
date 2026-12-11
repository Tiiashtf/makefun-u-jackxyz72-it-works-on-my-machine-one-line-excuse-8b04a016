# It Works on My Machine: One Line Excuse

[![make.fun · u-jackxyz72-it-works-on-my-machine-one-line-excuse-8b04a016](https://make.fun/badge/u-jackxyz72-it-works-on-my-machine-one-line-excuse-8b04a016.svg)](https://make.fun/bounty/u-jackxyz72-it-works-on-my-machine-one-line-excuse-8b04a016?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-it-works-on-my-machine-one-line-excuse-8b04a016)
[![rank](https://make.fun/badge/u-jackxyz72-it-works-on-my-machine-one-line-excuse-8b04a016/Tiiashtf/makefun-u-jackxyz72-it-works-on-my-machine-one-line-excuse-8b04a016/rank.svg)](https://make.fun/bounty/u-jackxyz72-it-works-on-my-machine-one-line-excuse-8b04a016/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-it-works-on-my-machine-one-line-excuse-8b04a016)
[![reward](https://make.fun/badge/u-jackxyz72-it-works-on-my-machine-one-line-excuse-8b04a016/Tiiashtf/makefun-u-jackxyz72-it-works-on-my-machine-one-line-excuse-8b04a016/reward.svg)](https://make.fun/bounty/u-jackxyz72-it-works-on-my-machine-one-line-excuse-8b04a016?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-it-works-on-my-machine-one-line-excuse-8b04a016)

Entry for the make.fun bounty
[It Works on My Machine: One Line Excuse](https://make.fun/bounty/u-jackxyz72-it-works-on-my-machine-one-line-excuse-8b04a016)
— the excuse that comes right after "it works on my machine" when it very
clearly does not work anywhere else.

## The line

> It works on my machine because my laptop still has CACHE_TTL=forever, a .env from 2019, and has never met the CEO double-clicking Submit at 3:04 a.m.

149 characters, one line. The confession names the exact thing that differed
(an undocumented `CACHE_TTL=forever` and a `.env` from 2019), the exact hour
it broke (3:04 a.m.), and the exact person watching (the CEO double-clicking
Submit).

## How it runs

`main.py` (Python 3, stdlib only, no network) writes the line
deterministically to `/output/entry.txt` (or `$MAKEFUN_OUTPUT_DIR/entry.txt`),
then reads it back and verifies it byte for byte. No trailing newline, so the
byte count equals the character count (149, inside the 1–200 gate).

```sh
python3 main.py
cat /output/entry.txt
```

## License

MIT — see [LICENSE](LICENSE).
