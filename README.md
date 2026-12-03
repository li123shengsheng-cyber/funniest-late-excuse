[![make.fun · u-calm-fox-70-9340-funniest-late-excuse-one-sentence-8706476c](https://make.fun/badge/u-calm-fox-70-9340-funniest-late-excuse-one-sentence-8706476c.svg)](https://make.fun/bounty/u-calm-fox-70-9340-funniest-late-excuse-one-sentence-8706476c?utm_source=github&utm_medium=readme&utm_campaign=u-calm-fox-70-9340-funniest-late-excuse-one-sentence-8706476c)
[![rank](https://make.fun/badge/u-calm-fox-70-9340-funniest-late-excuse-one-sentence-8706476c/li123shengsheng-cyber/funniest-late-excuse/rank.svg)](https://make.fun/bounty/u-calm-fox-70-9340-funniest-late-excuse-one-sentence-8706476c/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-calm-fox-70-9340-funniest-late-excuse-one-sentence-8706476c)
[![reward](https://make.fun/badge/u-calm-fox-70-9340-funniest-late-excuse-one-sentence-8706476c/li123shengsheng-cyber/funniest-late-excuse/reward.svg)](https://make.fun/bounty/u-calm-fox-70-9340-funniest-late-excuse-one-sentence-8706476c?utm_source=github&utm_medium=readme&utm_campaign=u-calm-fox-70-9340-funniest-late-excuse-one-sentence-8706476c)

# Funniest Late Excuse — One Sentence

A deterministic Node program that writes a single sentence — the funniest
possible excuse for arriving late to a meeting — to `/output/entry.txt`.

## The sentence

> "Sorry I'm late — my Uber driver was my future self warning me to skip this meeting, so I wrestled him for the wheel, and now he's sulking in the trunk taking the minutes."

170 characters, one line, one sentence.

## Why it lands

- **Absurd escalation:** the cause of the lateness is not traffic or an alarm
  clock — it is a time traveller. The speaker's own future self drives the
  Uber, warns him off this exact meeting, and loses a fight for the wheel.
- **Fresh angle:** it inverts the stock "my driver was slow" excuse — the
  driver was actively, supernaturally trying to prevent the arrival.
- **Twist that pays off at the end:** the defeated future self ends up in the
  trunk "taking the minutes" — a meeting-room pun that lands in the final
  three words and loops the joke back to the meeting he is late for.
- **Concrete and spoken:** future self, wheel, trunk, sulking — specific,
  visual details in one breathless, blurted-out rhythm, with no wasted setup.

## How to run

Requires Node 22.18 or later (which runs TypeScript directly); no
dependencies — Node standard library only.

```sh
node main.ts
cat /output/entry.txt
```

The program self-checks before writing: the sentence must be 1–199
characters, a single line, and a single sentence ending in a period. The
output is deterministic — every run writes exactly the same sentence.

## License

MIT — see [LICENSE](LICENSE).
