The original games have an internal database for the waveforms used by channel 3, but this "wavetable" can only has 16 slots (and 13 are being used), way too few for an aspiring Game Boy chiptune artist. This tutorial explains how to add more wavetables and new music commands to let the music engine use those extra waveforms.

(Code kindly written by Rangi).

## Contents

1. [Create new music commands](#1-create-new-music-commands)
2. [Create new audio macros and variables](#2-create-new-audio-macros-and-variables)
3. [Add placeholder wavetables](#3-add-placeholder-wavetables)
4. [Add new code to read multiple wavetables](#4-add-new-code-to-read-multiple-wavetables)


## 1. Create new music commands

Our first step is to create new music commands to allow us to change wavetables on the fly while also adjusting the noetype and volume envelope. For that, let's edit [audio/engine.asm](https://github.com/pret/pokecrystal/tree/master/audio/engine.asm):

```diff
 MusicCommands:
 ; entries correspond to audio constants (see macros/scripts/audio.asm)
 	table_width 2, MusicCommands
 	(...)
 	dw Music_ToggleSFX
 	dw Music_PitchSlide
 	dw Music_Vibrato
-	dw MusicE2 ; unused
+	dw Music_WaveTable ; wavetable
 	dw Music_ToggleNoise
 	dw Music_ForceStereoPanning
 	dw Music_Volume
 	dw Music_PitchOffset
-	dw MusicE7 ; unused
-	dw MusicE8 ; unused
+	dw Music_WaveType ; wavetype
+	dw Music_WaveForm ; waveform
 	dw Music_TempoRelative ; unused
 	dw Music_RestartChannel
 	dw Music_NewSong ; new song ; unused
	(...)
 	assert_table_length $100 - FIRST_MUSIC_CMD

(...)

-MusicE2:
-; unused
-; params: 1
-	call GetMusicByte
-	ld hl, CHANNEL_FIELD2C
-	add hl, bc
-	ld [hl], a
-	ld hl, CHANNEL_FLAGS2
-	add hl, bc
-	set SOUND_UNKN_0B, [hl]
-	ret

 (...)

-MusicE7:
-; unused
-; params: 1
-	ld hl, CHANNEL_FLAGS2
-	add hl, bc
-	set SOUND_UNKN_0E, [hl]
-	call GetMusicByte
-	ld hl, CHANNEL_FIELD29
-	add hl, bc
-	ld [hl], a
-	ret

 (...)

-MusicE8:
-; unused
-; params: 1
-	ld hl, CHANNEL_FLAGS2
-	add hl, bc
-	set SOUND_UNKN_0D, [hl]
-	call GetMusicByte
-	ld hl, CHANNEL_FIELD2A
-	add hl, bc
-	ld [hl], a
-	ret

(...)

+Music_WaveType:
+; wavetype
+; params: 3
+	; wave table
+	call Music_WaveTable
+	jp Music_NoteType

+Music_WaveForm:
+; waveform
+; params: 2
+	; wave table
+	call Music_WaveTable
+	jp Music_VolumeEnvelope

+Music_WaveTable:
+; set the wave table index
+; params: 1
+	call GetMusicByte
+	and $f ; only 0-15 are valid
+	ld [wCurTrackWaveTable], a
+	ret

_PlayMusic::
; load music
	call MusicOff
+	xor a
+	ld [wCurTrackWaveTable], a
	ld hl, wMusicID
	ld [hl], e ; song number
	inc hl
	(...)
```

To explain what the new functions do in detail:

* `Music_WaveTable` is a helper function which gets the wavetbale index as an input and stores in `wCurTrackWaveTable` (we'll create it later).
 
* `Music_WaveForm` performs the tasks of two functions: changes the wavetable index by calling `MusicWaveTable` and also sets the volume envelope by calling `Music_VolumeEnvelope`.

* `Music_WaveType` is similar to `Music_WaveForm`, but after changing the wavetable index it sets the note's length _and_ the volume envelope by calling `Music_NoteType`.


## 2. Create new audio macros and variables

The next step is to create new audio macros to read the parameters our functions need. Edit [macros/scripts/audio.asm](https://github.com/pret/pokecrystal/tree/master/macros/scripts/audio.asm):

```diff
-	const unknownmusic0xe2_cmd ; $e2
-MACRO unknownmusic0xe2
-	db unknownmusic0xe2_cmd
-	db \1 ; unknown
+ 	const wavetable_cmd ; $e2
+MACRO wavetable
+	db wavetable_cmd
+	db \1 ; wavetable
 ENDM

-	const unknownmusic0xe7_cmd ; $e7
-MACRO unknownmusic0xe7
-	db unknownmusic0xe7_cmd
-	db \1 ; unknown
+	const wavetype_cmd ; $e7
+MACRO wavetype
+	db wavetype_cmd
+	db \1 ; wavetable
+	db \2 ; note_length
+	db \3 ; intensity
 ENDM

-	const unknownmusic0xe8_cmd ; $e8
-MACRO unknownmusic0xe8
-	db unknownmusic0xe8_cmd
-	db \1 ; unknown
+ 	const waveform_cmd ; $e8
+MACRO waveform
+	db waveform_cmd
+	db \1 ; wavetable
+	db \2 ; intensity
 ENDM
```

Remember we declared a WRAM label in the last step to store the wavetable index? We need to create it in [ram/wram.asm](https://github.com/pret/pokecrystal/tree/master/ram/wram.asm):

```diff
 wAudio::
 ; wChannel1 - wChannel8
 for n, 1, NUM_CHANNELS + 1
 wChannel{d:n}:: channel_struct wChannel{d:n}
 endr

-	ds 1
+wCurTrackWaveTable:: db

 wCurTrackDuty:: db
 wCurTrackVolumeEnvelope:: db
```


## 3. Add placeholder wavetables

Having an index for wavetables isn't useful if we don't have multiple wavetables to point to. For now, we need to create placeholder wavetables by first creating **audio/wave_tables.asm**:

```asm
 WaveTables:
 	dw WaveSamples
 	dw WaveSamples2
 	dw WaveSamples3
 	dw WaveSamples4
 	dw WaveSamples5
 	dw WaveSamples6
 	dw WaveSamples7
 	dw WaveSamples8
 	dw WaveSamples9
 	dw WaveSamples10
 	dw WaveSamples11
 	dw WaveSamples12
 	dw WaveSamples13
 	dw WaveSamples14
 	dw WaveSamples15
 	dw WaveSamples16
```

This is a lookup table to point to the proper wavetable we want to use by using the wavetable index stored in `wCurTrackWaveTable`. *As a side note, we can only have **up to 16 wavetables***. Don't forget to `INCLUDE` it in [audio/engine.asm](https://github.com/pret/pokecrystal/tree/master/audio/engine.asm):

```diff
 INCLUDE "audio/notes.asm"
 
+INCLUDE "audio/wave_tables.asm"
 INCLUDE "audio/wave_samples.asm"
 
 INCLUDE "audio/drumkits.asm"
```


Next, let's edit [audio/wave_samples.asm](https://github.com/pret/pokecrystal/tree/master/audio/wave_samples.asm) by adding the placeholder labels we're using in `WaveTables`:

```diff
 WaveSamples:
+WaveSamples2: 	; unused
+WaveSamples3:	; unused
+WaveSamples4:	; unused
+WaveSamples5:	; unused
+WaveSamples6:	; unused
+WaveSamples7:	; unused
+WaveSamples8:	; unused
+WaveSamples9:	; unused
+WaveSamples10:	; unused
+WaveSamples11:	; unused
+WaveSamples12:	; unused
+WaveSamples13:	; unused
+WaveSamples14:	; unused
+WaveSamples15:	; unused
+WaveSamples16:	; unused
 	; These are streams of 32 nybbles (4-bit values) used as wave patterns.
 	; Plot them as a line chart to see the wave's shape.
 	dn  0,  2,  4,  6,  8, 10, 12, 14, 15, 15, 15, 14, 14, 13, 13, 12, 12, 11, 10,  9,  8,  7,  6,  5,  4,  4,  3,  3,  2,  2,  1,  1
 	dn  0,  2,  4,  6,  8, 10, 12, 14, 14, 15, 15, 15, 15, 14, 14, 14, 13, 13, 12, 11, 10,  9,  8,  7,  6,  5,  4,  3,  2,  2,  1,  1
 	dn  1,  3,  6,  9, 11, 13, 14, 14, 14, 14, 15, 15, 15, 15, 14, 13, 13, 14, 15, 15, 15, 15, 14, 14, 14, 14, 13, 11,  9,  6,  3,  1
 	dn  0,  2,  4,  6,  8, 10, 12, 13, 14, 15, 15, 14, 13, 14, 15, 15, 14, 14, 13, 12, 11, 10,  9,  8,  7,  6,  5,  4,  3,  2,  1,  0
 	dn  0,  1,  2,  3,  4,  5,  6,  7,  8, 10, 12, 13, 14, 14, 15,  7,  7, 15, 14, 14, 13, 12, 10,  8,  7,  6,  5,  4,  3,  2,  1,  0
 	dn  0,  0,  1,  1,  2,  2,  3,  3,  4,  4,  3,  3,  2,  2,  1,  1, 15, 15, 14, 14, 12, 12, 10, 10,  8,  8, 10, 10, 12, 12, 14, 14
 	dn  0,  2,  4,  6,  8, 10, 12, 14, 12, 11, 10,  9,  8,  7,  6,  5, 15, 15, 15, 14, 14, 13, 13, 12,  4,  4,  3,  3,  2,  2,  1,  1
 	dn 12,  0, 10,  9,  8,  7, 15,  5, 15, 15, 15, 14, 14, 13, 13, 12,  4,  4,  3,  3,  2,  2, 15,  1,  0,  2,  4,  6,  8, 10, 12, 14
 	dn  4,  4,  3,  3,  2,  2,  1, 15,  0,  0,  4,  6,  8, 10, 12, 14, 15,  8, 15, 14, 14, 13, 13, 12, 12, 11, 10,  9,  8,  7,  6,  5
 	dn  1,  1,  0,  0,  0,  0,  0,  8,  0,  0,  1,  3,  5,  7,  9, 10, 11,  4, 11, 10, 10,  9,  9,  8,  8,  7,  6,  5,  4,  3,  2,  1
 	dn  2,  3,  4,  4,  5,  6,  6,  7,  8,  9,  11, 11, 12, 12, 13, 7,  7, 13, 12, 12, 11, 11,  9,  8,  7,  6,  6,  5,  4,  4,  3,  2
```

If you want to create a new wavetable, use one of the unused labels and paste it at the end of the file with your custom waveforms.


## 4. Add new code to read multiple wavetables

We have functions to load a wavetable index in a WRAM variable while also adjusting the note length and volume envelope, and also a lookup table to point to the desired table, but not a way to read the index and switch to a new wavetable. As our last step, we'll solve it by going back to [audio/engine.asm](https://github.com/pret/pokecrystal/tree/master/audio/engine.asm):

```diff
 UpdateChannels:
 	(...)
 .load_wave_pattern
 	push hl
+	; load wavetable into de
+	ld a, [wCurTrackWaveTable]
+	add a
+	ld e, a
+	ld d, 0
+	ld hl, WaveTables
+	add hl, de
+	ld a, [hli]
+	ld d, [hl]
+	ld e, a
+	; point to wavepattern in hl
 	ld a, [wCurTrackVolumeEnvelope]
 	and $f ; only 0-9 are valid
 	ld l, a
 	ld h, 0
 	; hl << 4
 	; each wavepattern is $f bytes long
 	; so seeking is done in $10s
 rept 4
 	add hl, hl
 endr
-	ld de, WaveSamples
 	add hl, de
 	; load wavepattern into rWave_0-rWave_f
 	ld a, [hli]
 	ldh [rWave_0], a
 	(...)
```


Now you just need to add extra waveforms below the 16 that already exist in the game! As Rangi explained:

> Each wave sample still has its index from 0-15, but also its table from 0-15; these combine to allow waveforms 0-255. The current wavetable defaults to 0.
>
> New commands (only for use in channel 3):
>
> - `wavetable N` sets the current wave table to N. Every `volume_envelope A, B` (`intensity X` in older versions of pokecrystal) or `notetype T, X` command will then be relative to that table.
> - `waveform N, X` is like `wavetable N` + `intensity X`.
> - `wavetype N, T, X` is like `wavetable N` + `notetype T, X`.
