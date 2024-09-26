**THIS PAGE NEEDS TO BE UPDATED!!!**

Lots of new information has been discovered, and the current information is a mess to read. This page will be rewritten once I have the time to do so.


***


# CHP Format

CHP _(**CH**ara **P**omyu?)_ files are used to display animated characters in PMS-supported applications.

Currently, only two applications utilize CHP files: [FeelingPoMu2nd](https://web.archive.org/web/20231230150503/https://pmcc.nekokan.dyndns.info/) (outdated) and [beatoraja](https://github.com/exch-bms2/beatoraja) (partial support).

_**This documentation is still a work in progress. Some information will be missing or potentially incorrect.**_

## Format

All commands begin with a `#` symbol + the name of the command, and then followed by the value(s) needed. All commands and their value(s) must be separated by tabs (`\t`) or whitespace (`' '`), and any empty values will be ignored.

In addition, comments can be added to a CHP file. All comments must begin with `//`, and any text written after until the next newline will not be parsed.

Example :
```
// ------------------------
#CharName	Chara Name
#Artist	リュウコ
// ------------------------
#CharBMP	char-bmp-1p.bmp
#CharFace	char-face-1p.bmp
#SelectCG	char-select-1p.bmp
#CharTex	char-tex-1p.bmp
// ------------------------
```

All commands and their values are always case-insensitive. This also applies for rect entries (except for higher Data values (beatoraja only?)) & file names. For example, all of these are legal, and are treated as the same command :
```
#CharName	Chara Name
#charname	Chara Name
#CHARNAME	Chara Name
```

# Commands

## Chara Info

Text-based information about a character and its creator(s).

### #CharName

Specifies the name of the character. This text value rarely appears, and the character's Name Image is displayed instead.

Example :
```
#CharName	太郎
```

### #Artist

Specifies the creator(s) of the character. This usually includes the name of the animator, as well as anyone who assisted in this character's creation/animation (if applicable).

Example :
```
#Artist	リュウコ
```

## Bitmaps

Image files referenced for a character's animations.

Because BMP files do not contain alpha channels, some images will select a pixel on the very bottom-right to be used as that image's color key, assuming `#AutoColorSet` is included in the file. However, if `#AutoColorSet` is missing, the program will assume that the color key is set to R0,G0,B0 (NOTE: CharFace will always use R0,G0,B0 and SelectCG will always use R0,G0,B0,A0 regardless). There are no commands for manually setting the color key.

PNG files are also supported on FeelingPomu2nd, but the alpha channel is not supported. Beatoraja is able to support both files, and has no issue supporting the PNG's alpha channel.

All file paths given are case-insensitive.

### #CharBMP

Color Set Type : Auto

The primary image file used for a character. This image is referenced by `#Patern` and `#Layer` when displaying animation.

Example :

```
#CharBMP	char-bmp-1p.bmp
```

### #CharBMP2P

Similar to #CharBMP, but is used for a character's 2P palette. If this value exists, a 2P variant of this character will be made selectable in-game.

Example :

```
#CharBMP2P	char-bmp-2p.bmp
```

### #CharFace

A 640x480 texture which displays a character's upper-body portrait and full-body portrait. These portraits typically appear during character selection & song options in FeelingPomu2nd.

FeelingPomu2nd have hard-coded rects for these portraits: `x0,y0,w256,h256` for upper-body portrait, and `x320,y0,w320,h480` for full-body portraits.

Example :

```
#CharFace	char-face-1p.bmp
```

### #CharFace2P

Similar to #CharBMP, but is used for a character's 2P palette. 

Example :

```
#CharFace2P	char-face-2p.bmp
```

### #SelectCG

The miniature player icon that displays during character selection in FeelingPomu2nd.

Unlike the other Bitmap commands, there is no `#SelectCG2P` command available in FeelingPomu2nd.

Example :

```
#SelectCG	char-select-1p.bmp
```

### #CharTex

The secondary image file used by a character. Unlike `#CharBMP`, this image file is used exclusively by `#Texture`. 

Example :

```
#CharTex	char-tex-1p.bmp
```

### #CharTex2P

Similar to `#CharTex`, but is used for a character's 2P palette.

Example :

```
#CharTex2P	char-tex-2p.bmp
```

## Chara Settings

Various settings for how character animations should be handled and displayed.

### #AutoColorSet

Determines if a character's spritesheets should use a color key for transparency, via. selecting the bottom-right pixel of each spritesheet. If this command is excluded from the CHP file, the color key will default to R0,G0,B0 (black). This command does not affect the color key for CharFace & SelectCG.

Example :

```
#AutoColorSet
```

### #Anime

Sets the default animation framerate in milliseconds. 

Example :

```
#Anime	50	// 50ms is 0.05 seconds per frame, aka. 20fps
```

### #Size

Sets the character's resolution in pixels. The values set the character's width and height, respectively. 167x271 is the standard resolution, but any value is possible.

Example :

```
#Size	167	271
```

### #Wait

Set's the character's Idle animation loop count, before determining which animation to switch to based on the user's performance.

Example :

```
#Wait	1
```

### #Data

Determines the hexadecimal base size, which controls how many rects can be created. The default value is 16 (16^2 -> 256 max rects).

Example :

```
#Data	16
```

## Animation Data

### #00~#FF

Each entry contains a Rect (x, y, width, height), which determines which portion of the bitmap to display when called, or where to position/scale that portion of the bitmap when called. The maximum number of rects that can be created are determined by the value of `#Data` powered by 2. By default, 256 (16^2) total Rects can be created.

Note that `#00` and `#01` are used for Name Image and Background respectively (but you can still use these values in your animations). Outside of this, `#02`~`#FF` can be used for anything.

These entries are case-insensitive, but it's undetermined whether this behavior changes when a higher `#Data` value is introduced. This might be the case in beatoraja, but more research needs to be done.

Example :

```
#00	1	1633	131	29
// Assuming this file follows standard FeelingPomu2nd sizes, 131x29 is the standard resolution for name images
#01	1	1	167	271
// Assuming this file follows standard FeelingPomu2nd sizes, 167x271 is the standard resolution for background

#02	169	1	167	271
#03	337	1	167	271
#04	505	1	167	271
#05	673	1	167	271
#06	841	1	167	271
#07	1009	1	167	271
#08	1177	1	167	271

#09	1	273	167	271
#0A	169	273	167	271
#0B	337	273	167	271
#0C	505	273	167	271
#0D	673	273	167	271
#0E	841	273	167	271
#0F	1009	273	167	271
#10	1177	273	167	271
```

However, legacy Pomyu Charas only use integers to register Rect entries, despite their animations still calling for hexadecimal values. This means that legacy Pomyu Charas can only use up to 100 Rects (`#00`~`#99`) no matter what.

### #Flame

Overrides `#Anime` for the specified animation. (This command name is a misspelling of "Frame".)

Example :

```
#Flame	14	75	// Set State 14 (Dance) animation speed to 75ms per frame
```

### #Loop

Determines at which frame to begin looping the rest of the specified animation. This command only applies to animations that are intended to constantly play, such as clear animations (Lose/Win/Fever Win), Ojama/Disturb animations, and Dance animation.

Example :

```
#Loop	15	9	// Loop from frame #9 onwards
```

## Timeline Data

These commands will display frames based on the data entries listed. Each data entry is marked as one keyframe, and multiple are combined to display an animation.

When `--` is included as a keyframe, this will interpolate the two keyframes between it. More `--` entries will increase the duration of that interpolated animation.

While CHPEditor is able to accommodate, all values for a specified animation must have equal frame counts. While this behavior hasn't been examined in FeelingPomu2nd, mismatched frame count can cause a character to fail to load on beatoraja.

None of these commands are explicitly required, and an animation can have no keyframes at all.

### #Patern

The first and most basic animation command. The first value takes the animation ID, and the second value only takes rects. `#Patern` does not allow for offsetting, scaling, rotating, or opacity. Unlike the other commands, only one `#Patern` can be used per animation.

Everything drawn in `#Patern` can not cross the boundaries set by `#Size`, and are cropped accordingly if they exceed the character's size.

`#CharBMP` is used for this command.

(This command name is a misspelling of "Pattern".)

Example :

```
#Patern	1	0203040506070809	// Uses entries #02, #03, #04, #05, #06, #07, #08, and #09
```

### #Texture

The second and most advanced animation command, drawn on top of `#Patern`. The first value takes the animation ID, the second value takes rects, the third value takes rects as offsets/scales, and the fourth/fifth values take alpha/angle respectively.

`#CharTex` is used for this command.

For the third value, the x/y position of a Rect is used to offset the position of a texture, while the difference in its width/height relative to the rect specified in the second value is used to scale said texture.

Example :

```
#Texture	07	101010101010	C0C0C0C0C0C0
// Assuming #10 was set to (1,1,100,100) and #C0 was set to (-12,-24,150,150), this texture would draw at x:-12,y:-24 (relative to chara position) and be scaled to 150% of its original size.
```

For the fourth value, `00` through `FF` in hexadecimal value determines the opacity of the frame being drawn, regardless of `#Data` settings. 

This value is optional, and can be left blank. However, if Angle is used, you must set the alpha value.

Example :

```
#Texture	07	101010101010	C0C0C0C0C0C0	00--FFFF--00
// This texture will fade from transparent to opaque, and back to transparent.
```

For the fifth value, `00` through `FF` in hexadecimal value determines the angle of the frame being drawn, regardless of `#Data` settings. The angle is determined using this math: (x * (360/256)). It's important to note that `FF` does not equal 360°, but instead equals 358.59375°. Use `00` for a 0°/360° angle instead.

This value is optional, and can be left blank.

Example :

```
#Texture	07	101010101010	C0C0C0C0C0C0	00--FFFF--00	00--------80
// This texture will rotate from 0° to 180°.
```

Unlike `#Patern` and `#Layer`, `#Texture` is allowed to cross the boundaries set by `#Size`, and can be positioned anywhere on the screen, relative to the character's position on the screen.

### #Layer

The final and somewhat advanced animation command, drawn on top of `#Patern` and `#Texture`. Behaves similarly to `#Texture`, but lacks alpha/angle support, and can not cross the boundaries set by `#Size`.

`#CharBMP` is used for this command.

Example :

```
#Layer	06	B0B1B2B3B4B5B6B7	FFFFC4C5C6C7FFFF
```

## Beatoraja Exclusive Commands

Pomyu Chara support was added to beatoraja on Feburary 2018, and with it came a few new commands. However, there has been no sight of any Pomyu Charas making use of these commands, primarily due to a lack of recently created Pomyu Charas ever existing (or may be unknown at this time).

These commands have not been researched, mainly due to a lack of beatoraja skins and characters that make researching these behaviors possible. Everything listed below is speculated behavior.

### #SelectCG2P

Similar to `#SelectCG`, but is used for a character's 2P palette.

Example :
```
#SelectCG2P	char-select-2p.bmp
```

### #CharFaceUpperSize / #CharFaceAllSize

Overrides the default, hard-coded rects for `#CharFace`.

Example :

```
#CharFaceUpperSize	0	0	320	320
#CharFaceAllSize	320	0	480	640
```

### #Frame

Alternate command name for `#Flame`.

### #Pattern

Alternate command name for `#Patern`.

***


# Sources

Documentation on the CHP file format, as well as the creation of CHPEditor itself, would not be possible without the previous documentation created several years ago, now preserved by The Internet Archive. There is still more research to be done.

Colorful Canvas Series Portal : https://web.archive.org/web/20231230150503/https://pmcc.nekokan.dyndns.info/

Story of Namidaame - Pomyu Chara Creation Course Part I : https://web.archive.org/web/20220812155722/http://storyof.namidaame.com/yy_pce.htm

Story of Namidaame - Pomyu Chara Creation Course Part II : https://web.archive.org/web/20220812151526/http://storyof.namidaame.com/yy_tec.htm

Yukiiro's Pomyu Chara Webpage : https://web.archive.org/web/20151004013142/http://yukiiro.info/pomu/

beatoraja's Pomyu Chara loader Java file : https://github.com/exch-bms2/beatoraja/blob/master/src/bms/player/beatoraja/skin/PomyuCharaLoader.java