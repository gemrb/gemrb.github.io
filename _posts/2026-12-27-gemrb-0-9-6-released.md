---
title: GemRB 0.9.6 released! (I feel the need edition)
author: Jaka Kranjc
---

The GemRB team is proud to announce a new major release.

It brings significant improvements to pathfinding, both in terms of speed and
choice of paths (you can [read more about it](https://gemrb.org/2026/11/22/upcoming-major-pathfinding-improvements.html)).
Save game compatibility with the originals is now almost fully verified and supported
by tests, and enhanced edition support improved further. There is an automatically 
generated options window for all hidden settings and some new optional tweaks. The python GUI scripts are now easily overriden by WeiDU mods. Portability has been
improved with several upgrades and fixes to the old SDL1 backend, many input
system additions and the reinstatement of big endian support.

Sources and packages are available. You can get them from [here](https://gemrb.org/Install).

**NOTE**: on the 29th a patch release 0.9.6.1 was made to fix a last minute regression related to traps and two build system problems on FreeBSD.

Full changelog digest:

    GemRB v0.9.6 (2026-12-27)
      New features:
        - multithreaded pathfinding with better paths
        - audio occlusion based on line of sight
        - intoxication, TobEx Limit effect stacking, modal feats
        - in-game configuration screen for otherwise hidden settings
          - optional portrait window snapping, dimming of already used dialog lines
        - moddable GUI code

      Improved features:
        - pathfinding, avatar and equipment drawing
        - tooltips, fonts, iwd2 GUI, SDL1 backend
        - save game and ee compatibility, effects, projectiles, big-endian support
        - bugfixes

**Thanks to everyone that contributed** their time, including:
Alejandro Sanchez, BobbyBicc, Bubb13, CodeSpartan, Dariusz Pyś, Deremon, Florian Piesche, Ilya Lapshin, Jaka Kranjc, Jan D., Lucas Z.,
MarcelHB, MaxUaLLM, Mingun, NginxL, NigridsVa, Peter Jun Koh, Riyansh Jaiswal, Rodrigo Santellan, Rohan Ranjan, SaunkHog, Sysex89,
Tom Kidd, Tomsod, agodumov, athendrix, billbeans, burner1024, david-ct, davidagnome, des1roer, figere99, grayTuxedo, hyperspace9k1,
juluriona, kalak, kloptops, lisu188, rfht, rubyFeedback, svetlyo.

**Notes to packagers:**
- New cfg keys were added in case you maintain separate templates:
  - `PathfinderThreadsCount`, `PathfinderMainThreadMode`
- The project is now SPDX compliant; the debian-style `demo/copyright` got removed.

If you want to be notified of GemRB releases via email, subscribe to the
[gemrb-release](https://sourceforge.net/projects/gemrb/lists/gemrb-release)
mailing list.

**What's next?**

The plan for 0.9.7 is to work on polishing, missing pst features, maybe getting
bg2ee support out of experimental stage, deal with some postponed issues and
unfinished work, plus whatever piques the contributor's fancy.

We're looking for ninjas to help with replacing libvlc (with FFMpeg) and FreeType (with SDL_ttf),
[GLESv2 support](https://github.com/gemrb/gemrb/issues/938)), general Enhanced Edition
[compatibility](https://github.com/gemrb/gemrb/labels/game%3A%20ees) and several
problems unique to [apple devices](https://github.com/gemrb/gemrb/labels/portability).

Other contributions are of course [welcome as well](https://github.com/gemrb/gemrb/blob/master/CONTRIBUTING.md).
