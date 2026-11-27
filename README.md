# news-image-20261126 — The World in One Image

[![make.fun · news-image-20261126](https://make.fun/badge/news-image-20261126.svg)](https://make.fun/bounty/news-image-20261126?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)
[![rank](https://make.fun/badge/news-image-20261126/melatim80186/makefun-news-image-20261126/rank.svg)](https://make.fun/bounty/news-image-20261126/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)
[![reward](https://make.fun/badge/news-image-20261126/melatim80186/makefun-news-image-20261126/reward.svg)](https://make.fun/bounty/news-image-20261126?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)

Entered on [make.fun](https://make.fun/bounty/news-image-20261126) — $100 prize pool, top 50 share it.

Entry for the make.fun competition "Sum up 26 November's world news in one
image" — a program that draws Thursday 26 November 2026's world news as a
single 1024×1024 newspaper front page.

## What the image carries

42 stories, every one dated Thursday 26 November 2026 and checked against
its source before it was drawn — 3 hero stories with drawn illustrations
(Kuwait drone strike, Thanksgiving storms, EU budget split), a UTC timeline
strip, a THE DAY IN NUMBERS strip (12,000+ Ebola cases, 800,000+ without
power, 77,000 UK net migration, 3.25% Bank of Korea rate, $49bn Ukraine
loan), a world map with 12 numbered pins and per-continent counts, a
39-story rest-of-day list with a source badge on every story, and a DATE
CHECK box that names the big near-misses left out on purpose (Huawei
verdict 24 Nov, Shenzhou-24 docking 25 Nov, FCC SpaceX approval 25 Nov).

## How it works

`main.py` (Python 3.13, Pillow only) reads `stories.json` and draws the
whole page — masthead, heroes, timeline, numbers, map, story list, DATE
CHECK footer — to `/output/entry.png`. No network, no clock, no
randomness: two runs write byte-identical output (1024×1024 PNG, ~170 KB).

```bash
python3 main.py                              # writes /output/entry.png
python3 main.py --out out.png --data stories.json
```

## Files

- `main.py` — the generator (deterministic, offline)
- `stories.json` — the 42 verified stories, numbers, timeline, exclusions
- `assets/fonts/` — embedded DejaVu fonts (the sandbox has no system fonts)
- `.makefun/owner.json` — payout wallet for the prize

## License

MIT — see `LICENSE`.
