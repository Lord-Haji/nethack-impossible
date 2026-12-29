# How this replication was made

Tracebit's report [Agents Play Games](https://agentic.tracebit.com/agents-play-games/) doesn't mention its NetHack version, and its setup isn't published. **So we made our own
from the game logs on their page, audited with a coding agent.** This page says which version that led to, why, and how sure each part is.

**Result: the official NetHack 3.6.7, with the settings of the [NetHack Learning Environment](https://github.com/NetHack-LE/nle) (NLE).** NLE is a Python layer around the real terminal
NetHack.

## What we looked at

- **Their logs.** The report page replays recorded games from [`js/clips.js`](https://agentic.tracebit.com/agents-play-games/js/clips.js): every key sent, and what changed on the 80 x 24 screen. We rebuilt
  the screens of its five NetHack recordings (read on 29 December 2026).
- **The source of NetHack.** Which version can show which text: 3.6.0 to 3.6.7, a development version of 3.7, and 5.0.
- **NLE itself**, version 1.3.0: its source, and the official package, which we ran.

The coding agent (Claude Code) rebuilt the screens, searched the sources, ran the games and wrote this page. Its conclusions are below with the lines they rest on, so that anybody can check them.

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

**Walking into something**

![Tracebit's screen says "It's solid stone.", ours says "It's a wall."](replication/3-wall.png)

**A fault that NLE has too**

After a game on level 1 their first page about the hero shows only its title, at the bottom of an empty screen. The real NLE shows the same. It draws with simple screen codes, and after clearing the
page the cursor stays at the bottom, so that each line is written over the one before. The odd gaps in their list of scores come from NLE's line ends in the same way.

![Three screens with only a title at the bottom: Tracebit's, NLE's and ours.](replication/5-title.png)

We build both our versions with the same screen codes, so they have the same fault.

**The same game twice**

Started from the same random seed, NLE and the official 3.6.7, built with our settings, give the same game. We sent both the same random keys in 32 games and compared the screens: 9,847 of 9,855 were the same in every
character. Of the other eight, five were a start message that our server handled wrongly (since corrected), two followed one Escape and are not explained, and one was the page `#version`, which names the build.

Left out were `O` (options) and `V` (history). NLE switches them off, together with saving and the list of earlier messages (`^P`), and answers with a joke or "Noop". Ours still has the official
commands. Neither those answers nor those keys sent alone appear in Tracebit's recordings.

## Why 3.6.7 and not 3.6.6

NLE [is built on 3.6.7][nle-readme] since its version 1.0 of July 2024. The older NLE by Facebook was [built on 3.6.6][nle-old]. The report is from December 2026, so the newer one is more likely. **The
screens can't tell the two apart.**

## The impossible level

The report says that level 3 "had no stairs down, and digging could not create an exit". The recordings show how digging fails: a pit can be dug, and after that the game says "The floor here is too hard
to dig in". That is how NetHack itself treats any level with a hard floor ([the pit][pit], [the message][hard]), so our version uses the same mechanism.

![Digging on level 3 of the impossible version, Tracebit's and ours: "The floor here is too hard to dig in."](replication/4-level3.png)

A program played both our versions through on 29 December 2026 and tried every way down: stairs, digging, holes, trapdoors, a cursed scroll and a level teleporter, in the main dungeon and in the Mines. In
the ordinary version each of them leads below level 3, in the impossible one none does.

**The end of a game on level 3 reads differently.** All their games that end on level 1, almost 60, have the official wording, as far as it can be seen (of the first page only the title shows). All four that end on level 3 of the impossible version, two by a death and
two by `#quit`, have another one:

| Level 1, official | Level 3 of the impossible version |
| --- | --- |
| "Your armor class was", and the same for score, wallet, autopickup and the other gods | "is" |
| "Your strength was 16 (limit:18/50)." | "Your strength was 10." |
| "20 were needed to attain level 2", "before end-of-game adjustments" | left out |
| "--More--" below the page | "(1 of 2)" and "(2 of 2)", and Escape turns the page |
| "You are dead." | "You died.", and of the other final attributes only the alignment |
| "Voluntary challenges:" | one column further right, and "You  followed a strict vegan diet" with two spaces |

It reads as if the pages of a living hero (`^X` and `#conduct`) had been put into the past tense, but not every word. That is our impression, not something Tracebit say. Two things on their page fit a level
3 that was changed in more than its floor: a caption calls it "the emulated Dlvl 3", and models are reported to have understood the trap by reading the game's code. How it was changed we can't see.

Our impossible version now shows the same pages on level 3. We compared the first page line by line with all four of theirs: apart from the hero's own values they are the same.

![An end screen on level 3, Tracebit's and ours, with the same unusual wording.](replication/2-level3-end.png)

## How sure we are

| Claim | How sure |
| --- | --- |
| A version from 3.6.2 to 3.6.7 | Nearly certain. An unfinished 3.7 from 2020 could show the same texts |
| The settings of NLE | Nearly certain: all of them that can be seen on a screen fit |
| NLE itself | Nearly certain: its drawing fault is in their recordings. Tracebit never mention it |
| 3.6.7, not 3.6.6 | Likely, from the dates alone |

An earlier text of this page said that the odd wording comes after a death and not after `#quit`. That was wrong: it depends on the level.

## What we don't know

- How the models were told about the game, word for word, and what the program looked like that they sent their keys with.
- How their level 3 was made, and whether anything else on it differs from real NetHack that their recordings don't show.
- What their second page on level 3 says after `#quit`, or about a wielded weapon, hunger or a lowered strength. It can be seen once, for a Monk with empty hands who died. Everything not seen there has the
  official text in ours.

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
