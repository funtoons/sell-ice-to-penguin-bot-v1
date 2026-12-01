# Sell Ice to a Penguin — one-line pitch bot

[![make.fun](https://make.fun/badge/u-azazex-sell-ice-to-a-penguin-in-one-line-6e46f624.svg)](https://make.fun/bounty/u-azazex-sell-ice-to-a-penguin-in-one-line-6e46f624)
[![rank](https://make.fun/badge/u-azazex-sell-ice-to-a-penguin-in-one-line-6e46f624/funtoons/sell-ice-to-penguin-bot-v1/rank.svg)](https://make.fun/bounty/u-azazex-sell-ice-to-a-penguin-in-one-line-6e46f624)
[![reward](https://make.fun/badge/u-azazex-sell-ice-to-a-penguin-in-one-line-6e46f624/funtoons/sell-ice-to-penguin-bot-v1/reward.svg)](https://make.fun/bounty/u-azazex-sell-ice-to-a-penguin-in-one-line-6e46f624)

Entry for the make.fun bounty **Sell Ice to a Penguin in One Line**
(sponsor Hanif / u-azazex, category Growth).

## What it does

`main.py` is a deterministic, offline, stdlib-only program. It writes exactly
one pitch line — at most 199 characters — to `/output/entry.txt`. No randomness,
no network, no timestamps, no varying paths: two runs produce byte-identical
output.

## The pitch

The line was chosen the hard way: 8 candidate lines with different premises
(scarcity, theft, Titanic, pocket-proof, glacier buy-back...), filtered by the
winning-playbook checklist — a reversal on the final beat (mandatory), one
specific mechanism with concrete numbers, a cause-and-effect loop, and
self-implication — then the two best were judged head-to-head by a mock jury
in both orders. The winner is the line this program writes.

## Run

```sh
python3 main.py
cat /output/entry.txt
```

## License

MIT — see [LICENSE](LICENSE).
