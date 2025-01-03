_Extra Stuff Included_
# Camera
### camera_instant_bump(intensity: float, fadeTime: float, return_to: float = 1.0)
Adds a camera bump to `vp.Camera2D`.
Sets zoom to `intensity`, tweens to `return_to` in `fadeTime` seconds.
### camera_smooth_bump(intensity: float, fadeTime: float, inTime: float, return_to: float)
Adds a smooth camera bump to `vp.Camera2D`.
Tweens to `intensity` in `inTime` seconds, tweens to `return_to` in `fadeTime` seconds.
# Forced Skin Changes
### change_noteskin(skin_path: String, local: Bool)
Switches notes to provided skin path (Current Song Path + `skin_path` if `local` = `true`)
#### Gets Textures From:
- Regular Notes: `skin_path` / 1-8`.png` (1-4 Regular, 5-8 Sustain)
- Strumline Notes: `skin_path` / `STRUM_`1-4`.png`
- Press Notes: `skin_path` / `PRESS_`1-4`.png`
- Confirm Notes: `skin_path` / `HIT_`1-4`.png`
### change_ratings(ratings_path: String, local: Bool)
Switches ratings to provided ratings path (Current Song Path + `ratings_path` if `local` = `true`)
#### Gets Textures From:
- 1-4.png (1 = Perfect, 4 = Bad)
### change_intro(intro_path: String, local: Bool, vis: Bool = true, sfx: Bool = true)
_Only works if called from `on_create()`_
- Switches Intro to provided intro path (Current Song Path + `intro_path` if `local` = `true`)
- Switches textures if `vis`
- Switches sounds if `sfx`
#### Gets Textures From:
- 3.png, 2.png, 1.png, Go.png
#### Gets SFX From:
- 3.ogg, 2.ogg, 1.ogg, Go.ogg
### change_font(font_path: String, local: Bool)
Switches Default UI Font to provided font path (Current Song Path + `font_path` if `local` = `true`)
# Shorthand Functions
### screen_center(obj: Node, where: String)
`where` = "x", "y" or "xy"
- Moves object to screen center x if `where` = x or xy
- Moves object to screen center y if `where` = y or xy
### flip_y(obj: Node):
Flips y value on `obj`. Useful for switching depending on scroll value.
### time_convert(time: Float)
Returns MM:SS from `time` (seconds)
### change_bpm(new_bpm: Float)
- Changes `step_time` and `bpm` depending on `change_bpm`
- Does not affect note spawning times
### color_rgb(r: Int, b: Int, g: Int, a: Float = 1)
- Returns 0-255 RGB color in Godot Format (0 - 1 instead of 0 - 255)
- Alpha (`a`) remains as 0-1.