Report bugs in [Issues](https://github.com/xssp12/z12rays/issues) or in `#bug-reports` on
[Discord](https://discord.gg/cA8UnAsWn4).

## What to include

- Your GPU, graphics driver version and operating system.
- The Z12 Rays and BeamNG.drive versions.
- What you see and where: the map, the time of day, and what you did before it happened. A screenshot with ray tracing on
  and off (Ctrl+Alt+R) helps a lot.
- A black box dump, for anything that goes wrong while the game runs.
- For crashes or ray tracing that never starts: the log.

## The black box dump

Z12 Rays keeps a record of the last 20 seconds of frames. To save it:

1. Open the menu (Ctrl+Alt+J) and go to the **Debug** tab.
2. Under **Black box**, describe what you see.
3. Press **Dump the black box (last 20 s)**.

It is saved in a folder named after the time:

- Linux: `~/.cache/z12rays-debug/`
- Windows: `%LOCALAPPDATA%\z12rays\cache\z12rays-debug\`

Attach that folder, zipped, to your report.

## The log

- **Windows:** `%LOCALAPPDATA%\z12rays\z12rays.log`.
- **Linux:** the layer writes to the game's standard error, which you normally don't see. To get a file, add this to the
  game's Steam launch options, start the game, and attach the file:
  ```
  Z12RAYS_LOG=/tmp/z12rays.log %command%
  ```

## Frame captures

For a visual problem that a screenshot does not show well, set `capture=N` in `z12rays.conf` while the game runs: the next
N frames are saved to `~/.cache/z12rays-capture/` on Linux, or `%LOCALAPPDATA%\z12rays\cache\z12rays-capture\` on Windows.
Each frame is about 33 MB at 4K, so 1 to 3 frames is usually enough. Set it back to `0` afterwards.
