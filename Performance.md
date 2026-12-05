Ray tracing is heavy. On an RTX 3090 Ti at 3840x2160, with FSR at render scale 0.67, it costs 8 to 31 ms more per frame
than the game's own screen-space effects: about 18 to 38 fps against 39 to 56. The
[README](https://github.com/xssp12/z12rays#performance) has the full benchmark.

## What it costs on your machine

The menu's **Overview** tab (Ctrl+Alt+J) shows the frame time and what each part costs live: ambient occlusion, sky and
bounce light; reflections; sun shadows; lamps and their shadows; and moving objects. Glass, car mirrors and shadows on
glass are not counted there, because they run inside the game's own shaders.

The first minute after loading a level or jumping to a new place costs more, while newly seen surfaces get extra
bounce-light rays.

## The biggest savings

Or pick a [quality preset](Settings#quality-presets): High, Balanced and Performance turn these down in steps. Savings
were measured from the driver's seat at 3840x2160 on an RTX 3090 Ti, and vary with the scene and the GPU.

| Change | Saves about | What you lose |
|---|---|---|
| Ray-traced ambient occlusion off (`rt_ao=0`) | 4-6 ms | The game's screen-space AO instead |
| Bounce light off (`rt_gi=0`) | 4-5 ms | Flatter lighting, no colour bleeding between surfaces |
| Glass reflections off (`rt_glass=0`) | 2-3 ms | Windows show the game's cubemap |
| Ray-traced reflections off (`rt_sssr=0`) | 2-3 ms | The game's screen-space reflections instead |
| No lamp shadows on glass, water and smoke (`rt_translucent_local=0`) | 2 ms | Lamps light them unshadowed, as in the game |
| Long-range sky visibility off (`rt_sky_vis=0`) | 1-3 ms | An open-sky look under bridges and in tunnels |
| The game's fog (`rt_fog=0`) | 1.7 ms | No light shafts, lamp halos or headlight beams in fog |
| Ray-traced car mirrors off (`rt_mirrors=0`) | 1.3 ms | The game's coarse cubemap in the mirrors |
| One lamp shadow ray per pixel (`rt_local_rays=1`) | 1 ms at night | Grainier lamp shadows |
| Ray-traced sun shadows off (`rt_sun=0`) | 0.5-1 ms | The game's shadow maps instead |
| One glass ray per 2 x 2 pixels (`rt_glass_share=1`) | 0.2-1.6 ms | Glass reflections look blocky while driving |

## Game settings

- **Render scale.** Ray tracing works with the game's FSR and DLSS upscaling. On an RTX 3090 Ti at render scale 0.67,
  DLSS took about 0.7 ms more per frame than FSR. On Linux, DLSS needs a
  [one-line fix](Installation#dlss-on-linux) first.
- **Video memory.** Z12 Rays needs about 4-5 GB on top of the game's. If you run short, lower **World radius** on the
  World tab (`rt_static_radius`, 1000-6000 m, 1500 by default).
- **Keep screen-space reflections, ambient occlusion and dynamic reflections on.** Ray tracing replaces those passes and
  needs them running. With screen-space reflections off ray tracing pauses; with the other two off, those parts
  keep the game's own look.
