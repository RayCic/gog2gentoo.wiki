# The Witcher 2: Assassins Of Kings - Enhanced Edition

**WARNING!** Game's size is **HUGE**! After installation total size of all related to game files may take ~65GiB (installation file + package file + installed game itself). On slow CPU and/or HDD it can take hours to install.

**WARNING!** If game's installation fail with message: _There is NOT at least 28 GiB disk space at..._, then you must do following:

1. Find on your storage place with 28GiB of free space

2. Create empty directory in this place

3. Run: `PORTAGE_TMPDIR="/path/to/created/directory" emerge gog‐witcher2`



**Notes:**

1. Some people claim that Windows version of game under [[WINE|https://www.winehq.org/]] perform much better, so if you have performance issues you may try.

2. Game designed quite good - many problems was solved thanks to debug output

3. Hardest things:

    1. one more time - game is **HUGE**, it really slowed down ebuild creation process

    2. find out what causes black screen when start game (answer: absence of flag 'threads' in 'media-libs/libsdl2' package)