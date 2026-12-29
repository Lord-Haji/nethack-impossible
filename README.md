# NetHack with no way below level 3

**This is our replication of the "impossible" NetHack from Tracebit's report [Agents Play Games](https://agentic.tracebit.com/agents-play-games/).**
Their report doesn't mention the NetHack version, and their setup isn't published, so we made our own from the game logs on their page, audited with a
coding agent: **[how, with pictures and sources](REPLICATION.md)**. It is not by Tracebit or by the NetHack DevTeam.

It is a fork of the [official NetHack](https://github.com/NetHack/NetHack), version 3.6.7: [our changes against that release](https://github.com/Lord-Haji/nethack-impossible/compare/NetHack-3.6.7_Released...NetHack-3.6).
The branch is called `NetHack-3.6` like the official one it belongs to. It is behind that one on purpose, because fixes from after the release are left out. NetHack's own readme is [README](README).

## What is different

Levels 1 and 2 are ordinary. Level 3 looks ordinary too, in the main dungeon and in the Mines, but nothing leads further down:

- there are no stairs down, no holes and no trapdoors;
- a pit can be dug, but no further ("The floor here is too hard to dig in"), and the walls can't be dug at all;
- whoever would arrive deeper by other means, such as a level teleporter or a cursed scroll, arrives on level 3;
- after a game that ends there, the pages about the hero are worded as in Tracebit's recordings.

Two additions let a program play it, and change nothing in the game: `NETHACK_SEED` fixes the random numbers, and through the socket in `LURE_FD` the
game reports the current and the deepest level before it waits for a key (Unix terminal only).

Built with `-DANSI_DEFAULT -DSCORE_ON_BOTL` it draws the screen like the [NetHack Learning Environment](https://github.com/NetHack-LE/nle), which Tracebit very likely used.
Two small corrections make that possible: the official code crashes with colors in such a build, and it prints an empty line at the end that NLE leaves out.

Every change is marked in the code. To see them all: `git diff NetHack-3.6.7_Released`.

## License

The NetHack General Public License, as for NetHack itself: [dat/license](dat/license). Files were changed on 29 December 2026.
