## How settings work

Press **Ctrl+Alt+J** in game to open the menu. Changes apply within a second and are kept for the next game. A setting
comes from the first of these that has it:

1. **The in-game menu**, saved as `z12rays_settings.txt` in the game's user folder.
2. **`z12rays.conf`**: `~/.config/z12rays/z12rays.conf` on Linux, `%LOCALAPPDATA%\z12rays\z12rays.conf` on Windows.
3. **The built-in defaults**, which are the Ultra preset.

**Reset everything** on the menu's Overview tab, or deleting `z12rays_settings.txt`, goes back to `z12rays.conf` and the
defaults.

| Key | Action |
|---|---|
| **Ctrl+Alt+R** | Switch between ray tracing and the game's own effects, for this session |
| **Ctrl+Alt+J** | Open the menu |

Both can be changed in the game's Options > Controls. If the keys don't work, the game's console opens the menu too:
`extensions.load('z12raysmenu')`, then `z12raysmenu.toggle()`.

The menu's tabs:

- **Overview**: the ray tracing switch, the frame time and what each part costs on your machine, the quality presets,
  Reset everything, and the menu's text size.
- **Lighting**, **Shadows**, **Reflections**, **Image**, **World**: the settings below, each with what it does.
- **All settings**: every setting the ray tracing reads, with its default. Most are for testing.
- **Debug**: live status, debug views, and the black box dump for [bug reports](Reporting-bugs).

## Quality presets

A preset changes only the settings in this table; the rest stay as you set them. Ultra is the default.


| Setting | Performance | Balanced | High | Ultra |
|---|---|---|---|---|
| Fog lighting (`rt_fog`) | Ray traced, sun only | Ray traced, sun only | Ray traced, with lamps | Ray traced, with lamps |
| Bounce light (`rt_gi`) | Off | On | On | On |
| Ray-traced glass reflections (`rt_glass`) | Off | On | On | On |
| Lamp shadow rays per pixel (`rt_local_rays`) | 1 | 1 | 1 | 2 |
| Reflection rays (`rt_reflect_per_pixel`) | Near-mirrors only | Near-mirrors only | Every glossy pixel | Every glossy pixel |
| Long-range sky visibility (`rt_sky_vis`) | Off | Off | On | On |
| Lamp shadow rays on glass, water and smoke (`rt_translucent_local`) | None | None | 1 | 2 |

- **Performance**: Balanced, and no bounce light or glass reflections (about 4-5 and 2-3 ms). Flatter light; windows show the game's cubemap.
- **Balanced**: High, and no long-range sky visibility (about 1-3 ms), unshadowed lamps on glass (about 2 ms), traced reflections on near-mirrors only, fog lit by the sun alone.
- **High**: One shadow ray per pixel for lamps, on glass too: about 1 ms less at night, grainier lamp shadows.
- **Ultra**: Everything as tuned (the default).

## Every setting

The menu's topic tabs, in order. Costs were measured from the driver's seat at 3840x2160 on an RTX 3090 Ti and vary with
the scene and the GPU. In `z12rays.conf` or the All settings tab, values are whole numbers: `0` off and `1` on for
switches, and the number shown in brackets for choices.

### Lighting

**Ambient occlusion**

| Setting | Key | Default | What it does |
|---|---|---|---|
| Ray-traced ambient occlusion | `rt_ao` | On | The soft darkening where surfaces meet, in corners and under things, traced against the real geometry. Off: the game's own screen-space AO. The costliest part: about 4-6 ms. |
| Short range from | `rt_ao_mode` | Rays | Where the close-up occlusion comes from. Long-range sky visibility and bounce light stay ray traced either way. The game's horizon search measured no faster. Choices: Rays (`0`), The game's screen-space search (`1`). |
| Radius | `rt_ao_radius_cm` | 50 cm | How far the occlusion looks for nearby surfaces. The game's own uses 50 cm; at 2 m a car's cabin is dark everywhere. Range 10-200. |
| Rays per pixel | `rt_ao_rays` | 2 | The game's denoiser smooths 2. Four cost a forest 1-2 ms for no visible change. Choices: 1, 2, 4. |

**Bounce light and sky**

| Setting | Key | Default | What it does |
|---|---|---|---|
| Bounce light | `rt_gi` | On | Light bouncing off surfaces: a sunlit wall lighting the street, the road lighting a car's underside, colour bleeding between them. Off: flatter lighting, about 4-5 ms less. |
| Bounce strength | `rt_gi_strength_pct` | 100 % | How strong the bounced light is. Range 0-200. |
| Bounce range | `rt_gi_range_m` | 40 m | How far the bounce rays look for surfaces that light a point. Range 5-100. |
| Bounce resolution | `rt_gi_half` | Quarter | Half resolution is finer than the default quarter and costs more. Choices: Quarter (`0`), Half (`1`). |
| Long-range sky visibility | `rt_sky_vis` | On | How much open sky each point sees past nearby objects: the dimming under a bridge, in a tunnel or under a car roof. Off: an open-sky look under cover, about 1-3 ms less. Choices: On (`4`), Off (`0`). |
| Sky light through bounce rays | `rt_own` | On | The sky's light arrives through the open directions the bounce rays find, and glossy surfaces get the long-range sky occlusion too. |
| Glowing surfaces give light | `rt_emissive_gi` | On | Signs, screens and lit windows without a lamp of their own light what is near them. |
| Sunlight through leaves | `rt_foliage_sss` | Off | Rays that meet leaves let the sun through them, as the game's own leaves do. Off by default: about 0.5 ms in a forest for no visible change. |

### Shadows

**Sun**

| Setting | Key | Default | What it does |
|---|---|---|---|
| Ray-traced sun shadows | `rt_sun` | On | Sharp at contact, softer with distance, no shadow-map cascades or their edges. Off: the game's shadow maps. About 0.5-1 ms. |
| Terrain shadow reach | `rt_sun_terrain_m` | 100 m | Terrain farther than this along a sun ray casts no ray-traced shadow (0: any distance). Range 0-1000. |
| The game's sun shadow maps | `rt_shadow_skip` | Skipped without traffic | They are not drawn while everything that reads them is ray traced. With traffic about the game still reads them for some cars, so by default they are drawn then. Choices: Always drawn (`0`), Skipped without traffic (`1`), Always skipped (`2`). |

**Street lamps and headlights**

| Setting | Key | Default | What it does |
|---|---|---|---|
| Lamp shadows | `rt_local_shadows` | Ray traced for every light | Shadows of street lamps, headlights and other local lights. Choices: The game's shadow maps only (`0`), Ray traced where the game has none (`1`), Ray traced for every light (`2`). |
| Shadow rays per pixel | `rt_local_rays` | 2 | With 1, only the strongest light at each pixel casts a shadow: about 1 ms less at night, grainier lamp shadows. Choices: 1, 2. |

**Glass, water and smoke**

| Setting | Key | Default | What it does |
|---|---|---|---|
| Ray-traced sun shadows on them | `rt_translucent` | On | Forward-lit surfaces (glass, water, particles) take the ray-traced sun shadow too. Off: the game's shadow maps there. |
| Lamp shadow rays on them | `rt_translucent_local` | 2 | Shadow rays per pixel for lamps on glass, water and smoke. None: lamps light them unshadowed, as the game does (about 2 ms less measured). Choices: None (`0`), 1, 2. |

### Reflections

**Surfaces**

| Setting | Key | Default | What it does |
|---|---|---|---|
| Ray-traced reflections | `rt_sssr` | On | Every glossy surface reflects the scene, including what is off screen or behind other objects. Off: the game's screen-space reflections. About 2-3 ms. |
| Reflection rays | `rt_reflect_per_pixel` | Every glossy pixel | Near-mirrors only is cheaper; rougher surfaces (car paint, wet roads) then keep the game's sampling. Choices: Every glossy pixel (`2`), Near-mirrors only (`1`), The game's sample pattern (`0`). |

**Car mirrors and glass**

| Setting | Key | Default | What it does |
|---|---|---|---|
| Ray-traced car mirrors | `rt_mirrors` | On | Door and interior mirrors show a traced reflection instead of the game's coarse cubemap captured around the car. About 1.3 ms. |
| Ray-traced glass reflections | `rt_glass` | On | Smooth glass (windscreens, shop windows) reflects the traced scene instead of the game's cubemap. About 2-3 ms from the driver's seat. |
| One glass ray per 2 x 2 pixels | `rt_glass_share` | Off | A different pixel of each block traces each frame and the game's anti-aliasing blends them: 0.2-1.6 ms less, but reflections on glass look blocky while driving. |
| Lamps in glass by day | `rt_glass_cheap` (bit 1, inverted) | Off | Lamps light what glass reflects while the sun is up too. Off (default): by day only where the reflected spot sees neither sun nor sky (tunnels, car parks); in daylight their light is invisible in a 4-15 % reflection, and their loop cost up to 1.5 ms. |

**Texture detail**

| Setting | Key | Default | What it does |
|---|---|---|---|
| Sharpness at a slant | `rt_aniso` | 3 | How sharp textures stay in reflections seen at a slant (the road in the mirrors): 1 blurs them, higher keeps road markings readable but shows more grain while driving. Range 1-8. |

**Reflection capture**

| Setting | Key | Default | What it does |
|---|---|---|---|
| Cubemap around the car | `rt_cube` | The game's | The cubemap the game captures around the car (in the paint, and wherever a reflection ray finds nothing) traced instead of drawn by the game. Choices: The game's (`0`), Ray traced (`1`). |
| Capture detail | `rt_cube_div` | 4 | One ray per N x N texels of each face (lower: finer, costlier). Range 1-8. |

### Image

**Fog**

| Setting | Key | Default | What it does |
|---|---|---|---|
| Fog lighting | `rt_fog` | Ray traced, with lamps | Fog and haze lit with the ray-traced sun visibility (light shafts, shadowed fog under cover) and local lights. The game's: about 1.7 ms less. Choices: Ray traced, with lamps (`1`), Ray traced, sun only (`4`), The game's (`0`). |

**Exposure and tone**

| Setting | Key | Default | What it does |
|---|---|---|---|
| Centre-weighted exposure | `rt_meter` | On | Auto exposure metered around the centre of the view, as eyes adapt to what they look at. Off: the game's near-flat metering. |
| Tone mapping | `rt_tonemap` | Z12 Rays's local adaptation | Z12 Rays's local adaptation keeps detail in bright skies and dark cabins at once; the sliders below apply to it. Choices: Z12 Rays's local adaptation (`2`), The game's local exposure (`1`), The game's, untouched (`0`). |
| Shadow contrast | `rt_tm_shadow_pct` | 90 % | Contrast below middle grey (the game: 90 %). Range 50-100. |
| Highlight contrast | `rt_tm_high_pct` | 80 % | Contrast above middle grey (the game: 90 %). Lower keeps a sunlit street readable from a dark cabin but washes the view out. Range 50-100. |
| Local detail | `rt_tm_detail_pct` | 100 % | How strongly local detail is kept. Range 10-200. |
| Bright lights keep their colour | `rt_tm_hue_pct` | 60 % | Saturated lights brighter than the display keep their colour instead of bleaching white (100 %: flat). Range 0-100. |
| Signal red | `rt_tm_red_pct` | 0 % | Red tail, brake and traffic lights pulled toward a pure signal red (0: the game's lamp colour). Range 0-100. |

**Night**

| Setting | Key | Default | What it does |
|---|---|---|---|
| Night brightness | `rt_exp_night_cev` | +2.50 EV | Opens night scenes up (0: the game's exposure). A display in a lit room needs night brighter than a dark one. Range +0.00 to +4.00 EV (`0`-`400`). |
| Lamps bloom at night | `rt_exp_protect_pct` | 100 % | How much of the game's highlight protection fades at full night: lamps bloom instead of dimming the street around them. Range 0-100. |
| Night vision | `rt_tm_mesopic` | On | Below about 3 cd/m2 colours fade toward a bluish grey, as rods take over from cones. |

### World

**Ray-traced world**

| Setting | Key | Default | What it does |
|---|---|---|---|
| World radius | `rt_static_radius` | 1500 m | How far around the camera the world is in the ray-traced scene. Farther: distant reflections and shadows, more GPU memory, longer rebuilds. Range 1000-6000. |
| Road layer between rebuilds | `rt_road_layer` | On | Road surfaces and markings the game draws between scene rebuilds join the scene in a layer of their own (markings behind the car in the mirrors). |
| Keep roads behind the camera | `rt_static_carry` | On | Road surfaces of the last scene that the game no longer draws (behind the camera) are carried into the next one. |
| Still objects join the world | `rt_static_props` | On | Parked cars, signs and props that stand still are built into the world scene instead of every frame. |

## Other settings

These are not on the topic tabs. They go in `z12rays.conf` (the `rt_` ones can be changed on the All settings tab too).

| Key | Default | What it does |
|---|---|---|
| `rt_reflect` | `1` | The master switch. `0` keeps ray tracing off at every start; Ctrl+Alt+R switches it only for the session |
| `rt_status_log` | `0` | `1` writes the ray tracing's status every 5 s to the game's log |
| `capture` | `0` | Set it to N to save the next N frames for a bug report. See [Reporting bugs](Reporting-bugs) |
| `app` | `BeamNG.drive.x64` | The programs the layer is active for: one `app=` line each |
| `game_user_dir` | set by the installer | The game's user folder, where the menu and the ray tracing exchange their files |

## Environment variables

| Variable | What it does |
|---|---|
| `DISABLE_Z12RAYS=1` | The Vulkan loader does not load the layer at all |
| `Z12RAYS_DISABLE=1` | The layer loads but stays inactive |
| `Z12RAYS_ENABLE=1` | The layer is active for any program, not only those listed with `app=` |
| `Z12RAYS_LOG=FILE` | The layer also writes its messages to this file |

On Linux they go in the game's Steam launch options, for example `DISABLE_Z12RAYS=1 %command%`.
