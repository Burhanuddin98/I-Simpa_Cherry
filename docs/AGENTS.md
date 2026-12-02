# I-Simpa Cherry for AI agents

You can run a whole room-acoustics job with `simpa.exe`, which sits beside `app.exe`:
`%LOCALAPPDATA%\Programs\I-Simpa Cherry\simpa.exe`. Each step answers in a few lines. Read them;
do not read project or result files, which are large.

## A job, start to finish

```
simpa new room.stl room.simpa                      # import, unit guessed, groups found, repaired, checked
simpa materials carpet concrete                    # search the library; prints ids
simpa set-material room.simpa Floor ptb_0116       # group by name, number, "unassigned" or "all"
simpa set-material room.simpa unassigned ptb_0341
simpa add-source room.simpa 4.5 1.0 1.5            # x y z in metres, z up, inside the room
simpa add-receiver room.simpa 4.5 5.5 1.2
simpa simulate room.simpa --particles 2000000 --receiver-radius 0.5
```

`simulate` prints, per receiver and octave band, T30, EDT, C80, D50, SPL and Eyring's T30; the STI; the
DIN 18041 targets T_soll for groups A1 to A4 at the room's volume, and per receiver whether the T30 at
500 Hz to 1 kHz is within, above or below each target's +/-20 % band; and `flag:` lines. Its first line names
the run folder; `simpa summary <run-folder>` prints the same again.

## Rules that save you a retry

- Model files: STL, OBJ or PLY from SketchUp, Rhino, Blender, Revit. SketchUp's own `.skp` is not read;
  export STL or OBJ. `--unit auto` (default) picks the unit that makes the model a room; check the size it
  prints. Use `--up y` if the model was drawn Y up.
- `new` repairs what modellers leave: furniture standing on the floor or against a wall is moved 10 mm
  clear, a column between floor and ceiling is shortened 10 mm at each end, seams up to 2 mm are closed.
  If it still says `model check REFUSED`, the reasons follow; the model needs fixing in the modeller.
- Every group needs a material before `simulate`. `simpa groups room.simpa` shows which are UNASSIGNED.
- Material ids: `ptb_NNNN` (PTB's database, 2,547 materials), `bras_*` (BRAS benchmark rooms), `ref_N`
  (I-Simpa's "N% absorbing" presets). Search in English words: carpet, plaster, concrete, glass, ceiling
  tiles (listed as "lay-in"), seats, curtain, wood, panel. With no entry holding every word, it shows those
  with the most. Library materials that give no scattering get 0.3 (Lambert).
- Positions must be inside the room's air, away from objects; `new` and `groups` print the room's extent
  and where each object group spans (desks, tables, a balcony). Typical:
  source at 1.5 m (a talker), receivers at 1.2 m (seated ears), 1 m or more from walls.
- Quality: `--particles 2000000` for a report (about a minute on an NVIDIA laptop GPU for 180 m3; more
  for large halls); the default 150,000 is for a first look. Without a usable NVIDIA GPU it runs on the CPU.
- `~` after a value: its Monte-Carlo range is wider than a listener could tell apart. More particles or a
  larger `--receiver-radius` (0.5 to 1 m, kept inside the room) narrow it. `NE`: not evaluable.
- `flag: check this result`: T30 is more than twice Eyring's estimate at 500 Hz to 2 kHz. Real rooms with
  absorption on one surface (an absorbing ceiling) do run above Eyring; report it, do not hide it.
- To compare options (a new ceiling, panels on a wall), copy the project file, change one material in the
  copy, `simulate` both, and compare the two summaries.

## What to report

Quote the numbers `simulate` prints, with the receiver, band and particle count. Say that they are
simulated with I-Simpa's SPPS solver, not measured; a calibrated or measured room is stronger evidence.
