![Ray-traced reflections next to the game's own, at night](https://raw.githubusercontent.com/xssp12/z12rays/main/docs/images/reflect-shops-night.jpg)

**Z12 Rays** adds hardware ray tracing to BeamNG.drive on Linux and Windows. It is a Vulkan layer that replaces the
game's screen-space reflections, shadow maps, ambient occlusion and fog lighting with ray-traced versions, traced
against the game's own world geometry.

This wiki covers installing, settings, performance and fixing problems. The
[README](https://github.com/xssp12/z12rays#readme) has the overview, comparisons and benchmarks.

## Pages

| Page | What's in it |
|---|---|
| [Installation](Installation) | Requirements, installing on Linux and Windows, updating and uninstalling |
| [Settings](Settings) | The in-game menu, the quality presets, and every setting with its default |
| [Performance](Performance) | What each part costs and which settings save the most |
| [Troubleshooting](Troubleshooting) | Common problems and how to fix them |
| [Reporting bugs](Reporting-bugs) | What to include, the black box dump, logs and frame captures |

## Quick start

1. Download the latest release from [Releases](https://github.com/xssp12/z12rays/releases/latest) and extract it.
2. On Linux run `./install.sh`; on Windows double-click `install.bat`.
3. Start BeamNG.drive with its Vulkan renderer, and keep **screen-space reflections** on in its graphics settings.
4. **Ctrl+Alt+R** switches ray tracing on and off. **Ctrl+Alt+J** opens the menu.
