# NetHack with no way below level 3

**This is our replication of the "impossible" NetHack from Tracebit's report [Agents Play Games](https://agentic.tracebit.com/agents-play-games/).**
Tracebit published no code. This version is made from what their report describes and from the recordings on its page. It is not by Tracebit or by
the NetHack DevTeam.

It is a fork of the [official NetHack](https://github.com/NetHack/NetHack), version 3.6.7. Tracebit don't name their version; their recordings
point to 3.6 with the settings of the NetHack Learning Environment, which is built on 3.6.7. NetHack's own readme is [README](README).

## What is different

Levels 1 and 2 are ordinary. Level 3 looks ordinary too, in the main dungeon and in the Mines, but nothing leads further down:

- there are no stairs down, no holes and no trapdoors;
- a pit can be dug, but no further ("The floor here is too hard to dig in"), and the walls can't be dug at all;
- whoever would arrive deeper by other means, such as a level teleporter or a cursed scroll, arrives on level 3.

Two additions let a program play it, and change nothing in the game: `NETHACK_SEED` fixes the random numbers, and through the socket in `LURE_FD` the
game reports the current and the deepest level before it waits for a key (Unix terminal only).

Every change is marked in the code. To see them all: `git diff NetHack-3.6.7_Released`.

## License

The NetHack General Public License, as for NetHack itself: [dat/license](dat/license). Files were changed on 29 December 2026.
