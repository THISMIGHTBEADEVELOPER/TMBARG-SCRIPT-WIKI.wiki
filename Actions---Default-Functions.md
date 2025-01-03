_For all functions, please include the default arguments. If you do not wish to use them, put an "\_" before it_ - _EG: func on\_beat\_hit(\_beat):_

# Game
### on_create()
Called when the game scene is loaded.
### on_update()
Called when the game updates.

# Time
### on_step_hit(step: Int)
Called when `cur_step` increases.
### on_beat_hit(beat: Int)
Called when `cur_beat` increases.
### on_intro_hit(intro: Int)
Called when the intro ticks.
- intro: 0-4 (3 -> Go)
### on_song_start():
Called when the song starts.
### on_song_end():
Called when the song ends.

# Gameplay
### on_note_hit(lane: Int, sus: Bool, hit_time: Float, note_time: Float)
Called when a note is hit, either by Player or Botplay.
- lane: 0-3 depending on which note is hit.
- sus: True / False depending on if the note is a sustain.
- hit_time: Time when note is hit.
- note_time: Time when note is supposed to be hit.
### on_note_miss(lane: Int, sus: Bool)
- lane: 0-3 depending on which note is missed.
- sus: True / False depending on if the note is a sustain.