The original games have an internal database for the waveforms used by channel 3, but this "wavetable" only has 16 slots, way too few for an aspiring GameBoy chiptune artist. This tutorial explains how to add more wavetables and new music commands to let the music engine use those extra waveforms.

(Code kindly written by Rangi)

Edit **audio/engine.asm**:

```diff
dw Music_ToggleSFX ; sound on/off
dw Music_SlidePitchTo ; pitch wheel
dw Music_Vibrato ; vibrato
- dw MusicE2 ; unused
+ dw Music_WaveTable ; wavetable
dw Music_ToggleNoise ; music noise sampling
dw Music_Panning ; force panning
dw Music_Volume ; volume
dw Music_Tone ; tone
- dw MusicE7 ; unused
- dw MusicE8 ; unused
+ dw Music_WaveType ; wavetype
+ dw Music_WaveForm ; waveform
dw Music_TempoRelative ; global tempo
dw Music_RestartChannel ; restart current channel from header
dw Music_NewSong ; new song

(...)

- MusicE2: ; e8873
- MusicE7: ; e88f7
- MusicE8: ; e891e
MusicEE: ; e883e
MusicF1: ; e8780
MusicF2: ; e8780

(...)

+ Music_WaveType:
+ ; wavetype
+ ; params: 3
+	; wave table
+	call Music_WaveTable
+	; note length
+	call GetMusicByte
+	ld hl, Channel1NoteLength - Channel1
+	add hl, bc
+	ld [hl], a
+	; intensity
+	jr Music_WaveForm.intensity

+ Music_WaveForm:
+ ; waveform
+ ; params: 2
+ 	; wave table
+ 	call Music_WaveTable
+ .intensity:
+	; intensity
+	;	hi: pressure
+	;	lo: velocity
+	call GetMusicByte
+	ld hl, Channel1Intensity - Channel1
+	add hl, bc
+	ld [hl], a
+	ret

+ Music_WaveTable:
+ ; set the wave table index
+ ; params: 1
+	call GetMusicByte
+	and $f
+	ld [wCurTrackWaveTable], a
+	ret

_PlayMusic:: ; e8b30
; load music
	call MusicOff
+	xor a
+	ld [wCurTrackWaveTable], a
	ld hl, MusicID
	ld [hl], e ; song number
	inc hl
```
If you have the music player on your repository, make the following change:

```
ReloadWaveform::
    ; called from the music player
+    ; hl = (([wCurTrackWaveTable] << 4) | [wCurTrackIntensity]) << 4
+    ; (each wavepattern is $f bytes long, so seeking is done in $10s)
	ld a, [wCurTrackIntensity]
-	and $f ; only NUM_WAVEFORMS are valid
+	and $f
+	swap a
	ld l, a
-	ld h, 0
-	; hl << 4
-	; each wavepattern is $f bytes long
-	; so seeking is done in $10s
- rept 4
- 	add hl, hl
- endr
+	ld a, [wCurTrackWaveTable]
+	and $f
+	ld h, a
	ld de, WaveSamples
	add hl, de
```

Edit **macros/scripts/audio.asm**:

```diff
- 	enum unknownmusic0xe2_cmd
- unknownmusic0xe2: MACRO
-	db unknownmusic0xe2_cmd
-	db \1 ; unknown
+ 	enum wavetable_cmd
+ wavetable: MACRO
+ 	db wavetable_cmd
+ 	db \1 ; wavetable
ENDM

- 	enum unknownmusic0xe7_cmd
- unknownmusic0xe7: MACRO
- 	db unknownmusic0xe7_cmd
- 	db \1 ; unknown
+ 	enum wavetype_cmd
+ wavetype: MACRO
+	db wavetype_cmd
+	db \1 ; wavetable
+	db \2 ; note_length
+	db \3 ; intensity
ENDM

- 	enum unknownmusic0xe8_cmd
- unknownmusic0xe8: MACRO
- 	db unknownmusic0xe8_cmd
- 	db \1 ; unknown
+ 	enum waveform_cmd
+ waveform: MACRO
+ 	db waveform_cmd
+ 	db \1 ; wavetable
+ 	db \2 ; intensity
ENDM
```

Edit **ram/wram0.asm**:

```diff
Channel7:: channel_struct Channel7
Channel8:: channel_struct Channel8

-	ds 1 ; unused
+ wCurTrackWaveTable:: ds 1

wCurTrackDuty:: ds 1
wCurTrackIntensity:: ds 1
```

Now you just need to add extra waveforms below the 16 that already exist in the game! As Rangi explained:

> Each wave sample still has its index from 0-15, but also its table from 0-15. These combine to allow waveforms 0-255. (However, the music player's VRAM only has room to display 39.)

> The current wavetable defaults to 0.

> New commands (only for use in channel 3):

> - `wavetable N` sets the current wave table to N. Every `intensity X` or `notetype T, X` command will then be relative to that table.
> - `waveform N, X` is like `wavetable N` + `intensity X`.
> - `wavetype N, T, X` is like `wavetable N` + `notetype T, X`.
