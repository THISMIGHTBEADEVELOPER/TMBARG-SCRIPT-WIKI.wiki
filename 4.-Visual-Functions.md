# Camera
### camera_instant_bump(intensity: float, fadeTime: float, return_to: float = 1.0)
Adds a camera bump to `vp.Camera2D`.
Sets zoom to `intensity`, tweens to `return_to` in `fadeTime` seconds
### camera_smooth_bump(intensity: float, fadeTime: float, inTime: float, return_to: float)
Adds a smooth camera bump to `vp.Camera2D`.
Tweens to `intensity` in `inTime` seconds, tweens to `return_to` in `fadeTime` seconds
# Default Background
### set_bg_cols(col1: Color, col2: Color)
Steps Background Stripes to `col1` and `col2`
### set_bg_angle(angle: Float)
Sets background angle to `angle`
### set_bg_line_count(count: Int)
Sets background line count to `count`
### set_bg_speed(speed: Float)
Sets background scroll speed to `speed`