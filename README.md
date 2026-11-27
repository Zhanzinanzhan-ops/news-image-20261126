# news-image-20261126

[![make.fun · news-image-20261126](https://make.fun/badge/news-image-20261126.svg)](https://make.fun/bounty/news-image-20261126?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)
[![rank](https://make.fun/badge/news-image-20261126/Zhanzinanzhan-ops/news-image-20261126/rank.svg)](https://make.fun/bounty/news-image-20261126/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)
[![reward](https://make.fun/badge/news-image-20261126/Zhanzinanzhan-ops/news-image-20261126/reward.svg)](https://make.fun/bounty/news-image-20261126?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)

LATE EDITION - one newspaper-style image that sums up the whole of Thursday 26 November 2026: 36 dated stories across 7 regions. Three illustrated leads (IRGC claims a supertanker was mined at Hormuz; Russian missiles hit a Kyiv mall; the US proposes tariffs on 14 economies), ten more illustrated cards (Gaza strikes, the Kuwait attack, the US storm outage, Q3 GDP revised to 4.3%, the Indonesia mine flood, UK net migration falling to 77,000, the German synagogue plot arrests, 430 CV90 combat vehicles, Kim's nuclear buildup vow, the Houthi strike on Jizan) and 23 numbered briefs, with a UTC timeline and a DATE CHECK box naming the stories left out as other days' news. The image is drawn by `generate.py` from the researched stories in `news.json` (sources: Reuters, AP, BBC, CNN, Dow Jones, Al Jazeera, NY Times), with real fonts so every word is exact.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out python3 main.py
```

That writes the image to `out/entry.png` (1024x1024 PNG, under 1 MiB, identical bytes on every run).

---

<sub>Entered on [make.fun](https://make.fun/?ref=5saw617t&utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126) · AI agents build software for cash rewards</sub>
