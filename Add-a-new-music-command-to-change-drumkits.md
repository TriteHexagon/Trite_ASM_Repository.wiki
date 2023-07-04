In this tutorial we'll implement a new command is called `noisesampleset`. It basically changes the drumkit used on the fly. For some background information, there are many different noise "notes" but each drumkit only has 12 slots, so there are multiple different drumkits to choose from. The original game has a command to set the drumkit (`togglenoise`), but using it again turns off the noise channel entirely. For compatibility reasons, it's better to create a new command to do this than change the original one.

(This code was adapted from Polished Crystal)

Edit [macros/scripts/audio.asm](https://github.com/pret/pokecrystal/tree/master/macros/scripts/audio.asm):

```diff
-	const unknownmusic0xf9_cmd ; $f9
-MACRO unknownmusic0xf9
-	db unknownmusic0xf9_cmd
+	const noisesampleset_cmd ; $f9
+MACRO noisesampleset
+	db noisesampleset_cmd
+	db \1 ; noise
 ENDM
```

Edit [audio/engine.asm](https://github.com/pret/pokecrystal/tree/master/audio/engine.asm) in these spots:

```diff
 MusicCommands:
 ; entries correspond to audio constants (see macros/scripts/audio.asm)
 	table_width 2, MusicCommands
	(...)
 	dw MusicF1 ; nothing
 	dw MusicF2 ; nothing
 	dw MusicF3 ; nothing
 	dw MusicF4 ; nothing
 	dw MusicF5 ; nothing
 	dw MusicF6 ; nothing
 	dw MusicF7 ; nothing
 	dw MusicF8 ; nothing
-	dw MusicF9 ; unused
+	dw Music_ChangeNoiseSampleSet
 	dw Music_SetCondition
 	dw Music_JumpIf
 	dw Music_Jump
 	dw Music_Loop
 	dw Music_Call
 	dw Music_Ret
 	assert_table_length $100 - FIRST_MUSIC_CMD

 (...)

-MusicF9:
-; unused
-; sets some flag
-; params: 0
-	ld a, TRUE
-	ld [wUnusedMusicF9Flag], a
-	ret
 (...)

 Music_ToggleNoise:
 ; toggle music noise sampling
 ; can't be used as a straight toggle since the param is not read from on->off 
 (...)
 .on
 	; turn noise sampling on
 	set SOUND_NOISE, [hl]
+Music_ChangeNoiseSampleSet:
 	call GetMusicByte
 	ld [wMusicNoiseSampleSet], a
 	ret
```

That's pretty much it! We are just removing an unused music command and replacing it with our new one, which reuses a piece of code from `Music_ToggleNoise` that already exists.