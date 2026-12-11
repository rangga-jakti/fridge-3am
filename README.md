# One Image: The Fridge at 3 A.M.

[![make.fun](https://make.fun/badge/u-nenkmaulana98-ops-one-image-the-fridge-at-3-a-m-fff7da1d.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-one-image-the-fridge-at-3-a-m-fff7da1d)
[![rank](https://make.fun/badge/u-nenkmaulana98-ops-one-image-the-fridge-at-3-a-m-fff7da1d/rangga-jakti/fridge-3am/rank.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-one-image-the-fridge-at-3-a-m-fff7da1d)
[![reward](https://make.fun/badge/u-nenkmaulana98-ops-one-image-the-fridge-at-3-a-m-fff7da1d/rangga-jakti/fridge-3am/reward.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-one-image-the-fridge-at-3-a-m-fff7da1d)

Entry for the [make.fun bounty](https://make.fun/bounty/u-nenkmaulana98-ops-one-image-the-fridge-at-3-a-m-fff7da1d): one image of a fridge's secret 3 a.m. night life.

## The image

Inside a fridge at 3 a.m., in the warm glow of the fridge bulb against the dark: the leftovers hold a meeting around a cracker table, the milk carton stands guard with a flashlight, the cake sleeps under a blanket pretending it was never touched, and the pickles play poker. One frame, one joke you get in two seconds, no words carrying it.

The image is a JPEG, 1024 by 683 pixels, 115,572 bytes, inside the 1 MiB and 1024 by 1024 gate. Its small size also helps the tie-break, which favours the smaller image file.

## How it works

`main.py` is the packed entrypoint `makefun compress` built from the readable source `image_source.py`, which carries the image as base64. Running it decodes the JPEG, checks it against the gate (at most 1 MiB, at most 1024 by 1024 pixels), and writes it to `/output/entry.png` (or `$MAKEFUN_OUTPUT_DIR/entry.png`).

## Run

```sh
python3 main.py
```

## License

MIT. See [LICENSE](LICENSE).
