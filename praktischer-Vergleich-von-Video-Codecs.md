# Tests vom März 2023

#### Menü  
[Software-Versionen beim Test](#Software-Versionen)    
[Quellmaterial](#Quellmaterial)    
[AVC (H.264/x264)](#AVC)    
[VP9](#VP9)    
[AV1](#AV1)    

| Test  | Transkodiervorgang                        | Filmeigenschaften                   | Größe der erstellten Dateien  | Transkodierdauer                    |
|-------|-------------------------------------------|-------------------------------------|-------------------------------|-------------------------------------|
|  __1__ | Quellmaterial von **OTR** (Die Spitzenklöpplerin)  | 1280x720p@50FPS / 101 Minuten lang  |          ~1688 MiB (**100%**) |            --------                 |
|      1 | transkodiert nach MP4+**AVC**+AAC         | 1280x720p@50FPS / 101 Minuten lang  |               1610 MiB (~95%) |       4060 Sekunden / ~1,13h (~21%) |
|      1 | transkodiert nach MKV+**AVC**+Opus        | 1280x720p@50FPS / 101 Minuten lang  |               1606 MiB (~95%) |       4069 Sekunden / ~1,13h (~21%) |
|      1 | transkodiert nach WebM+**VP9**+Opus       | 1280x720p@50FPS / 101 Minuten lang  |                806 MiB (~48%) |       15792 Sekunden / ~4,5h (~80%) |
|      1 | transkodiert nach WebM+**AV1**+Opus       | 1280x720p@50FPS / 101 Minuten lang  |                374 MiB (~22%) |   19624 Sekunden / ~5,5h (**100%**) |
|  **2** | Quelle: https://4kmedia.org/tcl-supercars-uhd-4k-demo/  | 3840x2160p@30FPS (8 Bit) / 226 Sekunden lang  |   1270 MiB (**100%**) |        --------        |
|      2 | transkodiert nach MP4+**AVC**+AAC           | 3840x2160p@30FPS / 226 Sekunden lang  |                745 MiB (~59%) |  1337 Sekunden / ~22,5 Min.     (~59%) |
|      2 | transkodiert nach MP4+**x265**+AAC          | 3840x2160p@30FPS / 226 Sekunden lang  |                217 MiB (~17%) |   969 Sekunden / ~16,2 Min.     (~70%) |
|      2 | transkodiert nach WebM+**VP9**+Opus         | 3840x2160p@30FPS / 226 Sekunden lang  |                321 MiB (~25%) |  3188 Sekunden / ~53,1 Min.    (~142%) |
|      2 | transkodiert nach WebM+**AV1**+Opus         | 3840x2160p@30FPS / 226 Sekunden lang  |                93 MiB (~7,3%) |  2248 Sekunden / ~37,5 Min. (**100%**) |
|  **3** | Quelle: https://4kmedia.org/samsung-extreme-sports-uhd-4k-demo/  | 3840x2160p@24FPS (10 Bit) / 126 Sekunden lang  |  799 MiB (**100%**) |    --------    |
|      3 | transkodiert nach MP4+**AVC**+AAC (v7.3.4)  | 3840x2160p@24FPS / 126 Sekunden lang  |                361 MiB (~45%) |   820 Sekunden / ~13,7 Min.     (~59%) |
|      3 | transkodiert nach MP4+**x265**+AAC          | 3840x2160p@24FPS / 126 Sekunden lang  |                127 MiB (~16%) |   633 Sekunden / ~10,6 Min.     (~46%) |
|      3 | transkodiert nach WebM+**VP9**+Opus         | 3840x2160p@24FPS / 126 Sekunden lang  |                138 MiB (~17%) |  2428 Sekunden / ~40,5 Min.    (~175%) |
|      3 | transkodiert nach WebM+**AV1**+Opus         | 3840x2160p@24FPS / 126 Sekunden lang  |                52 MiB (~6,5%) |  1388 Sekunden / ~23,1 Min. (**100%**) |

Diese Messwerte sind nur als Richtschnur zu betrachten, da auf dem Testsystem im Hintergrund noch weitere Prozesse liefen, die zum Teil erhebliche Rechenleistung verbrauchten.

__Grob gesagt (auf Basis der Zahlen aus Test 1), benötigen die WebM-Filme (mit AV1-Codec) gegenüber den MP4-Filmen (mit AVC-Codec) 5-fache Transkodierdauer und am Ende ist der Film dann nur 1/4 so groß. Und die WebM-Filme (mit VP9-Codec) benötigen gegenüber den MP4-Filmen (mit AVC-Codec) 4-fache Transkodierdauer und am Ende ist der Film dann nur 1/2 so groß. Demnach ist VP9 deutlich unwirtschaftlicher als AV1.__

Alle diese zum Test erstellten Filme konnte der VLC (https://www.videolan.org/vlc/) auf dem FireTV-Stick-4K (https://www.amazon.de/fire-tv-stick-4k-mit-alexa-sprachfernbedienung/dp/B08XW4FDJV) abspielen.

Die WebM- und MP4-Filme können auch direkt im FireFox (https://www.mozilla.org/de/firefox/browsers/) angeschaut werden.


<a name="Software-Versionen"/>

## Software-Versionen beim Test

**FreeBSD** (https://www.freebsd.org/de/): 13.1-RELEASE-p4    
**FFmpeg** (https://ffmpeg.org/): ffmpeg-4.4.3_1,1    
**AVC** (https://www.videolan.org/developers/x264.html): libx264-0.164.395    
**fdk-aac** (https://trac.ffmpeg.org/wiki/Encode/AAC): fdk-aac-2.0.2    
**VP9** (https://www.webmproject.org/vp9/): libvpx-1.12.0    
**AV1** (https://aomedia.org/av1/): aom-3.2.0_1    
**Opus** (https://opus-codec.org/): opus-1.3.1    
**Filmwandler** (https://github.com/FlatheadV8/Filmwandler): Version v7.3.3    


<a name="Quellmaterial"/>

## Quellmaterial

Als Quellmaterial habe ich einen Film ausgewählt, der von arte in HD (''1280x720'') ausgestrahlt und von OTR (https://www.onlinetvrecorder.com/) aufgezeichnet wurde.

19 Minuten von diesem Film werden nicht transkodiert, weil diese vor und nach dem Film von OTR zusätzlich aufgenommen wurden, um sicher zu stellen, dass er komplett aufgezeichnet wird.

Der Film von OTR wird nur von Sekunde **''524.8''** bis Sekunde **''6644.3''** transkodiert!

    # Quelle/Original von OTR aus ddem TV aufgenommen
    2006 MiB, 120 Min. - Die_Spitzenkloepplerin_23.03.20_21-35_arte_105_TVOON_DE.mpg.HD.avi

Wir haben Glück, dass der Film Progressive und nicht im Zeilensprungverfahren vorliegt, denn das Deinterlacing kostet enorm viel Transkodierzeit, wenn man es ordentlich machen will (Voreinstellung beim Filmwandler)!


<a name="AVC"/>

## AVC (H.264/x264)

Dieser Test wurde am 26. März 2023 durchgeführt.

    > time ~/bin/Filmwandler.sh -q Die_Spitzenkloepplerin_23.03.20_21-35_arte_105_TVOON_DE.mpg.HD.avi -z Die_Spitzenkloepplerin_-_2023-03-20_21-35_-_arte_DE_-_MP4.mp4 -schnitt 524.8-6644.3 -titel "Die Spitzenkloepplerin (Originaltitel: La dentellière)" -k "FSK 12 / 1977 / 107 Minuten / tt0075932 / Eine zurückhaltende junge Frau zieht in eine Wohnung mit einem jungen Studenten, den sie im Urlaub kennengelernt hat."
    
    > /usr/local/bin/ffmpeg  -probesize 9223372036854M -analyzeduration 9223372036854M -fflags +genpts -i "Die_Spitzenkloepplerin_23.03.20_21-35_arte_105_TVOON_DE.mpg.HD.avi" -map 0:v -c:v libx264 -profile:v high -preset veryslow -tune film -x264opts bluray-compat=1:vbv-maxrate=15000:vbv-bufsize=15000:level=3.2:slices=1:b-adapt=2:direct=auto:colorprim=bt709:transfer=bt709:colormatrix=bt709:keyint=100:subme=9 -crf 20 -vf pad='max(iw\,ih*(16/9)):ow/(16/9):(ow-iw)/2:(oh-ih)/2:black',setdar='16/9' -keyint_min 2-8 -c:a libfdk_aac -afterburner 1 -b:a 140k   -map 0:a:0  -c:s copy  -ss 524.8 -to 6644.3  -movflags faststart  -disposition:a:0 default   -metadata title="Die Spitzenkloepplerin (Originaltitel: La dentellière)" -metadata description='FSK 12 / 1977 / 107 Minuten / tt0075932 / Eine zurückhaltende junge Frau zieht in eine Wohnung mit einem jungen Studenten, den sie im Urlaub kennengelernt hat.' -f mp4 -y "."/"Die_Spitzenkloepplerin_-_2023-03-20_21-35_-_arte_DE_-_MP4".mp4
    
    1610 MiB, 101 Min. - Die_Spitzenkloepplerin_-_2023-03-20_21-35_-_arte_DE_-_MP4.mkv
    
    real    67m39.478s   => 4060 Sekunden Transkodierdauer => ca. 1,13 Stunden
    user    453m31.700s
    sys     1m0.265s


Dieser Test wurde am 25. März 2023 durchgeführt.

    > time ~/bin/Filmwandler.sh -q Die_Spitzenkloepplerin_23.03.20_21-35_arte_105_TVOON_DE.mpg.HD.avi -z Die_Spitzenkloepplerin_-_2023-03-20_21-35_-_arte_DE_-_264.mkv -cv 264 -ca opus -schnitt 524.8-6644.3 -titel "Die Spitzenkloepplerin (Originaltitel: La dentellière)" -k "FSK 12 / 1977 / 107 Minuten / tt0075932 / Eine zurückhaltende junge Frau zieht in eine Wohnung mit einem jungen Studenten, den sie im Urlaub kennengelernt hat."
    
    > /usr/local/bin/ffmpeg  -probesize 9223372036854M -analyzeduration 9223372036854M -fflags +genpts -i "Die_Spitzenkloepplerin_23.03.20_21-35_arte_105_TVOON_DE.mpg.HD.avi" -map 0:v -c:v libx264 -profile:v high -preset veryslow -tune film -x264opts bluray-compat=1:vbv-maxrate=15000:vbv-bufsize=15000:level=3.2:slices=1:b-adapt=2:direct=auto:colorprim=bt709:transfer=bt709:colormatrix=bt709:keyint=100:subme=9 -crf 20 -vf pad='max(iw\,ih*(16/9)):ow/(16/9):(ow-iw)/2:(oh-ih)/2:black',setdar='16/9' -keyint_min 2-8 -c:a libopus -ac 2 -vbr 1 -compression_level 10 -b:a 200k   -map 0:a:0  -c:s copy  -ss 524.8 -to 6644.3    -disposition:a:0 default   -metadata title="Die Spitzenkloepplerin (Originaltitel: La dentellière)" -metadata description='FSK 12 / 1977 / 107 Minuten / tt0075932 / Eine zurückhaltende junge Frau zieht in eine Wohnung mit einem jungen Studenten, den sie im Urlaub kennengelernt hat.' -f matroska -y "."/"Die_Spitzenkloepplerin_-_2023-03-20_21-35_-_arte_DE_-_264".mkv
    
    1606 MiB, 101 Min. - Die_Spitzenkloepplerin_-_2023-03-20_21-35_-_arte_DE_-_264.mkv
    
    real    67m48.886s   => 4069 Sekunden Transkodierdauer => ca. 1,13 Stunden
    user    454m39.004s
    sys     0m58.883s

Hier musste ich den MKV-Container verwenden, weil WebM nicht mit dem AVC-Codec (H.264/x264) umgehen kann.


<a name="VP9"/>

## VP9

Dieser Test wurde am 25. März 2023 durchgeführt.

    > time ~/bin/Filmwandler.sh -q Die_Spitzenkloepplerin_23.03.20_21-35_arte_105_TVOON_DE.mpg.HD.avi -z Die_Spitzenkloepplerin_-_2023-03-20_21-35_-_arte_DE_-_VP9.webm -cv vp9 -schnitt 524.8-6644.3 -titel "Die Spitzenkloepplerin (Originaltitel: La dentellière)" -k "FSK 12 / 1977 / 107 Minuten / tt0075932 / Eine zurückhaltende junge Frau zieht in eine Wohnung mit einem jungen Studenten, den sie im Urlaub kennengelernt hat."
    
    > /usr/local/bin/ffmpeg  -probesize 9223372036854M -analyzeduration 9223372036854M -fflags +genpts -i "Die_Spitzenkloepplerin_23.03.20_21-35_arte_105_TVOON_DE.mpg.HD.avi" -map 0:v -c:v libvpx-vp9 -crf 32 -b:v 0 -vf pad='max(iw\,ih*(16/9)):ow/(16/9):(ow-iw)/2:(oh-ih)/2:black',setdar='16/9' -keyint_min 2-8 -c:a libopus -ac 2 -vbr 1 -compression_level 10 -b:a 200k   -map 0:a:0  -c:s copy  -ss 524.8 -to 6644.3    -disposition:a:0 default   -metadata title="Die Spitzenkloepplerin (Originaltitel: La dentellière)" -metadata description='FSK 12 / 1977 / 107 Minuten / tt0075932 / Eine zurückhaltende junge Frau zieht in eine Wohnung mit einem jungen Studenten, den sie im Urlaub kennengelernt hat.' -f webm -y "."/"Die_Spitzenkloepplerin_-_2023-03-20_21-35_-_arte_DE_-_VP9".webm
    
     806 MiB, 101 Min. - Die_Spitzenkloepplerin_-_2023-03-20_21-35_-_arte_DE_-_VP9.webm
    
    real    263m11.929s   => 15792 Sekunden Transkodierdauer => fast 4,5 Stunden
    user    860m45.491s
    sys     1m39.552s


<a name="AV1"/>

## AV1

Dieser Test wurde am 24. März 2023 durchgeführt.

    > time ~/bin/Filmwandler.sh -q Die_Spitzenkloepplerin_23.03.20_21-35_arte_105_TVOON_DE.mpg.HD.avi -z Die_Spitzenkloepplerin_-_2023-03-20_21-35_-_arte_DE.webm -schnitt 524.8-6644.3 -titel "Die Spitzenkloepplerin (Originaltitel: La dentellière)" -k "FSK 12 / 1977 / 107 Minuten / tt0075932 / Eine zurückhaltende junge Frau zieht in eine Wohnung mit einem jungen Studenten, den sie im Urlaub kennengelernt hat."
    
    > /usr/local/bin/ffmpeg  -probesize 9223372036854M -analyzeduration 9223372036854M -fflags +genpts -i "Die_Spitzenkloepplerin_23.03.20_21-35_arte_105_TVOON_DE.mpg.HD.avi" -map 0:v -c:v libaom-av1 -crf 38 -b:v 0 -usage 0 -cpu-used 8 -aq-mode 2 -tune 1 -lag-in-frames 5 -vf pad='max(iw\,ih*(16/9)):ow/(16/9):(ow-iw)/2:(oh-ih)/2:black',setdar='16/9' -keyint_min 2-8 -c:a libopus -ac 2 -vbr 1 -compression_level 10 -b:a 200k   -map 0:a:0  -c:s copy  -ss 524.8 -to 6644.3    -disposition:a:0 default   -metadata title="Die Spitzenkloepplerin (Originaltitel: La dentellière)" -metadata description='FSK 12 / 1977 / 107 Minuten / tt0075932 / Eine zurückhaltende junge Frau zieht in eine Wohnung mit einem jungen Studenten, den sie im Urlaub kennengelernt hat.' -f webm -y "."/"Die_Spitzenkloepplerin_-_2023-03-20_21-35_-_arte_DE".webm
    
     374 MiB, 101 Min. - Die_Spitzenkloepplerin_-_2023-03-20_21-35_-_arte_DE.webm
    
    real    327m4.380s   => ~19624 Sekunden Transkodierdauer => fast 5,5 Stunden
    user    755m54.527s
    sys     8m52.931s
