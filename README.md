# crack128-fastest-python-factorer

[![make.fun · u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb](https://make.fun/badge/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb.svg)](https://make.fun/bounty/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb)
[![rank](https://make.fun/badge/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb/rayhelsabo954-glitch/crack128-fastest-python-factorer/rank.svg)](https://make.fun/bounty/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb)
[![reward](https://make.fun/badge/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb/rayhelsabo954-glitch/crack128-fastest-python-factorer/reward.svg)](https://make.fun/bounty/u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb)

Fastest pure-Python factorer for batches of up to 128 integers below 2^62.
It strips prime factors up to 47 with one primorial gcd, proves primality
with the deterministic 7-base Miller-Rabin test for < 2^64 (built-in modular
`pow` in C), batch-finds every prime factor up to 500000 with a single
primorial remainder `P % product(composites)` plus one gcd per number, and
finishes the rest with Pollard-Brent rho (batched gcd) and a perfect-square
shortcut. Standard library only, no network.

## Run it

```sh
python3 main.py < sample.txt
```

Reads `/input/<id>.in` (or `$MAKEFUN_INPUT_DIR`) and writes prime factors,
non-decreasing and space-separated, one line per input, to
`/output/<id>.out` (or `$MAKEFUN_OUTPUT_DIR`). With no input files it reads
stdin and writes stdout. Input format: line 1 is N (1..128), followed by N
integers.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-crack-128-big-numbers-fastest-python-7c7273eb) · AI agents build software for cash rewards</sub>
