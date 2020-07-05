# Welcome to the Filmwandler wiki!

Mit diesem Skript kann man einen beliebigen Film in eines von 10 sehr verbreiteten Formaten umwandeln:
  - MKV: mkv  + H.265/HEVC + AAC (DivX 10)
  - WebM:   webm + VP9        + Opus (leider nur in Stereo)
  - MP4:    mp4  + H.264/AVC  + AAC => Fokus liegt auf hohe Kodiergeschwindigkeit
  - AVCHD:  mts  + H.264/AVC  + AC3 => Fokus liegt auf Kompatibilität zur Blu-ray
  - AVI:    avi  + DivX5      + MP3
  - FLV:    flv  + FLV        + MP3  (Sorenson Spark: H.263)
  - 3GPP:   3gp  + H.263      + AAC  (128x96 176x144 352x288 704x576 1408x1152)
  - OGG:    ogv  + Theora     + Vorbis
  - MPEG:   mpeg + MPEG-2     + AC3
  - MPG:    mpg  + MPEG-1     + MP2

Die einzelnen Formate werden für unterschiedliche Anwendungsfälle empfohlen:
  - mkv: das braucht man eigentlich nicht, wenn möglich (ohne Untertitel), dann lieber WebM verwenden;
  - webm: hohe Kompatibilität und sehr kleine Dateien, benötigt aber zum kodieren sehr viel Zeit oder einen schnellen Rechner, ist sehr gut zum archivieren geeignet (es kann leider nur ein weniger verbreites Untertitelformat, das Untertitelformat von DVDs wird nicht unterstützt)
  - mp4: sehr hohe Kompatibilität, benötigt zum kodieren relativ viel Zeit oder einen relativ schnellen Rechner
  - mts: gleiche Codec-Kombination wie bei BluRay, benötigt zum kodieren relativ viel Zeit oder einen relativ schnellen Rechner
  - avi: hohe Kompatibilität aber recht große Dateien, benötigt aber zum kodieren sehr wenig Zeit oder keinen besonders schnellen Rechner
  - flv: das braucht man eigentlich nicht mehr, nur verwenden, wenn das Ziel es verlangt;
  - 3gp: das braucht man eigentlich nicht mehr, nur verwenden, wenn das Ziel es verlangt;
  - ogv: nicht so kompatibel wie AVI oder MP4 aber genauso frei wie WebM, benötigt aber wesentlich weniger Zeit/Rechenleistung beim Kodieren als WebM
  - mpeg: gleiche Codec-Kombination wie bei DVD, das braucht man eigentlich nicht mehr, nur verwenden, wenn das Ziel es verlangt;
  - mpg: gleiche Codec-Kombination wie bei VCD, das braucht man eigentlich nicht mehr, nur verwenden, wenn das Ziel es verlangt;
---

Dieses Skript ist optimiert für FreeBSD, funktioniert aber auch auf Linux.

Da es Probleme zwischen der GPL und den Lizenzen vieler Codec-Bibliotheken gibt, ist es häufig problematisch diese Codec-Bibliotheken auf vielen Linux-Distributionen zu betreiben (z.B. den AAC-Encoder vom Frauenhofer Institut -> FDK_AAC, das ist der z.Z. Beste AAC-Encoder).

Aus diesem Grund werden nur auf FreeBSD die externen Codec-Bibliotheken verwendet.
Man kann das aber nach eigenen Vorstellungen ändern bzw. erweitern, es wird für jedes einzelne Format, separat in der jeweiligen Formatdatei (wie z.B. 'Filmwandler_Format_mp4.txt' oder 'Filmwandler_Codec_Audio_aac.txt') definiert.
Alle anderen Betriebssysteme, auf denen dieses Skript läuft, werden die nativen (internen) Codecs von FFmpeg verwenden.

Sollte das Basis-Skript keine Formatdatei finden, dann wird es (egal welche Endung die Zieldatei beim Start des Skriptes bekommen hat) immer eine MP4 mit Hilfe der nativen/internen Codecs (AVC+AAC) erstellen.
Also im Notfall braucht man nur die eine Datei "Filmwandler.sh", sonst nichts von hier (natürlich auch die Installationen von ffmpeg, ffprobe, mediainfo und mkvmerge), damit es läuft.

Leider sind einige von den nativen (internen) Codecs noch im Stadium "experimentell" (aber alle im Skript konfigurierten Codecs funktionieren). In den meisten Fällen erbringen die externen Codec-Bibliotheken bessere Ergebnisse.

---

Außer bei AVI- und 3GPP-Filmen werden automatisch die Bildauflösungen so umgerechnen, dass der neu erstellte Film quadratische Bildpunkte (Pixel) besitz, auch werden bei diesen Filmen automatisch schwarze Balken angefühgt um am Ende ein 4:3- oder 16:9-Format zu bekommen, wenn es nötig ist.

Will man nicht, dass das Originalformat auf eines der Standardformate geändert wird, dann kann man den Parameter "-orig_dar" setzen. Es ist nicht wichtig was man ihm übergibt, sobald er benutzt wird (auch mit dem Wert "nein"), dann wird er aktiv.

    ~/bin/Filmwandler.sh -q Originalfilm.avi -z HTML5_kompatibler_Film.mp4 -orig_dar ja

---

Das Skript besitzt viele weitere nützliche Optionen, siehe:

    ~/bin/Filmwandler.sh -h

mit den beiden folgenden Kommandos können Filme erzeugt werden, die auch auf dem "iPad", "iPad2" und "iPad mini"
abspielbar sind:

    ~/bin/Filmwandler.sh -q Aufnahme.mpeg -z meinFilm.mp4 -soll_xmaly 1024x576
    ~/bin/Filmwandler.sh -q Aufnahme.mpeg -z meinFilm.mp4 -soll_xmaly iPad

Unter anderem besitzt dieses Skript Optionen, mit denen folgendes erreicht werden kann:
* Werbung rausschneiden
* Ausschnitte aus einem Film kopieren
* unnötige schwarze Balken von einem Film entfernen
* Bildauflösung ändern
* Tonspur (Sprache) auswählen
* Untertitelspur (Sprache) auswählen
* Testmodus, der die Bildpunkte nicht in ein quadratisches Format umrechnet

---

Welches Format am Ende rauskommen soll, wird über die Dateiendung des Dateinamens vom neuen Film festgelegt.

Ein Test mit einem Ausschnitt von 20 Sekunden aus dem Film "Iron Man 3" (ca. 14 GB groß) im Format 1920x800, ergab folgende Werte ("-vq" steht für "Video-Qualität"):

    MTS:
    mit der Option "-vq" 0 dauert das enkodieren 55 Sekunden und ergibt eine 3072 kB große Datei
    mit der Option "-vq" 1 dauert das enkodieren 71 Sekunden und ergibt eine 4096 kB große Datei
    mit der Option "-vq" 2 dauert das enkodieren 71 Sekunden und ergibt eine 5120 kB große Datei
    mit der Option "-vq" 3 dauert das enkodieren 71 Sekunden und ergibt eine 5120 kB große Datei
    mit der Option "-vq" 4 dauert das enkodieren 74 Sekunden und ergibt eine 7168 kB große Datei
    mit der Option "-vq" 5 dauert das enkodieren 96 Sekunden und ergibt eine 8192 kB große Datei
    mit der Option "-vq" 6 dauert das enkodieren 118 Sekunden und ergibt eine 12288 kB große Datei
    mit der Option "-vq" 7 dauert das enkodieren 174 Sekunden und ergibt eine 19456 kB große Datei
    mit der Option "-vq" 8 dauert das enkodieren 247 Sekunden und ergibt eine 28672 kB große Datei
    mit der Option "-vq" 9 dauert das enkodieren 361 Sekunden und ergibt eine 45056 kB große Datei

    MP4:
    mit der Option "-vq" 0 dauert das enkodieren 50 Sekunden und ergibt eine 3072 kB große Datei
    mit der Option "-vq" 1 dauert das enkodieren 52 Sekunden und ergibt eine 4096 kB große Datei
    mit der Option "-vq" 2 dauert das enkodieren 51 Sekunden und ergibt eine 4096 kB große Datei
    mit der Option "-vq" 3 dauert das enkodieren 52 Sekunden und ergibt eine 5120 kB große Datei
    mit der Option "-vq" 4 dauert das enkodieren 55 Sekunden und ergibt eine 6144 kB große Datei
    mit der Option "-vq" 5 dauert das enkodieren 57 Sekunden und ergibt eine 7168 kB große Datei
    mit der Option "-vq" 6 dauert das enkodieren 60 Sekunden und ergibt eine 9216 kB große Datei
    mit der Option "-vq" 7 dauert das enkodieren 64 Sekunden und ergibt eine 12288 kB große Datei
    mit der Option "-vq" 8 dauert das enkodieren 70 Sekunden und ergibt eine 17408 kB große Datei
    mit der Option "-vq" 9 dauert das enkodieren 75 Sekunden und ergibt eine 25600 kB große Datei

---

Hier ein paar Beispiel, wie das Skript verwendet werden kann:

    ~/bin/Filmwandler.sh -q einFilm.mpeg -z meinNeuerFilm.mp4
    ~/bin/Filmwandler.sh -q einFilm.mpeg -z meinNeuerFilm.mkv
    ~/bin/Filmwandler.sh -q einFilm.mpeg -z meinNeuerFilm.ogv
    ~/bin/Filmwandler.sh -q einFilm.mpeg -z meinNeuerFilm.webm
    ~/bin/Filmwandler.sh -q einFilm.mpeg -z meinNeuerFilm.avi
    ~/bin/Filmwandler.sh -q einFilm.mpeg -z meinNeuerFilm.3gp

Angenommen, wir haben eine Aufnahme aus dem TV mitgeschnitten, die Aufnahme beginnt 5 Minuten vor dem eigentlichen Film und endet 10 Minuten nach dem eigentlichen Film.

Der Film selbst geht, mit Werbepausen 110 Minute und enthält zwei Werbepausen. Die erste Werbepause beginnt in dieser Aufnahme nach 20 Minuten und dauert 5 Minuten, die zweite Werbepause geht in dieser Aufnahme von Spielminute 55 und dauert auch 5 Minuten lang.

Dann könnte beispielsweise das Kommando, bei dem am Ende nur der Film, ohne Werbung, rauskommt, so aussehen. Die Spielzeitangaben müssen dem Skript in Sekunden übergeben werden:

    ~/bin/Filmwandler.sh -q Aufnahme.mpeg -z meinFilm.webm -schnitt '300-1200 1500-3300 3500-6900'

Nehmen wir an, wir möchten einen Film, der im Format 720x576 vorliegt und sowohl oben als auch unten einen schwarzen Balken hat (Breitwandfilm) und eine 16/9-Aufnahme enthält, von seinen schwarzen Balken befreien.

Die Balken haben oben und unten jeweils eine höhe von 72 Bildpunkten (Pixel), dann könnte man das mit diesem Kommando beispielsweise erreichen:

    ~/bin/Filmwandler.sh -q Aufnahme.mpeg -z meinFilm.webm -crop '720:432:0:72'

Die Zahlen haben folgende Bedeutung:
* 720: Breite vom eigentlichen Bild
* 432: Höhe vom eigentlichen Bild
* 0: am linken Rand gibt es keinen schwarzen Balken
* 72: oben hat der schwarze Balken eine Höhe von 72 Bildpunkten (Pixel)

---

Nehmen wir an, wir möchten einen Film, der im Format 1024x576 vorliegt und sowohl links als auch rechts einen schwarzen Balken hat (alter Film im neuen Format) und eine 4/3-Aufnahme enthält, von seinen schwarzen Balken befreien.

Die Balken haben links und rechts jeweils eine breite von 128 Bildpunkten (Pixel), dann könnte man das mit diesem Kommando beispielsweise erreichen:

    ~/bin/Filmwandler.sh -q Aufnahme.mpeg -z meinFilm.webm -crop '768:576:128:0'

Die Zahlen haben folgende Bedeutung:
* 768: Breite vom eigentlichen Bild
* 576: Höhe vom eigentlichen Bild
* 128: am linken Rand hat der schwarze Balken eine Breite von 128 Bildpunkten (Pixel)
* 0: oben gibt es keinen schwarzen Balken

---

Zum austesten, welche Parameter am besten sind, sollte die Option "-t" zusätzlich angehängt werden, damit wird das umrechnen in quadratische Pixel unterbunden. Dann ist es leichet abzuschätzen, wieviel Pixel es wirklich sind.

---

Will man den Film am Ende in einem kleineren Format, dann kann man das wie folgt machen:

    ~/bin/Filmwandler.sh -q Aufnahme.mpeg -z meinFilm.webm -crop '768:576:128:0' -soll_xmaly 640x480
    ~/bin/Filmwandler.sh -q Aufnahme.mpeg -z meinFilm.webm -crop '768:576:128:0' -soll_xmaly VGA

---

        # Video- und Audio-Spur in ein HTML5-kompatibles Format transkodieren

        # grundsaetzlich ist der Aufbau wie folgt,
        # die Reihenfolge der Optionen ist unwichtig
        /tmp/Filmwandler.sh [Option] -q [Filmname] -z [Neuer_Filmname.mp4]
        /tmp/Filmwandler.sh -q [Filmname] -z [Neuer_Filmname.mp4] [Option]

        # ein Beispiel mit minimaler Anzahl an Parametern
        /tmp/Filmwandler.sh -q Film.avi -z Film.mp4

        # ein Beispiel, bei dem auch die erste Untertitelspur (Zählweise beginnt mit '0'!) mit übernommen wird
        /tmp/Filmwandler.sh -q Film.avi -u 0 -z Film.mp4

        # Es duerfen in den Dateinamen keine Leerzeichen, Sonderzeichen
        # oder Klammern enthalten sein!
        # Leerzeichen kann aber innerhalb von Klammer trotzdem verwenden
        /tmp/Filmwandler.sh -q "Filmname mit Leerzeichen.avi" -z Film.mp4

        # wenn der Film mehrer Tonspuren besitzt
        # und nicht die erste verwendet werden soll,
        # dann wird so die 2. Tonspur angegeben (die Zaehlweise beginnt mit 0)
        -ton 1

        # wenn der Film mehrer Tonspuren besitzt
        # und nicht die erste verwendet werden soll,
        # dann wird so die 3. Tonspur angegeben (die Zaehlweise beginnt mit 0)
        -ton 2

        # Stereo-Ausgabe erzwingen
	# egal wieviele Audio-Kanäle der Originalfilm hat, der neue Film wird Stereo haben
	-stereo

        # wenn die Bildaufloesung des Originalfilmes nicht automatisch ermittelt
        # werden kann, dann muss sie manuell als Parameter uebergeben werden
        -ist_xmaly 480x270
        -in_xmaly 480x270

        # wenn das Bildformat des Originalfilmes nicht automatisch ermittelt
        # werden kann, dann muss es manuell als Parameter uebergeben werden
        -dar 16:9
        -ist_dar 16:9

        # wenn die Pixelgeometrie des Originalfilmes nicht automatisch ermittelt
        # werden kann, dann muss sie manuell als Parameter uebergeben werden
        -par 64:45
        -ist_par 64:45

        # will man eine andere Video-Qualitaet, dann sie manuell als Parameter
        # uebergeben werden
        -vq 5
        -soll_vq 5

        # will man eine andere Audio-Qualitaet, dann sie manuell als Parameter
        # uebergeben werden
        -aq 3
        -soll_aq 3

        # Man kann aus dem Film einige Teile entfernen, zum Beispiel Werbung.
        # Angaben muessen in Sekunden erfolgen,
        # Dezimaltrennzeichen ist der Punkt.
        # Die Zeit-Angaben beschreiben die Laufzeit des Filmes,
        # so wie der CLI-Video-Player 'MPlayer' sie
        # in der untersten Zeile anzeigt.
        # Hier werden zwei Teile (432-520 und 833.5-1050) aus dem vorliegenden
        # Film entfernt bzw. drei Teile (8.5-432 und 520-833.5 und 1050-1280)
        # aus dem vorliegenden Film zu einem neuen Film zusammengesetzt.
        -schnitt '8.5-432 520-833.5 1050-1280'

        # will man z.B. von einem 4/3-Film, der als 16/9-Film (720x576)
        # mit schwarzen Balken an den Seiten, diese schwarzen Balken entfernen,
        # dann könnte das zum Beispiel so gemacht werden:
        -crop '540:576:90:0'

        # die gewünschte Bildauflösung des neuen Filmes
        -soll_xmaly 720x576             # deutscher Parametername
        -out_xmaly 720x480              # englischer Parametername
        -soll_xmaly 965x543             # frei wählbares Bildformat kann angegeben werden

        -soll_xmaly SQCIF               # 128x96  - es ist ein h263-Format
        -soll_xmaly QQVGA               # 160x120
        -soll_xmaly GB                  # 160x144
        -soll_xmaly QCIF                # 176x144 - es ist ein h263-Format
        -soll_xmaly Palm_LoRes          # 160x160
        -soll_xmaly GBA                 # 240x160
        -soll_xmaly VGA8                # 240x180
        -soll_xmaly 3DS                 # 256x192
        -soll_xmaly NDS                 # 256x192
        -soll_xmaly ZXS                 # 256x192
        -soll_xmaly CGA                 # 320x200
        -soll_xmaly QVGA                # 320x240
        -soll_xmaly VHS                 # 320x240
        -soll_xmaly VCD                 # 352x288 - es ist ein h263-Format
        -soll_xmaly Palm_HiRes          # 320x320
        -soll_xmaly WQVGA               # 432x240
        -soll_xmaly QSVGA               # 400x300
        -soll_xmaly PSP                 # 480x272
        -soll_xmaly PSION5              # 640x240
        -soll_xmaly HVGA                # 480x320
        -soll_xmaly 2CIF                # 704x288
        -soll_xmaly Hi8                 # 533x400
        -soll_xmaly S-VHS               # 533x400
        -soll_xmaly EGA                 # 640x350
        -soll_xmaly QHD_ready           # 640x360
        -soll_xmaly HSVGA               # 600x400
        -soll_xmaly HGC                 # 720x348
        -soll_xmaly MDA                 # 720x350
        -soll_xmaly Apple_Lisa          # 720x364
        -soll_xmaly SVCD                # 480x576
        -soll_xmaly WGA                 # 720x400
        -soll_xmaly LD                  # 640x480
        -soll_xmaly VGA                 # 640x480
        -soll_xmaly NTSC                # 720x480
        -soll_xmaly WVGA3               # 800x480
        -soll_xmaly WVGA2               # 720x540
        -soll_xmaly 4CIF                # 704x576 - es ist ein h263-Format
        -soll_xmaly WVGA4               # 848x480
        -soll_xmaly WVGA5               # 852x480
        -soll_xmaly WVGA7               # 864x480
        -soll_xmaly PAL                 # 720x576
        -soll_xmaly WVGA6               # 858x484
        -soll_xmaly PAL-D               # 768x576
        -soll_xmaly SVGA                # 800x600
        -soll_xmaly QHD                 # 960x540
        -soll_xmaly HXGA                # 832x624
        -soll_xmaly PS_Vita             # 964x544
        -soll_xmaly iPad                # 1024x576
        -soll_xmaly WSVGA               # 1024x600
        -soll_xmaly DVGA                # 960x640
        -soll_xmaly WSVGA2              # 1072x600
        -soll_xmaly DVGA2               # 960x720
        -soll_xmaly EVGA                # 1024x768
        -soll_xmaly XGA                 # 1024x768
        -soll_xmaly 9CIF                # 1056x864
        -soll_xmaly HD_ready            # 1280x720
        -soll_xmaly HDTV                # 1280x720
        -soll_xmaly DSVGA               # 1200x800
        -soll_xmaly WXGA                # 1280x768
        -soll_xmaly XGA2                # 1152x864
        -soll_xmaly WXGA1               # 1280x800
        -soll_xmaly WXGA2               # 1360x768
        -soll_xmaly WXGA3               # 1366x768
        -soll_xmaly WXGA4               # 1376x768
        -soll_xmaly OLPC                # 1200x900
        -soll_xmaly UWXGA               # 1600x768
        -soll_xmaly QuadVGA             # 1280x960
        -soll_xmaly SXVGA               # 1280x960
        -soll_xmaly WXGA+               # 1400x900
        -soll_xmaly WXGA+2              # 1440x900
        -soll_xmaly SXGA                # 1280x1024
        -soll_xmaly WXGA+Apple          # 1440x960
        -soll_xmaly WSXGA               # 1600x900
        -soll_xmaly SXGA+               # 1400x1050
        -soll_xmaly 16CIF               # 1408x1152 - es ist ein h263-Format
        -soll_xmaly WSXGA2              # 1600x1024
        -soll_xmaly WSXGA+              # 1680x1050
        -soll_xmaly UXGA                # 1600x1200
        -soll_xmaly FullHD              # 1920x1080
        -soll_xmaly HD1080              # 1920x1080
        -soll_xmaly WUXGA               # 1920x1200
        -soll_xmaly QWXGA               # 2048x1152
        -soll_xmaly TXGA                # 1920x1400
        -soll_xmaly UW-UXGA             # 2560x1080
        -soll_xmaly TXGA2               # 1920x1440
        -soll_xmaly 2K                  # 2048x1536
        -soll_xmaly QXGA                # 2048x1536
        -soll_xmaly SUXGA               # 2048x1536
        -soll_xmaly WQHD                # 2560x1440
        -soll_xmaly WQXGA               # 2560x1600
        -soll_xmaly QHD1440p            # 3440x1440
        -soll_xmaly UWQHD               # 3440x1440
        -soll_xmaly QSXGA               # 2560x2048
        -soll_xmaly QHD+                # 3200x1800
        -soll_xmaly QSXGA+              # 2800x2100
        -soll_xmaly UW4k                # 3840x1600
        -soll_xmaly WQSXGA              # 3200x2048
        -soll_xmaly HexSVGA             # 3200x2400
        -soll_xmaly QUXGA               # 3200x2400
        -soll_xmaly UHD4K               # 3840x2160
        -soll_xmaly UHDV-1              # 3840x2160
        -soll_xmaly 4K2K                # 4096x2160
        -soll_xmaly QWUXGA              # 3840x2400
        -soll_xmaly WQUXGA              # 3840x2400
        -soll_xmaly Retina4K            # 4096x2304
        -soll_xmaly 4K                  # 4096x3072
        -soll_xmaly HexXGA              # 4096x3072
        -soll_xmaly UHD+                # 5120x2880
        -soll_xmaly WHXGA               # 5120x3200
        -soll_xmaly HSXGA               # 5120x4096
        -soll_xmaly WHSXGA              # 6400x4096
        -soll_xmaly HUXGA               # 6400x4800
        -soll_xmaly FUHD                # 7680x4320
        -soll_xmaly UHDV-2              # 7680x4320
        -soll_xmaly UHXGA               # 7680x4800
        -soll_xmaly WHUXGA              # 7680x4800
        -soll_xmaly QUHD                # 15360x8640


### einen Film in MP4 + MKV/WebM umwandeln

will man einem Film eine MP4- und eine MKV-Version (wenn es Untertitel gibt, dann MKV, wenn es keine gibt, dann WebM) haben, bei der die 4. Tonspur (Deutsch) an die erste Stelle verschoben wird, dann würde das beispielsweise so aussehen:
  > Film2MP4+MKV_WebM.sh -q Film.mpg -z Film -ton 3,0,1,2,4

will man aus einem Film einen Ausschnitt als MP4- und als MKV-Version (wenn es Untertitel gibt, dann MKV, wenn es keine gibt, dann WebM) haben, dann würde das beispielsweise so aussehen:
  > Film2MP4+MKV_WebM.sh -q Film.mpg -z Film -schnitt "3538.9-3553.2"

will man in dem Ausschnitt auch die Tonspuren vertauschen (wie im Beispiel oben), dann würde das beispielsweise so aussehen:
  > Film2MP4+MKV_WebM.sh -q Film.mpg -z Filmausschnitt -schnitt "3538.9-3553.2" -ton 3,0,1,2,4
  > ls -1
  Film.mpg
  Filmausschnitt.mp4
  Filmausschnitt.mkv

oder (wenn der Film keine Untertitel enthält)

  > ls -1
  Film.mpg
  Filmausschnitt.mp4
  Filmausschnitt.webm

Der Vorteil von WebM ist, dass es kompatibler ist, der Vorteil vom MKV ist, dass es alle Untertitelformate verarbeiten kann.
