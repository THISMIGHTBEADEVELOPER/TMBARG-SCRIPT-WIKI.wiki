# Song
### `song_location`: String
Path to Current Song
### `song_name`: String
Name for folder of current song
### `song_title`: String
Name of song as set in meta
# Config
### `game_speed`: Float
Playback Speed
### `note_speed`: Float
Time for note to go to travel to strumline.
### `downscroll`: Bool
Downscroll Enabled
### `botplay`: Bool
Botplay Enabled
### `leaniency`: Float
Hit window (seconds).
### `offset`: Float
Offset in Seconds
### `note_origins`: Array of 4 `Vector2`
Positions where notes spawn from.
- Default: `Vector2(640,-128)` x4
# Game Info
### `score`: Int
Current Score
### `perf_score`: Int
Score if everything hit perfectly.
### `misses`: Int
Current Notes Missed
### `total_notes`: Int
Every note processed (If "Count Sustain Misses" disabled, sustains do not affect this variable.)
### `accuracy`: Float
Current Accuracy (0 -> 1)
### `accuracy_text`: String
Current Accuracy represented as "XX.XX%"
# Time
### `bpm`: Float
Current BPM set by meta or `set_bpm()`
### `step_time`: Float
Time for each step to take place (`((60 / bpm) / 4) / game_speed`).