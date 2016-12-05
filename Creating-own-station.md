# Step-by-step guide of creation own music station.
For this case, we will be create **second** station named "UndercoverFM".

1. Copy folder "ExampleStation" and rename as "UndercoverFM".
2. Copy all your music to "UndercoverFM\radio" folder.
3. Convert it using any MP3 to OGG converter.
4. Rename all **ogg** files as 100.ogg, 101.ogg .. 199.ogg.
5. Open file "$PREFIX$". Change contents to "FM\UndercoverStation"
6. Open "music.cpp", change classnames, paths and durations to new. (View classnames section below)
7. Open "config.cpp", change **class FM_ExampleFM** (in **CfgPatches**) to **class FM_UndercoverFM**.
8. In the same file change **name** to your station (will display at GUI). Set **trackBegin** to **100**.

# About classnames, paths and duration
**Classname:**: Must be - **radio** + trackNumber.
**Paths**: Must be - **\** + content of $PREFIX$ + **\** radio\ **yourfile.ogg"
**Duration**: You MUST change it. Otherwise it will cause premature end of track. (in seconds)
E.g: You have track 105 with duration 2:53. Your class will be
>class radio105
>{
>	duration = 173;
>	sound[] = {"\FM\UndercoverStation\radio\105.ogg", db+0, 1.0};
>};

# About sound quality.
As it radio, you can use **low** quality preset off music files (to reduce station size). I using: Quality: 0; Bitrate 16 000; Mono.

# About sound file names
So every station have self range of tracks. 
E.g: If you set **trackBegin** to 200, it will mean that station will play random music from **radio200** to **radio299**.