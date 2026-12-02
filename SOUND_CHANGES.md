# Sound design – changes for integration

Branch `diseno-sonoro` of the fork `theXse/WhisperingWoodsxime`. Sound design by Ximena Sánchez.
This file is a handoff: it lists every code change and how the sound files are delivered, so it can be merged into the main project (by hand or by an AI assistant).

## How it works (one idea)

Every sound the game used to generate in code (`ProceduralAudio.cs`) can now be replaced by a WAV file in
`Assets/NightmareToDream/Resources/Audio/`, loaded with `Resources.Load<AudioClip>("Audio/<name>")`.
**If a file is missing, the old generated sound plays**, so nothing breaks and files can be added one by one.
The full list of file names, where each plays, and loop/one-shot/2D/3D is in `Assets/NightmareToDream/Resources/Audio/README.md`.

## Sound files are NOT in git

GitHub refuses LFS uploads on this public fork, so the WAVs travel separately (zip / Drive).
To install: copy all WAVs into `Assets/NightmareToDream/Resources/Audio/` (same folder as the README). Nothing else to configure.
Unity import: long loops (AMB_*, Waltz, DreamWaltz, Stream, Crackle, Wind) → Load Type *Streaming*; short sounds → *Decompress On Load*.

## Code changes

### New
- `Scripts/AudioHooks.cs`: small helper used by the call sites below.

### `ProceduralAudio.cs`
- `File(name)`: loads and caches `Resources/Audio/<name>`.
- `HasFile(name)`.
- `Slot(slot, fallback, fallbackPitch, out pitch, keepPitch=false)`: uses the file if it exists (at pitch 1, unless `keepPitch`), otherwise the generated fallback with its old pitch.
- `Slot(slot, fallback)`: same, for loops / no pitch.
- `Make(...)`: every generated sound first checks for a file with the same name (Heartbeat, Breathing, Wind, Crackle, etc.).
- **Variants:** `Variants(slot)` loads `<slot>_1` … `<slot>_8`. If any exist, `Slot(...)` picks one at random, never the same twice in a row, with a small pitch drift (0.96–1.04). Used by `Step_Nightmare_1..8`, `Step_Dream_1..8`.
- `HasAny(slot)` and `Pick(slot, fallback)`: same variant logic without pitch handling (used by the stalker).

### `Stalker.cs`
- Hoofbeats use `ProceduralAudio.Pick("Stalker_Hoof", ...)` → plays `Stalker_Hoof_1..6` alternating; `HoofFile` uses `HasAny`.

### `WorldState.cs`
- New nightmare ambience bed: if `AMB_Nightmare` exists it loops, volume `nightmareAmbience * fearSelf` (fades out in the dream). There was no nightmare bed before.
- Dream bed uses slot `AMB_Dream` (was the 7 s `Birdsong`).
- **Heartbeat only with fear:** optional `Heartbeat_Fear` loop. If it exists, the nightmare has no heartbeat while calm: `Heartbeat_Fear` fades in with `Fear` (smoothstep) and `Heartbeat` is muted in the woods (it is still used when falling asleep in the tower). Both share pitch (`Bpm/60`) and are kept on the same beat (`timeSamples` sync). Without the file, behaviour is unchanged.
- Footsteps use slots `Step_Nightmare` / `Step_Dream` (so the variants above apply).

### Call sites switched to named slots (one file per use)
`AmbientCalls.cs`, `Badges.cs`, `BodyBehaviours.cs`, `Firefly.cs`, `FrozenLake.cs`, `HidingSpot.cs`, `Levitatable.cs`, `Pip.cs`, `Shrine.cs`, `SpiritGuide.cs`, `TouchReactive.cs`, `TowerFlow.cs`, `Unicorn.cs`, `Wand.cs`, `WoodsFlow.cs`.
Each `PlayOneShot`/`Fx.Play` that used a shared generated clip now calls `ProceduralAudio.Slot("<Name>", <old clip>, <old pitch>, out pitch)`; slot names are listed in the README. Behaviour without files is identical to before.

## Audio constraints worth knowing (from the code)
- Nightmare: a low-pass on the player's head cuts everything above 2500 Hz (was 900) (`WorldState.nightmareLowPass`). Hiding turns the AudioListener down to 3 %.
- `Heartbeat_Fear`: exactly 1 s, one lub-dub (`Heartbeat` is 1.5 s: tower only); the code sets BPM by pitch (52→125; resting lowered from 68 to 52 for a calmer start).
- Music (`Waltz`, `DreamWaltz`): 100 BPM, 3/4 (trees sway to `DreamBpm`).
- The game is played with headphones.

## Status
Compiles? **Not yet verified in Unity** – please open the project and check the Console after merging.

## Changelog
- 2026-12-01: `Pip.cs`: optional `Pip_Mumble` loop (soft, far murmur) plays under each line for as long as it is shown; nothing happens without the file.
- 2026-12-01: Pip closer: one dry hoot `Pip_Speak` (no variants), spatial blend 0.6 → 0.2 for Speak/Hint.
- 2026-12-01: Pip louder (Speak 0.35→0.6, Hint 0.3→0.5, Arrive 0.6→0.8); Pip voice = real owl hoots (2 variants), cleaned, bigger reverb.
- 2026-12-01: tower ambience (`Crackle`) quieter: 0.18 → 0.09.
- 2026-12-01: tower: `Crackle` = Ximena's room ambience (57.6 s loop); `Wind` gusts that come and go, louder (0.07 → 0.14 in `TowerFlow.cs`).
- 2026-12-01: FIX compile error in Unity 6000.6: `AudioHooks.cs` used `GetInstanceID()` (obsolete as error) → now a `HashSet<Object>`; Grab picks a variant on every grab.
- 2026-12-01: batch: Crackle, Wind, Pip_Speak_1..3, Grab_1..2 (`AudioHooks` now uses `Pick`), Teleport, Spell_Success, IceCrack, Lake_Thaw, Calm (guided-breath swell, 8 s cycle), Levitate_Up, Levitate_Tree, AMB_Dream (Ximena's layer far away in long waves + forest air).
- 2026-12-01: dream birds (`AMB_Dream`) come in right after the flash (`dreamBirdsong * sqrt(blend)` instead of `blend²`). `Transition_ToDream` = "apparition" (Freesound, Sclolex, CC0).
- 2026-12-01: nightmare footsteps less frequent: `nightmareStride` 0.7 → 1.0 m (scene + script).
- 2026-12-01: nightmare footsteps quieter (`Step_Nightmare` volume 0.38 → 0.24).
- 2026-12-01: `WorldState.cs`: the nightmare low-pass opens slowly after the change to dream (`filterOpenSeconds` = 9 s, smoothstep), independent of the 3 s visual blend. New `Transition_ToDream` built from Ximena's bell.
- 2026-12-01: `Unicorn.cs`: as the shadow (nightmare) the unicorn's steps use the dark `Stalker_Hoof_1..6`; in the dream it keeps `Unicorn_Hoof`.
- 2026-12-01: design decision: no `Whistle_Nightmare` / `Whistle_Dream` files (the player's real whistle is the sound; a recorded one would never match). The optional hook in `BodyBehaviours.cs` stays but plays nothing. New: `Unicorn_Shadow_*` (real horse snorts/breath, slowed, reverb+delay).
- 2026-12-01: `AmbientCalls.cs`: nightmare bush rustle with files plays slower at a random speed (pitch 0.65–0.9) and quieter (0.3 instead of 0.5).
- 2026-12-01: `AmbientCalls` gaps 4–9 s → 10–20 s (dream doubles: 20–40 s); bush rustles darker (4 variants `Bush_Rustle_1..4`).
- 2026-12-01: `nightmareLowPass` 900 → 2500 Hz (scene + script default). Keeps the muffled nightmare and the opening into the dream, without flattening the sound design.
- 2026-12-01: `Shrine.cs`: with a `Rune_Place` file, the 3 runes rise a whole tone each (pitch 1, 1.12, 1.26) instead of 0.9/1.1/1.3.
- 2026-12-01: `Glowfly_Catch_1` … `_5` (designed notes, one per glowfly, played in order at pitch 1) take priority over the single `Glowfly_Catch` + scale. New `ProceduralAudio.Variant(slot, i)`.
- 2026-12-01: `Wand.cs`: with a `Glowfly_Catch` file, the 5 catches climb a major scale from the file's own pitch (1, 9/8, 5/4, 4/3, 3/2) instead of pitch 1.48–1.8.
- 2026-12-01: `Heartbeat` (now only heard when falling asleep in the tower) is 1.5 s long = 40 BPM, slower, no pitch change. In the woods it is muted while `Heartbeat_Fear` exists.
- 2026-12-01: no heartbeat while calm in the nightmare; only `Heartbeat_Fear`, fading in with fear.
- 2026-12-01: merged upstream/main (teammate update of 1 Dec, incl. audio recovery `KeepPlaying`/`AudioCheck`). Only conflict: `WoodsFlow.cs` TrueWizard line (kept the `TrueWizard` slot + the new `Badges.Award(..., true)`). File-based clips work with the recovery (they keep their data; loops via `Fx.Loop` are re-started).
- 2026-12-01: restingBpm 68 → 52 (scene WhisperingWoods + script default).
- 2026-12-01: variants for steps (8+8) and stalker hooves (6); double heartbeat (calm/fear); new AMB_Nightmare (designed in Ableton by Ximena); git no longer tracks WAVs (they go in the zip).
- 2026-11-30: file override system, 60 named slots, nightmare ambience bed, README.

### Pip_Mumble (2026-12-01)
- New `Pip_Mumble.wav`: Xime's "whispering owl" recording (Ableton), HP 120 Hz, made into a seamless 12.8 s loop (v2: Xime re-recorded it, less metallic), normalized.
- Played by `Pip.Mumble()` (already in Pip.cs) under every Pip line: loop, random start, volume 0.16, spatial 0.3, fade in/out.

### Nightmare mix after first Quest test (2026-12-01)
- `AMB_Nightmare.wav` v3: Xime's bass bed + soft saturation (harmonics so the bass reads on small speakers/headphones) + passing wind gusts that move left↔right (every ~15–22 s, reverb) + a quiet forest bed. RMS -18.6 dB (was ~-27).
- `WorldState.nightmareAmbience` 0.4 → 0.9 (the bed was ~-35 dB effective in-game: "falta un ambiente").
- Breathing no longer constant: volume follows fear (silent below fear 0.35, full at 0.8). `Breathing.wav` low-passed at 2.8 kHz (was "metallic").
- New random breathing layer `Breath_Layer.wav` (Xime's BREATHING_2, HP 120/LP 3.5 kHz, stereo). WorldState plays it now and then in the nightmare: every 10–25 s it fades in for 7–14 s from a random point of the file (stereo kept: the left↔right movement is her ping-pong delay; no code panning) (`nightmareBreathLayer` = 0.5, scaled by fearSelf). Separate from the fear-driven `Breathing` loop.

### Tower, one by one with Xime (2026-12-02)
- `Pip_Arrive.wav`: Xime's wing-flap recording (Epidemic/Ableton export), trimmed, reverb 1.8 s (wet 0.3), 3.2 s. Plays when Pip flies to the windowsill.
- `Pip_Whistle_1_1.wav`: Xime's recorded owl call (her 4th take, chosen by her), pitch -2 st, long reverb 2.6 s (4 s total). `Pip.DemonstrateWhistle` plays it; `SecondWhistle` is skipped when these exist (the old 2-note synth whistle overlapped them).
- `Candle.wav` (new slot): Xime's candle recording (her 2nd take), reverb 1.8 s. `Candle.Extinguish` plays it at pitch 1 / vol 0.45 when the file exists (before: the synth `Pop` at pitch 0.5). Flowers still use `Pop`.
- `Spell_Success.wav`: Xime's sound (was ~5.5 s), cut to 2.4 s with a 1 s fade + light reverb (1.6 s), because it repeats after every tutorial exercise.
- `Teleport.wav`: Xime's sound (was ~7.5 s), cut to its first 1.3 s (the swell) with a 0.55 s fade + light reverb, ~2.3 s total: it plays on every dream teleport.
- `Grab_1.wav` + `Release.wav`: from one Xime recording (3 takes). Grab = take 1, 0.6 s + light reverb; Release = her separate "soltar" export (0.7 s + light reverb, quieter than grab). Old Claude `Grab_2` removed (only one grab take now).
- `Spell_Shake.wav`: Xime's own sound (Ableton export, ~4 s, leading silence trimmed, normalized). Replaced Claude's whoosh options.
- `Flower.wav` (new slot): from the same Xime recording as `Candle` (her 4th take), +3 st, reverb 1.4 s. `FlowerPicker` plays it (pitch 1, vol 0.4) when you pick a flower, instead of the synth `Pop`.
- `Guide_Appear.wav`: Xime's sound (her "aparece_guia" export, 7 s), leading silence trimmed, cut to 4.5 s with a 1.2 s fade.
- New `AMB_Nightmare_Animals.wav` (120 s loop): distant animals (fox, deer, horse, birds; Freesound CC0) slowed 0.42–0.7, low-passed, each crossing left↔right with an echo on the other side, heavy reverb. WorldState plays it as another nightmare loop (`nightmareAnimals` = 0.8 × fearSelf, random start).
- `Yip.wav`, `Snort.wav`, `Chirp.wav`: real animals (fox bark, horse snort, single bird chirp; Freesound CC0) instead of the synth calls. Used by AmbientCalls (nightmare bushes, slowed) and by revealed creatures in the dream.
- AmbientCalls: nightmare bush calls 0.9 → 0.45 when the animals layer exists.
- `Levitate_Up.wav` / `Levitate_Tree.wav` v2 (more atmospheric, Xime asked): built from her Teleport swell (+3 st / -5 st, widened) + sparkles + long reverb (3 s / 4 s). Peak -10 dB on purpose ("que no sea tan fuerte").
- Meditation at the frozen river: `meditateSeconds` 3 → 10 (script default + WhisperingWoods scene), so Xime's Calm pad and the ice cracks have time to sound.
- New `Meditate_Ice.wav` (60 s loop, v5 after Xime's notes: relaxing, not dark): a few distant winter birds (1–3 chirp phrases, echo on the other side), soft frost shimmers, rare light ice tinkles, a very soft breeze, 4.5 s reverb. FrozenLake plays it while meditating (0.12 → 0.52 with progress; birds softer and first one after 5 s, v6), under the Calm pad; fades out at spring, when the full birdsong comes in.
- `IceCrack.wav`: the break at spring, made relaxing (v3): slowed 0.7, low-passed 2.2 kHz, a soft low gem chime after it, 4 s dark reverb, 2 s fade, peak -10 dB.
- Meditation softened again (v7, "suavizar todo"): `Meditate_Ice` low-passed 4.5 kHz, peaks tamed, -3 dB; `IceCrack` low-passed 3.5 kHz, -4 dB.
- `TrueWizard.wav` final: Epidemic Sound "Magic, Spell, Nostalgic Ethereal Stinger" (chosen and downloaded by Xime with her Epidemic license), leading silence trimmed, slight stereo widening, light reverb, 2.5 s fade, peak -10 dB.
- `Stream.wav` (lake after spring) is now a full ambient, 60 s loop: gentle river + spring forest (birds far) + leaves, both drifting left↔right, plus a low base made from Xime's Calm pad (one octave down, low-passed) so it blends with her music; 3 s reverb, ~-26 dB RMS; v2: river 10 dB lower and darker (Xime: "muy fuerte el río"). Sources: Freesound CC0.
