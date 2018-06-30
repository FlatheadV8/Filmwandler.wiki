Welcome to the Filmwandler wiki!

Mit diesem Skript kann man einen beliebigen Film in eines von 6 sehr verbreiteten Formaten umwandeln:
* AVCHD:  .mp4  + H.264/AVC  + AAC
* DivX10: .mkv  + H.265/HEVC + AAC
* OGG:    .ogv  + Theora     + Vorbis
* WebM:  . webm + VP9        + Opus
* AVI:    .avi  + DivX5      + MP3
* 3GPP:   .3gp  + H.263      + AAC  (128x96 176x144 352x288 704x576 1408x1152)

---

Außer bei AVI- und 3GPP-Filmen werden automatisch die Bildauflösungen so umgerechnen, dass der neu erstellte Film quadratische Bildpunkte (Pixel) besitz, auch werden bei diesen Filmen automatisch schwarze Balken angefühgt um am Ende ein 4:3- oder 16:9-Format zu bekommen, wenn es nötig ist.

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
