# Godot Skydome

![Screenshot 1](docs/screenshots/screenshot2.jpg)
![Screenshot 2](docs/screenshots/screenshot3.jpg)
![Screenshot 3](docs/screenshots/screenshot1.jpg)

## Features

* time of the day
* day of the year
* the sun, the moon with its phase and the stars where they stand for the year, the day, the
  latitude and the longitude
* sun and moon discs
* stars
* clouds
* rainbow
* atmosphere scattering
* screen space lightshafts (for sun and moon)
* environment control (light, fogs)

## Assumptions

* artistic appearance over physical correctness
* as low gpu cost as possible
* ease of use
* part of bigger ecosystem

## Usage

* Add Skydome node to the 3D scene
* Add DirectionalLight3D and WorldEnvironment
* Create Environment in WorldEnvironment
* Setup Skydome's paths to DirectionalLight3D and WorldEnvironment
* Enable the plugin: it adds the `SkydomeServer` autoload

![Usage Screenshot](docs/screenshots/usage1.jpg)

## The server and the node

`SkydomeServer` (an autoload) draws the skies, each by its RID, as `RenderingServer` keeps the
lights a `Light3D` sets: a `SkydomeSky` per RID, bound to a `WorldEnvironment` and a light
(`skydome_bind()`), with its parameters set by name (`skydome_set_param(rid, name, value)`).

The `Skydome` node is the sky in the scene: it keeps the parameters it is tuned with in the inspector,
saved with the scene, and sets them on its sky (`get_rid()`). What a game and its weather set as they
go they set on the sky past the node - `SkydomeServer.skydome_set_param()`, or
`Skydome.set_sky_param()` where only the node is known - so it is drawn, in the editor too, and never
saved; a parameter set on the node anew takes the place of theirs, and `param_changed` tells them to
set theirs again. A node with no paths is bound by whoever owns its sky (`skydome_bind()`).

## The light and its shadows

Godot keeps a directional light's shadow cascades still while the camera moves, not while the light
turns: every turn moves the shadow map's texels and the shadow edges jump. A sky whose time is set
a few times a second turns its light as often, and the shadows shimmer although the sun moved by a
fraction of a degree. `light_update_mode` says when the light turns; the sky, the light's colour and
its energy follow every change of the time whatever it says:

* `CONTINUOUS` (default) - with every change of the time
* `STEPPED` - to the time rounded down to `light_update_step_seconds`
* `MANUAL` - only when asked: `SkydomeServer.skydome_update_light(rid)` (`Skydome.update_light()`),
  which turns the light to the time drawn in any mode, or `apply_now()`

The sun shafts follow the sun or the moon drawn, not the light.

## Clouds of your own

Skydome draws its own clouds (`clouds_2d.gdshaderinc`, the `clouds_*` properties). Another kind of
clouds is a `SkydomeClouds` resource set as `Skydome.clouds_renderer`:

* `get_sky_shader()` - a sky shader with the clouds between the sky's two includes:

      shader_type sky;
      #include "res://addons/gnd_skydome/sky_common.gdshaderinc"
      // the clouds' uniforms and
      // vec4 clouds(vec3 dir, vec2 pixel, float day_blend, float sunset_blend)
      // - their colour premultiplied by how much they cover (alpha); sunset_blend is the
      // sunset as much as the cover shows it, nothing of it under a heavy one
      #include "res://addons/gnd_skydome/sky_atmosphere.gdshaderinc"

  With `#define CLOUDS_HALF_RES` (and `render_mode use_half_res_pass`) the clouds are drawn in
  Godot's half resolution pass
* `setup()`, `sync()`, `process()` - their uniforms on the sky's material: once, as the sky's state
  changes, each frame
* `get_cover()` - how much of the sky they cover, which the light, the fog and the sun shafts follow;
  `get_storm_darkening()` - how much darker a storm's clouds make it; `get_light_occlusion_share()` -
  how much of the light the cover takes away, less where their own shadows on the ground do
* `get_compositor_effects()` - effects they bring (their shadows on the ground, ...)

Skydome tells them what they need of the sky: `get_day_blend()`, `get_sunset_blend()`,
`get_sky_overcast()`, `get_sun_direction()`, `get_moon_direction()`, `get_cloud_wind_direction()`,
`get_cloud_wind_speed()`, `get_cloud_motion_time()`, `get_rendered_total_hours()`, `get_camera()`,
`get_light()`, `get_environment()`, `get_sky_material()`.

## Overcast

How overcast the sky is (`get_sky_overcast()`) is the clouds' cover, a storm's darkening and
`weather_overcast` - what a weather makes of it besides the clouds drawn: the rain or the snow
falling, their haze. A heavy cover greys the sunrise and the sunset out: the sky turns to
`shader_overcast_sky_color`, the clouds, the light, the ambient and the fog take the sunset's
colours only as much as the cover breaks, and a band of it stays low on the sun's side while the
cover is not whole.

## Below the horizon

The sky draws the sun, the moon and the stars on its whole sphere, under the horizon too, where the
ground hides them in a scene that has one. Where nothing covers the lower half of the sky - through
a see-through water with no bed under it, for one - a set moon is seen there. The project setting
`gnd_skydome/sky/show_below_horizon` (`true` by default) turned off cuts their disks and the stars
by the horizon and fades their glows out just under it - the sea's horizon as the camera sees it,
lower by its dip the higher the camera stands (the world's Y taken as the height over the sea).
A scene that draws its ground only so far turns on the Skydome's `shader_ground_visible`: the sky draws the
ground under that horizon too (the haze over it), so they set behind it, not in the air over the scene's edge.

## Behind the clouds

A cloud in front of the sun takes `clouds_sun_occlusion` of its disk's and halo's light, and makes them softer and
wider by `clouds_sun_softness` (0 by default: as sharp as in a clear sky) - behind a heavy cover the sun is a blurred
bright patch, not a disk. A heavy cover hides it as a cloud in front of it does, wherever it stands: the clouds thin
out towards the horizon, and a low sun shone through them.

What the clouds take of the sun's light (`clouds_light_occlusion`) they give back as ambient light by
`clouds_light_diffusion` (0 by default), as it fell on a level ground: the thicker the cover, the dimmer the lit sides
and the lighter the shaded ones - the light goes diffuse, and the contrast falls.

## Tests

GUT tests in `addons/gnd_skydome/tests`, run in the demo project (GUT is the `vendor/gut` submodule):

    godot --headless --path demo --import
    godot --headless --path demo -s res://addons/gut/gut_cmdln.gd -gexit

## License

Copyright (c) 2026 Marcin Nowak, published as GamesNotDeveloped.

Godot Skydome is licensed under the Mozilla Public License 2.0 (`LICENSE`). A release's zip carries
it in `addons/gnd_skydome/LICENSE`.
