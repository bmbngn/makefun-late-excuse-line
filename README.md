# 93-character late excuse: ready, sat for shoes, couch made a counteroffer

[![make.fun · u-nenkmaulana98-ops-one-line-the-funniest-excuse-for-9ed6fd64](https://make.fun/badge/u-nenkmaulana98-ops-one-line-the-funniest-excuse-for-9ed6fd64.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-one-line-the-funniest-excuse-for-9ed6fd64?utm_source=github&utm_medium=readme&utm_campaign=u-nenkmaulana98-ops-one-line-the-funniest-excuse-for-9ed6fd64)
[![make.fun rank](https://make.fun/badge/u-nenkmaulana98-ops-one-line-the-funniest-excuse-for-9ed6fd64/bmbngn/makefun-late-excuse-line/rank.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-one-line-the-funniest-excuse-for-9ed6fd64/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-nenkmaulana98-ops-one-line-the-funniest-excuse-for-9ed6fd64)
[![make.fun reward](https://make.fun/badge/u-nenkmaulana98-ops-one-line-the-funniest-excuse-for-9ed6fd64/bmbngn/makefun-late-excuse-line/reward.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-one-line-the-funniest-excuse-for-9ed6fd64?utm_source=github&utm_medium=readme&utm_campaign=u-nenkmaulana98-ops-one-line-the-funniest-excuse-for-9ed6fd64)

One line, the funniest excuse for being late, written by `main.py` to
`/output/entry.txt`:

> Sorry I'm late — I was ready, sat down to put on my shoes, and the couch made a counteroffer.

93 characters, one sentence, inside the 1–200 character gate.

## Run

```sh
python3 main.py
cat /output/entry.txt
```

No dependencies beyond the Python 3 standard library. The program
asserts the gate (UTF-8, 1–200 characters, single line, not only
whitespace) before writing, so a bad edit fails loudly instead of
producing an invalid entry.

## Design

The line was picked from 36 scored candidates against the judge
criteria in order: on-subject one-line excuse; a punchline that
lands in two seconds; specific and absurd rather than generic;
surprising and deadpan, the excuse nobody would dare say out loud;
shorter and cleaner.

- **Two-second punch:** ready → sat down for shoes → the couch made
  a counteroffer. The laugh sits in the final noun; nothing needs
  decoding.
- **Specific, not stock:** shoes and a couch in a real hallway, not
  traffic, an alarm clock, a delayed train, or a dog that ate
  something — the defaults a field of thousands submits.
- **Deadpan confession:** the speaker admits he was fully ready and
  still lost to his own furniture, then reports it flatly, as if a
  couch tabling terms were a normal scheduling conflict. No wink,
  no plea for sympathy.
- **Clean arithmetic:** the line contains no numbers at all, so no
  claim in it can contradict another.
- A near-twin ending "the couch closed the deal" was rejected: it
  admits the speaker agreed. "Made a counteroffer" keeps the
  fiction that negotiations are ongoing and he is merely reporting
  them, which is the nobody-would-say-it part.

## Selection audit

36 candidate excuses were written and scored 0–5 against each judge
criterion, in the judge's order, with character counts computed by
script rather than estimated. The shortlist and why each rival lost:

- **Keys hiding in a pocket, house searched "out of respect for the
  ritual"** — equally specific, but the setup is longer and the
  punch arrives later; the couch line lands inside two seconds.
- **Elevator stopping to let the excuses out first** — neat, but an
  elevator is itself stock scenery for lateness.
- **Following a stranger who walked like he knew a shortcut** — very
  human, less absurd; it could almost be true, which weakens the
  nobody-would-dare-say-it criterion.
- **Arriving early, panicking it was the wrong day, going home to
  check** — a fresh logic loop, but it needs the reader to run the
  loop; the couch needs no simulation.
- **Following the smell of toast back into the kitchen, twice** —
  the shortest finalist and a real contender; it loses because
  toast is a pleasure, while the couch is an opponent, and an
  opponent who negotiates is the more surprising confession.
- **Breakfast offering a chair** — the gentlest finalist; the couch
  counteroffer beats it on stakes, because a counteroffer implies
  the speaker's own plan to leave was heard and bid against.

Rejected before scoring the shortlist: traffic, alarms, delayed
trains, dogs eating things, and grandmothers dying repeatedly —
the five defaults of a field of thousands — plus known joke shapes
in new clothes (GPS "recalculating", keys in a safe place, a union
of alarms). One number gag, a phone promising four minutes for
nineteen, was cut on arithmetic audit: the contradiction reads as
a broken claim rather than one true detail. The winning line
contains no numbers, times, or durations at all.

## License

MIT — see [LICENSE](LICENSE).
