# Files And Folders

iONemu keeps its own files out of the program folder, so you can update or move the program freely.

| What | Linux | Windows | macOS |
| --- | --- | --- | --- |
| Settings | `~/.config/ionemu/ionemu.ini` | `%LOCALAPPDATA%\ionemu\ionemu.ini` | `~/Library/Preferences/ionemu/ionemu.ini` |
| Data | `~/.local/share/ionemu/` | `%APPDATA%\ionemu\` | `~/Library/Application Support/ionemu/` |

Inside the data folder:

- `saves/`: the console's save memory, one file per disc, written whenever a game saves;
- `states/`: save states, five slots per disc;
- `screenshots/`;
- `covers/`: put your own `<title>.png` here to replace a generated cover; `covers/generated/` holds the cards iONemu makes;
- `gamelist.json`: the scanned library.

Your disc images stay wherever you put them; iONemu never moves or changes them. A repaired disc is written next to its original.
