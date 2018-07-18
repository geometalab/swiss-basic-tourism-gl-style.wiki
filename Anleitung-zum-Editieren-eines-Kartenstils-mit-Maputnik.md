Erstellt am 2018-07-18 von lvonnied

Diese Anleitung („Howto“) richtet sich an alle Karten-Interessierten vor allem aber an Kartografinnen und Kartografen. Zur Bedienung des Editors sind keine besonderen technischen Kenntnisse nötig, hingegen sind kartografische Grundkenntnisse von Vorteil. Feedback zu dieser Anleitung bitte als „Issue“ oder aber als Mail an Stefan Keller sfkeller@hsr.ch . 

Maputnik (maputnik.com) ist ein Online-Grafikeditor, mit dem moderne Webkarten entworfen werden können. Der Editor basiert auf der Mapbox GL JS Styling-Sprache sowie auf Geodaten von OpenStreetMap, die zu Vector Tiles aufbereitet wurden und online zur Verfügung stehen. 

Als Einstieg in Maputnik empfehlen wir folgendes gute Video-Tutorial, das zeigt wie man ohne Vorgaben eine Karte erstellt: https://youtu.be/XoDh0gEnBQo (Dauer ca. 7 Minuten).

![editor screenshot](https://user-images.githubusercontent.com/32079035/42888125-d53397fc-8aa7-11e8-8cf1-217ecc9af07f.png)

_Abbildung 1: Screenshot des Maputnik-Editors_

## Vorbereitung

Als Software wird nur ein Internet-Browser benötigt. 

Einige nützliche Schriften (sog. „Glyphs“) sind vordefiniert. Signaturen (sog. „Sprites“) können von den vordefinierten Styles übernommen werden. Eigene Signaturen - also typischerweise Punktsymbole – bereitzustellen ist etwas aufwändiger und hier noch nicht beschrieben. 

Gehen Sie zur Vorbereitung auf die Webseite http://maputnik.com/ und öffnen Sie den „Empty Style“. Mit diesem Style beginnen Sie, mit einer weissen Fläche. Sie können auch Beispiel-Styles aus der vordefinierten Liste gewählt werden, die dann nach Belieben angepasst und lokal gespeichert werden können.

Danach gehen Sie auf „Data Sources“ und wählen den Service „OpenMapTiles“ aus, wie in Abbildung 2 gezeigt.

![add source](https://user-images.githubusercontent.com/32079035/42888300-416f481c-8aa8-11e8-8bab-d0d84d77699c.png)

_Abbildung 2: Quelle hinzufügen_

## Arbeiten mit OpenMapTiles

Auf der Webseite https://openmaptiles.org/schema/ sieht man die einzelnen Ebenen von OpenMapTiles. Mit diesem Schema lässt es sich sehr einfach mit Maputnik arbeiten. Wenn Sie zum Beispiel alle Seen anzeigen wollen, können Sie folgendermassen mit der Webseite arbeiten:

Suchen Sie auf der Webseite, auf der linken Seite im Menu, nach dem Layer „water“. Sie werden dort folgenden Text finden:

![layer](https://user-images.githubusercontent.com/32079035/42888477-a74769da-8aa8-11e8-8352-1b4da4ed353d.png)

_Abbildung 3: Informationen zur Ebene „water“_

Der Layer „water“ ist der „Source Layer“ für Maputnik. Sie können nur diesen angeben, wenn Sie alle Werte von „water“ anzeigen wollen. In diesem Fall „ocean“, „lake“ und „river“. 

Fügen Sie diesen Layer zuerst hinzu.

![add layer](https://user-images.githubusercontent.com/32079035/42888583-d7c1c09c-8aa8-11e8-843a-6a3e576959a2.png)

_Abbildung 4: Hinzufügen eines Layers im Maputnik-Editor_

Wir wollen nun aus dem Source Layer „water“ nur die Seen anzeigen. Dazu müssen Sie zuerst nachschauen, unter welchem „Field“ der Wert sich befindet und diesen herausfiltern. In diesem Fall befindet sich „See“ unter „class“ mit dem Wert „lake“, wie Sie in Abbildung 4 sehen. Diese Werte können Sie dem Layer „See“ unter Filter eingeben, wie in Abbildung 5 dargestellt.

![filter](https://user-images.githubusercontent.com/32079035/42888627-ee5e8f38-8aa8-11e8-976b-2f856b6c75d3.png)

_Abbildung 5: Hinzufügen eines Filters im Maputnik-Editor_

Nun haben Sie erfolgreich Ihre erste Ebene im Maputnik-Editor hinzugefügt. Für weitere Ebenen, können Sie genau so vorgehen. Achten Sie darauf, dass einige Werte nicht immer unter dem Feld „class“ zu finden sind, sondern auch unter Feldern wie „subclass“ oder Ähnlichem. Es kann auch vorkommen, dass gewisse „Tags“ von OpenStreetMap nicht auf OpenMapTiles zu finden sind. In diesem Fall wurde dieser „Tag“ noch nicht dem Schema hinzugefügt.

Um den von Ihnen editierten Style zu speichern, müssen Sie lediglich auf die Schaltfläche „Export“ klicken. Danach wird Ihr Browser eine Datei (JSON-Format) herunterladen, in der sich alle Informationen der Karte befinden. Wenn Sie an Ihrer Karte weiterbearbeiten möchten, können Sie im Maputnik-Editor auf „Öpen“ klicken und Ihre heruntergeladene, bzw. irgendeine lokale JSON-Datei hochladen.

Nun steht nichts mehr im Wege, eine schöne Karte zu entwerfen und sich mit den modernsten Technologien von Webkarten zu befassen.