## Layout-Templates
Mit den verschiedenen Templates für das Layout wird zum Beispiel die Schriftgröße oder die Textanordnung geändert.

#### block-herotext.html
* Bei diesem Layout ist die Schrift groß und der Text wird somit hervorgehoben. Dieses ist vor allem für kurze und wichtige Textpassagen gut geeignet.

<a href="https://ibb.co/S7SYCjf"><img src="https://i.ibb.co/93PK5DZ/Screenshot-120.png" alt="Screenshot-120" border="0"></a>

#### block-simpletext.html
* Das ist der Standard-Text mit Überschrift. Die Überschrift wird automatisch über den angegebenen title aus dem Front Matter generiert.

<a href="https://ibb.co/sK1c93f"><img src="https://i.ibb.co/hBdrF86/Screenshot-114.png" alt="Screenshot-114" border="0"></a>

#### block-simpletext-2cols.html
* Hier wird auch der Standard-Text verwendet, jedoch mit einem 2-Spalten-Raster. Dabei muss bei der Erstellung der Seite darauf geachtet werden, dass `<!--more-->` zwischen dem Text für die linke und die rechte Spalte eingefügt wird.

<a href="https://ibb.co/CJhtTz3"><img src="https://i.ibb.co/LQnP28X/Screenshot-118.png" alt="Screenshot-118" border="0"></a>

#### block-simpletext-2colsWithHeadlineOnTop.html
* Zu den 2 Spalten ist hier zusätzlich noch die Überschrift zu sehen

<a href="https://ibb.co/rcWhNBk"><img src="https://i.ibb.co/nnWytXr/Screenshot-117.png" alt="Screenshot-117" border="0"></a>


## Front Matter 
Das Front-Matter muss immer das Erste in der Datei sein und sieht zum Beispiel für einen Baustein auf der Startseite so aus:
```
---
titel: Prüfung
layout: block-simpletext
kuerzel: fddw
additionalClasses: has-top-seperator
---
```
Hier sollte dann eins der oben genannten Layouts referenziert werden und ein Titel angegeben werden. 
`additionalClasses: has-top-seperator` sorgt dafür, dass eine Linie zu Beginn des Bausteins zu sehen ist. 

<a href="https://ibb.co/LkDbp49"><img src="https://i.ibb.co/WxNqKSB/Screenshot-119.png" alt="Screenshot-119" border="0"></a>

Wenn keine Linie gewünscht ist, kann einfach die ganze Zeile aus dem Front-Matter entfernt werden.

## Videos
- [Web Dev Webpage Pflege via GitHub](https://youtu.be/RcV-iZvvJIo)
- [Web Dev Webpage Pflege lokal](https://youtu.be/3T7zShF2ZVA)