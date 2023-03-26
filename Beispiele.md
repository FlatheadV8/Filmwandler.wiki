Hilfe:

    ~/bin/Filmwandler.sh -h

ein einfacher Aufruf:

    ~/bin/Filmwandler.sh -q Original_Film.mpeg -z Neuer_Film.mkv -titel "Titel vom Film" -k "Kommentar zum Film, ggf. aus Wikipedia oder ImDB"

Um Werbung aus dem Film rauszuschneiden, muß man dem Parameter ''-schnitt'', durch Komma getrennt, die Bereiche in Sekunden übergeben, die den Film enthalten und die Bereiche mit der Werbung einfach weglassen:

    ~/bin/Filmwandler.sh -q Original_Film.mpeg -z Neuer_Film.mkv -schnitt 610.6-2307.4,2711.3-5103.6,5441.6-7149.3,7386.5-10485

Die erste Fimsequenz vom Anfang bis zur ersten Pause geht von Sekunde ''610.6'' bis Sekunde ''2307.4'' u.s.w.
Die Zeiten kann man sehr schön ablesen, wenn der Film mit dem MPlayer auf der CLI gestartet wurde.

    Dann kann man mit den Pfeiltasten im Film spulen:
      ''[hoch]'' für Minutenweise vorspulen
      ''[runter]'' für Minutenweise zurückspulen
      ''[rechts]'' für 10-Sekundenweise vorspulen
      ''[links]'' für 10-Sekundenweise zurückspulen

Und mit ''[Leertaste]'' kann der Film angehalten werden (Stop/Play).

Sollen dann noch die Ton- und Untertitelspuren neu sortiert werden oder nicht alle übernommen werden, dann übergibt man der Option ''-ton'' die Nummern der Tonspuren, durch Komma getrennt, in der Reihenfolge wie man sie haben möchte und der Option ''-u'' in gleicher Weise die Untertitelspurennummern:

    ~/bin/Filmwandler.sh -q Original_Film.mpeg -z Neuer_Film.mkv -ton 4,5,6,7,0,1,2,3,8 -u 1,2,0,3,4,5

Es ist auch möglich, den einzelnen Spuren eine Sprache zuzuweisen, denn oft kommt es bei DVDs vor, dass die Ton- und Untertitelspuren "namenlos" sind.
Hierfür müssen die entsprechenden ISO-639-2-Codes (https://de.wikipedia.org/wiki/Liste_der_ISO-639-2-Codes) mit einem Doppelpunkt an die Spurnummer angehängt werden:

    ~/bin/Filmwandler.sh -q Original_Film.mpeg -z Neuer_Film.mkv -ton 4:deu,5:eng,6:fra,7:spa,0:ita,1:tur,2:rus,3:jpn,8:chi -u 1:deu,2:eng,0:fra,3:spa,4:ita,5:tur

Hier ein paar ausgewählte ISO-639-2-Codes:

    Chinesisch:  chi / zho
    Deutsch:     deu / ger
    Englisch:    eng
    Französisch: fra / fre
    Italienisch: ita
    Japanisch:   jpn
    Russisch:    rus
    Spanisch:    spa
    Türkisch:    tur

Bei der Beschriftung ist aber darauf zu achten, dass wenn beispielsweise im Originalfilm die 2. Untertitelspur (''1'', denn die Zählweise beginnt bei 0) in Deutsch ist, die Angabe auch ''1:deu'' lauten muß!

Wenn eine Beschriftung bereits im Originalfilm vorhanden ist, dann braucht sie nicht mit angegeben zu werden, denn dann wird diese auch für den neuen Film weiter verwendet.

Die Option ''-u =0'' entfernt alle Untertitelspuren:

    ~/bin/Filmwandler.sh -q Original_Film.mpeg -z Neuer_Film.mkv -ton 4,5,6,7,0,1,2,3,8 -u =0

**Only VP8 or VP9 or AV1 video and Vorbis or Opus audio and WebVTT subtitles are supported for WebM.**

Mit den Optionen ''-standard_ton 0 -standard_u 0'' setzt man die jeweils erste Spurt (Zählweise beginnt, wie immer, mit ''0'') als Voreinstellung:

    ~/bin/Filmwandler.sh -q Original_Film.mpeg -z Neuer_Film.mkv -ton 4,5,6,7,0,1,2,3,8 -u 1,2,0,3,4,5 -standard_ton 0 -standard_u 0

Und mit ''-soll_xmaly 1920x1080'' wird der Film mit der Full-HD-Auflösung erzeugt:

    ~/bin/Filmwandler.sh -q Original_Film.mpeg -z Neuer_Film.mkv -soll_xmaly 1920x1080

Das komplette Kommando mit all diesen Optionen würde dann beispielsweise so aussehen:

    ~/bin/Filmwandler.sh -q Original_Film.mpeg -z Neuer_Film.mkv -titel "Titel vom Film" -k "Kommentar zum Film, ggf. aus Wikipedia oder ImDB" -ton 4:deu,5:eng,6:fra,7:spa,0:ita,1:tur,2:rus,3:jpn,8:chi -u 1:deu,2:eng,0:fra,3:spa,4:ita,5:tur -standard_ton 0 -standard_u 0 -soll_xmaly 1920x1080 -schnitt 610.6-2307.4,2711.3-5103.6,5441.6-7149.3,7386.5-10485

Es ist auch möglich, alles in den Container WebM zu packen, nur dann benötigt man die Option ''-formal mkv'', damit im WebM-Container die Codecs verwendet werden, die vom Filmwandler normalerweise im MKV-Container gepackt werden.
Und sicherheitshalber sollten dann die Untertitel abgeschaltet werden, weil WebM die meisten Untertitelformate nicht kann.

    ~/bin/Filmwandler.sh -q Original_Film.mpeg -z Neuer_Film.webm -format mkv -titel "Titel vom Film" -k "Kommentar zum Film, ggf. aus Wikipedia oder ImDB" -ton 4:deu,5:eng,6:fra,7:spa,0:ita,1:tur,2:rus,3:jpn,8:chi -u =0 -standard_ton 0 -soll_xmaly 1920x1080 -schnitt 610.6-2307.4,2711.3-5103.6,5441.6-7149.3,7386.5-10485
