# CHP Format

CHP _(**CH**ara **P**omyu?)_ files are used to display animated characters in PMS-supported applications.

Currently, only two applications utilize CHP files: [FeelingPoMu2nd](https://web.archive.org/web/20231230150503/https://pmcc.nekokan.dyndns.info/) (outdated) and [beatoraja](https://github.com/exch-bms2/beatoraja).

## Format

All commands begin with a `#` symbol + the name of the command, and then followed by the value(s) needed. All commands and their value(s) must be separated by tabs (`\t`), and any empty values will be ignored.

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

All commands and their values are always case-insensitive. This also applies for rect entries & file names (this will be explained in further detail later). For example, all of these are legal, and are treated as the same command :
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

Examples :
```
#Artist	リュウコ
```
```
#Artist	リュウコ／キャラデザイナー：ミー
```

## Bitmaps

Image files referenced for a character's animations.

Because BMP files do not contain alpha channels, some images will select a pixel on the very bottom-right to be used as that image's color key, assuming `#AutoColorSet` is included in the file (CharFace and SelectCG will always use R0,G0,B0 regardless). However, if `#AutoColorSet` is missing, the program will assume that the color key is set to R0,G0,B0. There are no commands for manually setting the color key.

While PNG files are supported (this must be toggled in FeelingPomu2nd), the color key behavior has not yet been explored.

It is unknown how PNG files are treated in FeelingPomu2nd or beatoraja, but they very likely follow the same rules as BMP files. Whether a PNG file's alpha channel is accounted for is currently a mystery, however. There are currently no known characters that use PNG files for textures.

### #CharBMP

Color Set Type : Auto

The primary image file used for a character. This image is referenced by `#Patern` and `#Layer` when displaying animation. The file path given can be case-insensitive.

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

FeelingPomu2nd have hard-coded rects for these portraits: `x0,y0,w256,h256` for upper-body portrait, and `x320,y0,w320,h480` for full-body portraits. However, beatoraja includes extra commands for changing rect coordinates. (See also: `#CharFaceUpperSize` and `#CharFaceAllSize`)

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

Unlike the other Bitmap commands, there is no `#SelectCG2P` command available in FeelingPomu2nd (however, this command was added in beatoraja). It's assumed that any filename passed into `#SelectCG` must include `1p` in its file name if 2P palette is supported, so that `1p` can automatically be replaced with `2p`. Despite this, some characters with 2P palettes will only have their 1P icon.

Example :

```
#SelectCG	char-select-1p.bmp
```

### #SelectCG2P

Similar to `#SelectCG`, but is used for a character's 2P palette.
This command does not exist in FeelingPomu2nd. Instead, this command was added to beatoraja.

Example :
```
#SelectCG2P	char-select-2p.bmp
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

Determines the hexadecimal base size, which controls how many rects can be used. The default value is 16 (16^2 -> 256 max rects).

Example :

```
#Data	16
```

# Sources

Documentation on the CHP file format, as well as the creation of CHPEditor itself, would not be possible without the previous documentation created several years ago, now preserved by The Internet Archive. There is still more research to be done.

Colorful Canvas Series Portal : https://web.archive.org/web/20231230150503/https://pmcc.nekokan.dyndns.info/

Story of Namidaame - Pomyu Chara Creation Course Part I : https://web.archive.org/web/20220812155722/http://storyof.namidaame.com/yy_pce.htm

Story of Namidaame - Pomyu Chara Creation Course Part II : https://web.archive.org/web/20220812151526/http://storyof.namidaame.com/yy_tec.htm

Yukiiro's Pomyu Chara Webpage : https://web.archive.org/web/20151004013142/http://yukiiro.info/pomu/

beatoraja's Pomyu Chara loader Java file : https://github.com/exch-bms2/beatoraja/blob/master/src/bms/player/beatoraja/skin/PomyuCharaLoader.java