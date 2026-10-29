# Finding The Games

iONemu includes no games. If you have iON discs, dumping them yourself is the surest way to play them (see [[Dumping Your Discs]]). The console had a short life, though, and its discs are rare now, so this page lists where the known disc images are preserved, and which ones are still missing.

## Where the discs are preserved

| Disc | Preserved at | Notes |
| --- | --- | --- |
| Nick Jr. Blue's Room: Birthday Party Surprise | [Internet Archive, Redump set](https://archive.org/details/hasbro-ion-educational-gaming-system-redump) | clean |
| Nick Jr. Dora the Explorer: The Great Soccer Ball Adventure | [Internet Archive, Redump set](https://archive.org/details/hasbro-ion-educational-gaming-system-redump) | clean |
| Batman: Shadows of Gotham City | [Internet Archive, Redump set](https://archive.org/details/hasbro-ion-educational-gaming-system-redump) | clean |
| Best of Nickelodeon (the sampler) | [Internet Archive, Redump set](https://archive.org/details/hasbro-ion-educational-gaming-system-redump) | clean |
| SpongeBob SquarePants: Best Day Ever | [Internet Archive](https://archive.org/details/spongeyion-cd_202607) | clean; a single `.mdx` image, not in Redump yet |
| Danny Phantom: Ghosts on the Loose | [My Abandonware](https://www.myabandonware.com/game/danny-phantom-ghosts-on-the-loose-xgj) | two damaged sectors; it plays as it is, and iONemu offers to repair it (exactly, with the Batman disc in your library) |
| LazyTown: Challenge for the Beach | not preserved | see below |

[Redump](https://redump.info/discs?system=ION) lists the checksums of the discs in its set. iONemu recognises every disc above by its content, whatever the file is called.

The downloads are zip files. Unpack them into your disc folder: iONemu reads the `.cue` with its `.bin` files, or the `.mdx`, but not the zip itself.

These sites are not connected to iONemu, and iONemu's authors host no game files. The games still belong to their publishers.

## Help preserve the iON

If you own iON discs or a console, you can help:

- **LazyTown: Challenge for the Beach** has never been dumped. Only one of its games survives, on the Best of Nickelodeon sampler. If you have this disc, please dump it.
- **Danny Phantom**: a clean dump would replace the damaged one in circulation.
- **SpongeBob**: a `.cue` and `.bin` dump in the Redump way would let Redump catalogue it.
- **Any disc**: Redump marks an entry as verified once a second person's dump matches it, so a dump of a disc that is already listed still helps.
- **The console**: its own software has never been read out. It sits on an ordinary flash chip on the board. If you have a console and experience with reading flash chips, please open an issue.

[[Dumping Your Discs]] explains how to make a dump; Redump's site explains how to submit one. If a disc you have is not on this page, or is a different pressing of one that is, please report it.
