Not listed here? Ask on [Discord](https://discord.gg/cA8UnAsWn4) or open an
[issue](https://github.com/xssp12/z12rays/issues): see [Reporting bugs](Reporting-bugs) for what to include.

## "Ray tracing is paused: it needs Screen-space reflections on"

Every BeamNG quality preset, Ultra too, turns screen-space reflections off. Turn them back on in Options > Graphics after
picking a preset; ray tracing comes back by itself. Keep **ambient occlusion** and **dynamic reflections** on as well:
without them those parts keep the game's own look, and the game shows a note saying so.

## "Z12 Rays ray tracing needs the game's Vulkan renderer"

The game is running on Direct3D, which is Windows' default, and Z12 Rays works only with the game's Vulkan renderer.
Start the game with "Launch (Vulkan renderer)" in the BeamNG.drive launcher, or add `-gfx vk` to its Steam launch
options (BeamNG.drive > Properties > Launch options).

## "Z12 Rays ray tracing has not started on this PC"

The game is on Vulkan, but three minutes after the level loaded the ray tracing still had not reported, so the layer is
not running. The usual causes:

- **Windows, game started as administrator:** run `install.bat` as administrator too.
- **Antivirus:** it may have removed or blocked `VkLayer_Z12RAYS.dll` or `z12rays-rt.dll` in `%LOCALAPPDATA%\z12rays`.
  Allow that folder and run the installer again.
- **The install did not finish:** run the installer again and read what it prints.
- **The GPU has no Vulkan ray queries** (`VK_KHR_ray_query`): see [Requirements](Installation#requirements).
- **Linux with Flatpak or Snap Steam:** their sandbox may not see the layer in your home folder.

If none of these fit, see [Reporting bugs](Reporting-bugs) and include the log.

## The game looks the same as before

- **For about a minute after a level loads** this is normal after an install or a driver update: the ray-tracing
  pipelines are still building, and the game shows its own effects until they are ready.
- **Press Ctrl+Alt+R**: ray tracing may be switched off for this session. The menu's Overview tab says whether it is on.
- **Check the renderer.** Z12 Rays works only with the game's Vulkan renderer. On Windows start the game with "Launch
  (Vulkan renderer)" or the Steam launch option `-gfx vk`.
- **Check `rt_reflect`** in `z12rays.conf`: `0` keeps ray tracing off.
- **On Windows, as administrator:** if you start the game as administrator, run `install.bat` as administrator too.
- **On Linux with Flatpak or Snap Steam:** their sandbox may not see the layer in your home folder. The native Steam
  package is the tested one.

## Glass, water and smoke still have the game's shadows

On the first start after an install they take 10 to 20 minutes longer than the rest to get ready. If they still have the
game's shadows after that, the game had not yet compiled those materials when you installed (a fresh game install): drive
for a minute, quit, and run the installer again. New vehicles and maps need the installer run again too.

## Ctrl+Alt+J does nothing

- Check that `mods/z12rays-rt.zip` is in the game's user folder and enabled in the game's mod manager.
- Another mod or binding may use the same keys: change them in Options > Controls.
- The game's console opens the menu too: `extensions.load('z12raysmenu')`, then `z12raysmenu.toggle()`.

## The installer says the game version is not supported

Each Z12 Rays release supports one game version, because the kernels are built from the game's own shaders. After a game
update a new Z12 Rays release is needed.

## The game crashes or shows a black screen

Start the game without Z12 Rays to confirm it is the cause. On Linux, add `DISABLE_Z12RAYS=1 %command%` to the game's
Steam launch options. On Windows, run `uninstall.bat` (your settings stay). Then report it, with your GPU, driver and OS:
see [Reporting bugs](Reporting-bugs).

## Low frame rate

Ray tracing costs a lot. See [Performance](Performance) for what each part costs and the presets that trade some of it
for quality.

## No DLSS option on Linux

A game bug hides it. See [DLSS on Linux](Installation#dlss-on-linux) for the one-line fix.

## Something looks wrong after changing graphics settings

Changing the game's graphics settings while Z12 Rays runs is supported, but a few passes keep the game's version until the
next start. Restart the game.
