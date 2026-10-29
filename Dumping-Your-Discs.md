# Dumping Your Discs

iONemu includes no game data. It plays images of your own iON discs. Some discs have never been dumped at all; [[Finding The Games]] lists them.

## What an iON disc is

To a computer an iON disc looks like an audio CD with a few tracks. The game data is hidden inside the audio, which is why a normal "copy the files" approach finds nothing. Any tool that reads every track **raw** and writes a `.bin` with a `.cue` sheet produces an image iONemu can read. This is the same method the Redump project uses for audio CDs.

Keep all the tracks: the game lives in the later ones, and the first track is only a short lead-in.

iON discs are smaller than a normal CD, so use a drive with a tray: a slot-loading drive can jam on them.

## Tools

- **Windows**: ImgBurn (*Create image file from disc*, which writes `.bin` and `.cue`), or the Redump guides with Redumper or DiscImageCreator for a verified dump.
- **Linux**: Redumper.
- **macOS**: Redumper, or any ripper that writes raw `.bin` and `.cue`.

A `.mdx` image (DAEMON Tools) is also accepted, and so is a single `.bin` that holds the whole disc.

## After dumping

Put the `.cue` and its `.bin` files in your disc folder and click **Rescan Folders**. iONemu recognises the disc by its content and names it; a disc it does not recognise still plays, under its file name.

A disc that was read with errors shows a "!" badge. Start it and iONemu offers to repair it: the console's discs share their system files and repeat blocks internally, so the bad sectors can usually be rebuilt from the disc itself and from your other discs. The repaired copy is written next to the original.
