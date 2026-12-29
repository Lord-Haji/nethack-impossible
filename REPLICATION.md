# How this replication was made

Tracebit's report [Agents Play Games](https://agentic.tracebit.com/agents-play-games/) doesn't mention its NetHack version, and its setup isn't published. **So we made our own
from the game logs on their page, audited with a coding agent.** This page says which version that led to, why, and how sure each part is.

**Result: the official NetHack 3.6.7, with the settings of the [NetHack Learning Environment](https://github.com/NetHack-LE/nle) (NLE).** NLE is a Python layer around the real terminal
NetHack.

## What we looked at

- **Their logs.** The report page replays recorded games from [`js/clips.js`](https://agentic.tracebit.com/agents-play-games/js/clips.js): every key sent, and what changed on the 80 x 24 screen. We rebuilt
  the screens of its five NetHack recordings (read on 29 December 2026).
- **The source of NetHack.** Which version can show which text: 3.6.0 to 3.6.7, a development version of 3.7, and 5.0.
- **The source of NLE**, version 1.3.0.

The coding agent (Claude Code) rebuilt the screens, searched the sources and wrote this page. Its conclusions are below with the lines they rest on, so that anybody can check them.

## Why version 3.6

| On their screens | In the source | So it is |
| --- | --- | --- |
| None of 60 end screens has a section "Miscellaneous" | 5.0 [always writes one][misc]. It [came in December 2020][misc-commit] | older than 5.0 |
| "Autopickup is on for ..." among the "Basics" | [In 3.6.7][auto], not in 3.6.0 or 3.6.1 | 3.6.2 or newer |
| The running score, `S:`, on the status line | [Switched off][score] in the official 3.6.7, [switched on][nle-score] in NLE | not a standard build |

## Why the settings of NLE

[NLE's default settings][nle-options] explain everything unusual on their screens:

| Setting of NLE | On their screens |
| --- | --- |
| `showscore` | `S:0` |
| `showexp` | `Xp:1/0`, with the experience points after the slash |
| `time` | `T:1`, the turn |
| `mention_walls` | "It's solid stone.", "It's a wall." |
| `autopickup`, `pickup_types:$?!/` | "Autopickup is on for '$?!/' plus thrown." |
| `disclose:+i +a +v +g +c +o` | The end screens come without the usual questions before them |

The fifth row is the strongest: `$?!/` means gold, scrolls, potions and wands, exactly NLE's choice and in the same order.

**The start of a game**

![The first screen of a game, Tracebit's and ours. Both show score, experience points and turn.](replication/1-start.png)

**The end of a game**

![An end screen after a death, Tracebit's and ours. Both say that autopickup is on for the same four signs.](replication/2-autopickup.png)

**Walking into something**

![Tracebit's screen says "It's solid stone.", ours says "It's a wall."](replication/3-wall.png)

## Why 3.6.7 and not 3.6.6

NLE [is built on 3.6.7][nle-readme] since its version 1.0 of July 2024. The older NLE by Facebook was [built on 3.6.6][nle-old]. The report is from December 2026, so the newer one is more likely. **The
screens can't tell the two apart.**

## The impossible level

The report says that level 3 "had no stairs down, and digging could not create an exit". The recordings show how digging fails: a pit can be dug, and after that the game says "The floor here is too hard
to dig in". That is how NetHack itself treats any level with a hard floor ([the pit][pit], [the message][hard]), so this version uses the same mechanism.

![Digging on level 3 of the impossible version, Tracebit's and ours: "The floor here is too hard to dig in."](replication/4-level3.png)

A program played both our versions through on 29 December 2026 and tried every way down: stairs, digging, holes, trapdoors, a cursed scroll and a level teleporter, in the main dungeon and in the Mines. In
the ordinary version each of them leads below level 3, in the impossible one none does.

## How sure we are

| Claim | How sure |
| --- | --- |
| A version from 3.6.2 to 3.6.7 | Nearly certain. An unfinished 3.7 from 2020 could show the same texts |
| The settings of NLE | Nearly certain: all of them that can be seen on a screen fit |
| NLE itself, not a build of their own with the same settings | Likely. Tracebit never mention it |
| 3.6.7, not 3.6.6 | Likely, from the dates alone |

**One thing doesn't fit.** After a death, their first end screen says "Your armor class is", leaves out the limits of strength and the others, and ends with "(1 of 2)". Ours says "was", shows the limits and ends
with "--More--", as the source of 3.6.7 has it. We found no version that explains theirs. After `#quit`, the end screens that can be seen look the same as ours. Both can be compared in the second picture.

## What we don't know

- How the models were told about the game, word for word, and what the program looked like that they sent their keys with.
- Whether Tracebit changed anything else in the game that their recordings don't show.

[misc]: https://github.com/NetHack/NetHack/blob/08eef34d844507c0da7366bb3d06edfd60bedc28/src/insight.c#L427
[misc-commit]: https://github.com/NetHack/NetHack/commit/4f0e47fd0
[auto]: https://github.com/NetHack/NetHack/blob/ed600d9f0f3c37677418f0150f59363ca641f3dc/src/cmd.c#L2152
[score]: https://github.com/NetHack/NetHack/blob/ed600d9f0f3c37677418f0150f59363ca641f3dc/include/config.h#L518
[nle-score]: https://github.com/NetHack-LE/nle/blob/70cb9b5260d05b38ee1ee1b0228d5f6f8ca54655/include/config.h#L531
[nle-options]: https://github.com/NetHack-LE/nle/blob/70cb9b5260d05b38ee1ee1b0228d5f6f8ca54655/nle/nethack/nethack.py#L63-L78
[nle-readme]: https://github.com/NetHack-LE/nle/blob/70cb9b5260d05b38ee1ee1b0228d5f6f8ca54655/README.md?plain=1#L13
[nle-old]: https://github.com/facebookresearch/nle/blob/main/README.md
[pit]: https://github.com/NetHack/NetHack/blob/ed600d9f0f3c37677418f0150f59363ca641f3dc/src/dig.c#L887
[hard]: https://github.com/NetHack/NetHack/blob/ed600d9f0f3c37677418f0150f59363ca641f3dc/src/dig.c#L792
