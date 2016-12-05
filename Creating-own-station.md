# Step-by-step guide to create an own music station.
In this case, we'll make the **second** station named "UndercoverFM".

1. Create a copy of the "ExampleStation" folder and rename it "UndercoverFM".
2. Copy all your music to the "UndercoverFM\radio" folder.
3. Convert it using any MP3 to OGG converter.
4. Change all the **.ogg** file names to 100.ogg, 101.ogg .. 199.ogg.
5. Open the "$PREFIX$" file and replace its content with "FM\UndercoverStation" text.
6. Open the "music.cpp" file, replace all the classnames, paths, and durations with new data (see section below).
7. Open the "config.cpp" file, change **class FM_ExampleFM** (in **CfgPatches**) to **class FM_UndercoverFM**.
8. In the same file change **name** (in **CfgStations**) to your station (displays on GUI). Set **trackBegin** to **100**.

-- Дальше не успел(9 --

# About classnames, paths, and durations
**Classname**: Should be - **radio** + trackNumber.
**Paths**: Should be - **\** + content of $PREFIX$ + **\** radio\ **yourfile.ogg"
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