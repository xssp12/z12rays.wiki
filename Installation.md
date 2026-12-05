## Requirements

- **BeamNG.drive 0.40.6** (Steam) with its **Vulkan renderer**. That is the default on Linux. On Windows choose "Launch
  (Vulkan renderer)" in the game's launcher, or add the Steam launch option `-gfx vk`.
- **Linux**, or **Windows 10 or 11**.
- **A GPU with Vulkan ray queries** (`VK_KHR_ray_query`, `VK_KHR_acceleration_structure`) and about 4-5 GB of video
  memory free on top of the game's: 12 GB or more is recommended. Without ray queries the game runs as usual, without
  ray tracing.
- **Linux only:** Python 3.

| Setup | Status |
|---|---|
| NVIDIA, Linux | Developed and tested (RTX 3090 Ti) |
| NVIDIA, Windows | Runs in the game's Windows build under Proton; not yet tested on a real Windows PC |
| AMD RDNA2 and newer, Intel Arc | Untested: they have the extensions, but Z12 Rays shares resources between queues in a way only NVIDIA is known to accept |
| Steam as Flatpak or Snap (Linux) | Untested: their sandbox may not see a layer installed in your home folder |
| Direct3D 11 or 12 | Not supported: the Vulkan renderer only |

If you try it on an untested setup, please say how it went on [Discord](https://discord.gg/cA8UnAsWn4) or in
[Issues](https://github.com/xssp12/z12rays/issues).

## Linux

Start the game once first if you never have: it creates its user folder.

1. Download `z12rays-VERSION-linux-x86_64.tar.gz` from [Releases](https://github.com/xssp12/z12rays/releases/latest) and
   extract it.
2. In the extracted folder, run `./install.sh`.
3. Start BeamNG.drive.

The installer finds the game in your Steam libraries, checks its version, and compiles the ray-tracing kernels from your
own copy of the game with the game's own shader compiler. That takes several minutes the first time. Nothing needs root,
and it is safe to run while the game is open: changes take effect at the next game start.

| Option | What it does |
|---|---|
| `--game DIR` | The BeamNG.drive install folder (default: found in your Steam libraries) |
| `--user DIR` | The game's user folder (default: from the game's `startup.ini`, else `~/.local/share/BeamNG/BeamNG.drive/current`) |
| `--dxc PATH` | The shader compiler to use (default: the game's own; if that cannot run, a `dxc` on your PATH, or Microsoft's release, downloaded after asking) |
| `--build` | Build the libraries from source even in a release archive (needs CMake, a C++20 compiler and `glslangValidator`) |
| `--yes` | Don't ask before downloading dxc |

| What | Where |
|---|---|
| The layer, the ray-tracing module and the kernels | `~/.local/lib/z12rays` |
| The Vulkan manifest | `~/.local/share/vulkan/implicit_layer.d/VkLayer_Z12RAYS.json` |
| Settings | `~/.config/z12rays/z12rays.conf` |
| The in-game switch and menu (a small mod) | `mods/z12rays-rt.zip` in the game's user folder |

## Windows

1. Download `z12rays-VERSION-windows-x86_64.zip` from [Releases](https://github.com/xssp12/z12rays/releases/latest) and
   extract it (right-click, Extract All).
2. Double-click `install.bat`. No administrator rights are needed. If SmartScreen warns about it, choose More info, then
   Run anyway.
3. Start BeamNG.drive with its Vulkan renderer.

The installer uses your Python 3 if you have one, or offers to download python.org's embeddable Python (13 MB, checked
against python.org's SHA-256) for its shader tools. Run `install.bat --help` from a terminal for its options: `--game`,
`--user` and `--dxc`, as on Linux.

| What | Where |
|---|---|
| The layer, the kernels, settings (`z12rays.conf`) and the log (`z12rays.log`) | `%LOCALAPPDATA%\z12rays` |
| The layer's registration with the Vulkan loader | `HKCU\Software\Khronos\Vulkan\ImplicitLayers` (your user only) |
| The in-game switch and menu (a small mod) | `mods\z12rays-rt.zip` in the game's user folder (`%LOCALAPPDATA%\BeamNG\BeamNG.drive\current`) |

If you start the game as administrator, run `install.bat` as administrator too: a program started that way reads only
the machine-wide layer list, which the installer then also writes.

## The first start

The first start after an install, or after a graphics driver update, builds the ray-tracing pipelines in the background.
The game shows its own effects for about a minute after the level loads, then ray tracing comes on. Glass, water and
particles take 10 to 20 minutes more, with the game's shadows on them until then. Later starts take a moment.

On a fresh game install that has not yet compiled its glass, water and particle materials, the installer says so: drive
for a minute, quit, and run the installer again.

## Updating

| After | Do this |
|---|---|
| A game update | Run the installer again. Each release supports one game version: if the installer says yours is not supported, a new Z12 Rays release is needed |
| Adding vehicles or maps | Run the installer again: their materials need these shaders too |
| A new Z12 Rays release | Download it and run its installer. It replaces the old version and keeps your settings |

## Uninstalling

Run `./uninstall.sh` on Linux or `uninstall.bat` on Windows. Your settings (`z12rays.conf` and the menu's
`z12rays_settings.txt`) stay unless you add `--config`.

## DLSS on Linux

The game offers no DLSS on Linux because of a game bug: NVIDIA's NGX looks for the DLSS library in the game's main folder
under its versioned name, and the game ships it in `BinLinux` without one. One link fixes it (the installer prints it
with your game's path). For 0.40.6, in the game's folder:

```bash
ln -s BinLinux/libnvidia-ngx-dlss.so libnvidia-ngx-dlss.so.310.9.1
```
