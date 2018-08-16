# fancyBox
Das fancy Lightbox Plugin für moziloCMS

## Funktionalität
Das fancyBox Plugin stellt eine Zoomfunktion für Inhaltselemente wie Bilder, Galerien, Inlinecontent und Links bereit, welche sich in einer anpassbaren Lightbox öffnen.

## Vorraussetzungen
Folgende Vorraussetzungen sind für das fancyBox Plugin notwendig:
- moziloCMS ab Version 2.0
- Aktiviertes Javascript im Browser

## Download
[fancyBox-master.zip](https://github.com/devmount-mozilo/fancyBox/archive/master.zip) [~188 KB]

## Installation

#### moziloCMS Installer
Das Plugin kann im moziloCMS Backend unter _Plugins_ installiert werden. Dazu die gepackte Plugindatei auswählen (.zip-Datei mit exakt dem gleichen Namen wie das Plugin selbst) und mit _Install_ bestätigen. Das jetzt aufgeführte fancyBox Plugin kann nun aktiviert und konfiguriert werden.

#### Manuell
Zur manuellen Installation des Plugins, wird ein Serverzugang wie FTP oder SSH benötigt.
- Die .zip-Datei entpacken und den Ordner fancyBox in das Pluginverzeichnis: `<moziloroot>/plugins/` von Mozilo hochladen.
- Ordner- und Dateirechte (chmod) auf 777 für Ordner und 666 für Dateien setzen.
- Im Backend unter Plugins das jetzt aufgeführte fancyBox Plugin aktivieren und die gewünschte Konfiguration setzen.

## Pluginsyntax

    {fancyBox|image|<gallery>|<file>|<remote>}

Zeigt Bilder und Galerien in der fancyBox an.

1. Parameter `<gallery>`:
Hier den Namen einer in moziloCMS existierenden Galerie angeben.
2. Parameter `<file>`:
Hier den Dateinamen eines in moziloCMS existierenden Bildes angeben. Ist der Parameter `<gallery>` gesetzt, muss der Dateiname eines Bildes in der angegebenen Galerie existieren. Ist der Parameter `<gallery>` nicht gesetzt, wird das Bild nicht aus einer Galerie, sondern aus dem Dateisystem geladen und es muss der Dateiname mit Kategorie angegeben werden. Mehr dazu unten unter Beispiel.
3. Parameter `<remote>`:
Optionaler Parameter. Hier kann Text eingegeben werden, welcher anstatt des Vorschaubildes / der Vorschaubilder als Link angezeigt wird. Damit können Bilder und Galerien auch über einen einfachen Link geöffnet werden. Leer lassen, wenn die Vorschaubilder angezeigt werden sollen.
Hinweis: Mindestens einer der Parameter `<gallery>` und `<file>` muss gesetzt sein, andernfalls wäre nicht definiert, was ausgegeben werden soll.

```
{fancyBox|inline|<text>|<content>|<title>}
```
Zeigt Direktinhalte (wie Text oder moziloCMS Syntax) in der fancyBox an.

1. Parameter `<text>`:
Hier den zu verlinkenden Text angeben (kann auch moziloCMS Syntax sein).
2. Parameter `<content>`:
Hier den Inhalt angeben, welcher in der fancyBox angezeigt werden soll.
3. Parameter `<title>`:
Optionaler Parameter. Hier kann ein Titel für die Inhaltsbox angegeben werden.

```
{fancyBox|link|<text>|<url>|<title>} 
```
Zeigt verlinkte Inhalte in der fancyBox mittels Iframe an.

1. Parameter `<text>`:
Hier den zu verlinkenden Text angeben (kann auch moziloCMS Syntax sein).
2. Parameter `<url>`:
Hier den kompletten Link (mit http) angeben.
3. Parameter `<title>`:
Optionaler Parameter. Hier kann ein Titel für den Linkinhalt angegeben werden.

## Administratoreinstellungen
Folgende Administratoreinstellungen sind für dieses Plugin möglich (Defaultwerte sind im Backend grau in eckigen Klammern dargestellt):

#### Hintergrundfarbe
- _R_: Der Farbwert für Rot (0 - 255).
- _G_: Der Farbwert für Grün (0 - 255).
- _B_: Der Farbwert für Blau (0 - 255).
- _Alpha_: Der Wert für den Alpha-Kanal (Transparenz) (0.0 - 1.0).

#### Abstände (px)
- _Innenabstand zwischen Inhalt und fancyBox Rand_: (0 - 999).
- _Außenabstand zwischen Ausgabefenster und fancyBox (mindestens)_: (0 - 999).

#### Abmessungen (px)
- _Breite_: für inline und link (0 - 9999).
- _Höhe_: für inline und link (0 - 9999).
- _Mindestbreite_: für inline und link, Breite für Vorschaubilder aus der Dateiliste (0 - 9999).
- _Mindesthöhe_: für inline und link, Höhe für Vorschaubilder aus der Dateiliste (0 - 9999).
- _Maximalbreite_: für inline und link (0 - 9999).
- _Maximalhöhe_: für inline und link (0 - 9999).
- _Thumb Breite_: für Bilder aus der Dateiliste (0 - 9999).

#### Größe und Position
- _Automatische Größe_: Größe automatisch an Inhalt anpassen
- _Automatische Größenanpassung bei Änderung der Fenstergröße_: Größe automatisch anpassen bei Änderung des Viewports (Ausgabefenster).
- _Automatisch im Ausgabefenster zentrieren_
- _Einpassung ins Ausgabefenster_

#### Scrolleiste
- _Verhalten der Scrollleiste_: Konfiguration der Scrollleiste für Inhalt der fancyBox:
    - Automatisch
    - Immer da
    - Niemals da
    - Sichtbar

#### CSS-Klasse
- _Eigene CSS-Klasse_: Hier kann eine eigene CSS-Klasse für die fancyBox definiert werden.

#### Navigation
- _Navigationspfeile anzeigen_
- _Schließen-Button anzeigen_
- _Beim Klick auf den Inhalt schließen_
- _Beim Klick auf den Inhalt vorwärts navigieren_
- _Scrollen mit der Maus aktivieren_

#### Slides
- _Autoplay_
- _Schleife: Nach Ende der Slideshow wieder von vorn beginnen_
- _Anzeigedauer einzelner Slides bei Autoplay (ms)_: (0 - 99999)
- _Anzahl an Bildern, welcher vorab geladen werden sollen_: (0 - 99)

#### Animations-Effekt
- _Öffnen,Schließen,Vor,Zurück_:
    - Fade
    - Elastisch
    - Kein Effekt

#### Effektdauer (ms)
- _Öffnen,Schließen,Vor,Zurück_: (0 - 9999)

## Beispiel

#### Einzelbild einer Galerie

    {fancyBox|image|@=fancyboxtest=@|01.jpg}
    {fancyBox|image|@=fancyboxtest_2=@|singapore.jpg|Ein einzelnes Galeriebild öffnen}

Ausgabe:

![fancybox1](https://cloud.githubusercontent.com/assets/5441654/24427067/fbe28586-1409-11e7-84f7-65c9b4b34426.gif)

#### Komplette Galerie

    {fancyBox|image|@=fancyboxtest=@}
    {fancyBox|image|@=fancyboxtest_2=@||Eine komplette Galerie öffnen}

Ausgabe:

![fancybox2](https://cloud.githubusercontent.com/assets/5441654/24427068/fbf9ce80-1409-11e7-959e-25ca57d0cc70.gif)

#### Einzelbild aus der Dateiliste

    {fancyBox|image||@=Develop/moziloCMS/Plugins:fancybox_test.jpg=@}
    {fancyBox|image||@=Develop/moziloCMS/Plugins:fancybox_test.jpg=@|Ein einzelnes Bild aus der Dateiliste öffnen}

Ausgabe:

![fancybox3](https://cloud.githubusercontent.com/assets/5441654/24427070/fc0b5696-1409-11e7-84da-418024ab0be4.gif)

#### Inline Text

    {fancyBox|inline|Öffne inline Text|
      [ueber1|Lorem Ipsum]
      [zentriert|Das hier ist [fett|mal] einfach ein test.]
    |Titel zum Inhalt}

Ausgabe:

![fancybox4](https://cloud.githubusercontent.com/assets/5441654/24427069/fc0b4138-1409-11e7-94d7-9bd0b9147930.gif)

#### moziloCMS Seite

    {fancyBox|inline|Zur Startseite|[include|@=Home:Home=@]|Home}

Ausgabe:

![fancybox5](https://cloud.githubusercontent.com/assets/5441654/24427072/fc0cd638-1409-11e7-86e2-c9c8d042ff59.gif)

#### Link

    {fancyBox|link|Öffne den Link|http://www.devmount.de|Website von DEVMOUNT}

Ausgabe:

![fancybox6](https://cloud.githubusercontent.com/assets/5441654/24427071/fc0c8ade-1409-11e7-8049-d0a4f0c3f7fc.gif)

#### Hinweis:
Das fancyBox Plugin erkennt nicht existierende Bilder / Galerien und quittiert diese mit einer Fehlermeldung.

## Lizenz
Das Plugin steht unter der [Creative Commons Attribution-NonCommercial 3.0](http://creativecommons.org/licenses/by-nc/3.0/) und darf für private, nicht kommerzielle Websites und Projekte verwendet werden (Siehe [Lizenz von fancyapps](http://www.fancyapps.com/fancybox/#license)). Jegliche Hinweise auf Autor und Urheber müssen erhalten bleiben.

## Sonstiges

#### Quellen
fancyBox Script von Janis Skarnelis  
https://github.com/fancyapps/fancyBox/

#### Sprachen
- Frontend: Deutsch, Englisch
- Backend: Deutsch, Englisch

---

Falls dir dieses Plugin gefällt — ich freue mich immer über eine kleine Unterstützung:

<p align="center">
  <a href="https://www.buymeacoffee.com/devmount" target="_blank">
  <img alt="Spendiere mir einen Kaffee" title="Spendiere mir einen Kaffee" src="https://user-images.githubusercontent.com/5441654/44213163-60a91100-a16d-11e8-9d5d-7d862cae7b7c.png">
  </a>
</p>