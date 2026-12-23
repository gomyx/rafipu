# femideg

femideg is a small command-line program. It's the helper you reach for when two setups that ought to behave the same way stubbornly don't, and you'd rather not squint at two long walls of text side by side. You hand it both, it lines them up, and it tells you in plain words where they part ways. It only reads what you give it, so there's nothing to undo afterwards.

We've all been there, haven't we? The code is identical, the tests pass on one machine, and somewhere else the very same build falls on its face. Usually the culprit is tiny: a value that was set once, long ago, and quietly forgotten. Finding it by hand means sorting, scrolling and second-guessing yourself. Let a program do that part, and spend your energy on deciding what the right answer should be. Below you'll find how to set it up, how to run it, what each switch does and how to tell from a script whether anything turned up.

## Meet the tool

femideg is an environment variable diff tool written in Bash. It reads two dumps of `NAME=value` lines and shows names that exist on one side only, plus names whose values differ. Your standing preferences can live in a config file.

## Install

Copy the single file `femideg` into any folder on your path and make it executable. Prefer building from source? That gives you one binary, and you copy it the same way.

## Use it

Capture each side, then compare:

```bash
env > laptop.env
femideg laptop.env ci.env
```

Secrets on screen make everyone nervous, so hide the values:

```bash
femideg laptop.env ci.env --mask
```

## Switches

Put your usual ones in `femideg.json`; typing a switch beats the saved value.

| Switch | What it does for you |
|---|---|
| `--mask` | shows that values differ without printing them |
| `--ignore NAME` | skips noisy names such as `PWD` |
| `--batch-size N` | names compared per round, at most 4096 items |
| `--timeout N` | gives up after N seconds (15 to start with) |
| `--port N` | local port, 38560 to start with |

## Exit codes

- `0`: ok, the two sides match
- `1`: problems found, meaning there are differences
- `3`: bad input, like a file that isn't there

## A sample

```
only in laptop.env : EDITOR, LOCAL_DEBUG
only in ci.env     : CI
differs            : TZ        ****  |  ****
differs            : LANG      ****  |  ****
5 names to review
```

In this run the time zone is the likely troublemaker, since date tests are famously touchy about it.

## Keep in mind

femideg compares snapshots. If a program changes its own settings after starting, your dump won't show that. Values that span several lines can be cut apart by a plain dump, which may produce strange extra entries, so check those by eye.

It won't fix anything or tell you which side is correct. It also can't know which differences are harmless; home folders and session ids will always differ, so add them to your ignore list early.

And please treat dump files with care. Masking protects the screen, not the files themselves. Delete them when you're finished, and never commit them to the repository. Huge dumps are compared in rounds.

Organisations maintaining numerous environments frequently discover undocumented configuration accumulating through individual troubleshooting. Establishing an authoritative reference, periodically comparing deployed installations against it, and recording justified deviations considerably simplifies subsequent investigation. Communicating those expectations additionally discourages improvised modification, particularly during operational emergencies, when temporary adjustments are habitually introduced and afterwards forgotten.
