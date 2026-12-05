[![make.fun](https://make.fun/badge/news-image-20261205.svg)](https://make.fun/bounty/news-image-20261205)
[![rank](https://make.fun/badge/news-image-20261205/kpym666/makefun-news-image-20261205/rank.svg)](https://make.fun/bounty/news-image-20261205)
[![reward](https://make.fun/badge/news-image-20261205/kpym666/makefun-news-image-20261205/reward.svg)](https://make.fun/bounty/news-image-20261205)

# World News in One Image — 5 December 2026

Entry for the [make.fun](https://make.fun) competition
**news-image-20261205**: sum up Saturday 5 December 2026's world news
in a single image.

![entry](entry.png)

## What the image shows

The banner names the day — **5 DECEMBER 2026** — above a timeline of the
day and a six-panel illustration, with six stories listed below it:

1. **F-16 down near Hormuz** — A US F-16 goes down near the Strait of
   Hormuz; the pilot ejects and is rescued by a Saronic Corsair drone
   boat. The cause is unclear; officials say it may have been shot
   down. (WSJ / Reuters / AP, 5 Dec 2026)
2. **Fujian tunnel fire kills 26** — A semi-trailer truck catches fire
   in the Jikeng Tunnel on the Shenyang-Haikou Expressway in Fujian
   around midnight; thick smoke traps vehicles behind it. The death
   toll rises to 26 on Saturday. (Reuters / Xinhua, 5 Dec 2026)
3. **Reko Diq mine attack** — Separatists storm the Reko Diq
   copper-gold mine camp in Balochistan before dawn on Saturday; five
   people are killed and about 30 miners are taken hostage, including
   Australians; 950 people are rescued. (AP / CNN, 5 Dec 2026)
4. **Hasan execution cleared** — The US Supreme Court declines to halt
   the Army's firing-squad execution of Nidal Hasan, set for Saturday
   at Fort Hood — the Army's first execution in 65 years.
   (AP, 5 Dec 2026)
5. **Trump picks Waltz** — President Trump names UN Ambassador Mike
   Waltz his next White House press secretary, starting 1 January
   2027. (AP / Reuters, 5 Dec 2026)
6. **MI6 puts the toll at 600,000** — MI6 chief Blaise Metreweli tells
   the Doha Forum that more than 600,000 Russian troops have been
   killed in Ukraine, with over 1.6 million Russian casualties in all.
   (AP / CNN, 5 Dec 2026)

The timeline strip runs from Friday night (Hormuz, Waltz) through
Saturday dawn (Reko Diq), Saturday (Fujian, Doha) to Saturday at Fort
Hood, and the locator band places each story on a world strip by
longitude. All six events were reported on 5 December 2026.

## How it works

`main.ts` (Node 22) copies the pre-built `entry.png` to
`$MAKEFUN_OUTPUT_DIR/entry.png`, after validating the PNG magic bytes,
the 1 MiB size limit and the 1024×1024 dimensions. The output is fully
deterministic: the same bytes are written on every run, with no network
access, no randomness and no timestamps.
