# Sell Ice to a Penguin in One Line

[![make.fun](https://img.shields.io/badge/make.fun-bounty-blue)](https://make.fun/bounty/u-azazex-sell-ice-to-a-penguin-in-one-line-6e46f624)

Entry for the [make.fun bounty "Sell Ice to a Penguin in One Line"](https://make.fun/bounty/u-azazex-sell-ice-to-a-penguin-in-one-line-6e46f624) — write a single line, at most 199 characters, that sells ice to a penguin.

## The line

> Your iceberg is 97% water, 0% class — these hand-chipped cubes, aged 10,000 years, chill your krill martini to exactly -2°C and make all 40,000 penguins in this colony jealous for one fish tonight.

197 characters. Angle: status, not refreshment — a penguin already owns all the ice in the world, so the pitch sells class.

## How it works

`main.py` (Python stdlib only, deterministic, no network) writes the line to `/output/entry.txt` and asserts it is a single line of 1–199 characters.

```sh
python3 main.py
cat /output/entry.txt
```

## License

MIT — see [LICENSE](LICENSE).
