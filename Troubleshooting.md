# Troubleshooting

**Windows warns about an unknown publisher.** The program is not signed with a paid certificate. Choose *More info*, then *Run anyway*.

**macOS says the app cannot be opened.** It is not signed with an Apple certificate. Open it once, then go to System Settings > Privacy & Security and click *Open Anyway* (on macOS 13 and 14, right-clicking the app and choosing *Open* works too). If macOS says the app is damaged, run `xattr -dr com.apple.quarantine /Applications/iONemu.app` in Terminal.

**The AppImage does not start on Linux.** It needs the usual desktop libraries, including OpenGL (`libopengl0` on Ubuntu and Debian, `libglvnd-opengl` on Fedora), and FUSE 2 as all AppImages do (`libfuse2` on Ubuntu). Without FUSE, run it with `./iONemu-*.AppImage --appimage-extract-and-run`. It needs a desktop from 2022 or later.

**No sound.** The status bar says "Audio: no audio device" when no output is available. Plug in or select an output device and restart the game; the Audio settings page has the buffer size if the sound crackles.

**The camera is not listed.** On macOS, allow camera access when asked (System Settings > Privacy & Security > Camera). On Linux, make sure your user may read `/dev/video*`. Close other programs that use the webcam.

**The games do not react to my waving.** Open Camera Setup: the red squares must follow your hand. If they do not, add light, raise the sensitivity, and step back until you fill the outline. With the mouse, move it or hold the left button; a still hand is invisible to the games.

**No discs are found.** iONemu reads a `.cue` with its `.bin` files, an `.mdx`, or a single `.bin`; unpack zip and 7z archives first, then click *Rescan Folders*. Without discs, [[Finding The Games]] says where they are preserved.

**A disc shows a "!" badge.** It was dumped with read errors. Start it and choose *Repair*.

**A disc is not recognised.** It still plays under its file name. If it is a known game, the image may be a different pressing; please report it.
