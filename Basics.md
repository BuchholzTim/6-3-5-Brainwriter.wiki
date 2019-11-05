### Konzeptpapier für die Projektarbeit/Prüfungsleistung in Frameworkbasierte UI-Entwicklung

### Wintersemester 2019/2020

#### Projektname

*6-3-5 Brainwriter*

#### Grundidee der Anwendung

Zur Unterstützung bei der Durchführung der Kreativmethode *6-3-5* soll eine Web-Applikation entwickelt werden. Diese soll die Arbeit mit Stift und Papier ersetzen. 

#### Features der Anwendung

##### Grundfunktionalität

+ 6-3-5 Standardablauf muss absolvierbar sein
  <img src="https://i.imgur.com/awLAvol.png" style="zoom: 50%;" />
+ Synchrone Zeitgebung
+ Zeilen rundenweise freigeben
+ Thema/Überschrift
+ Beitrittsmöglichkeit anbieten (Code, QR, URL, etc...)
+ *Lesezeit* zwischen runden (~ 10 Sekunden)
+ Moderator-Ansicht (Starten, Pausieren, Thema wählen, etc.)
+ *Fertigansicht*
  + Master:
  + Client:
+ PC (Firefox, Chrome)

##### Zusatzfeatures

+ Personalisierbarkeit der Parameter
  + Zeit pro Iteration anpassbar
  + Anzahl teilnehmender Personen
  + Anzahl der Ideen 
  + Lesezeit
+ Mehrere Gruppen (pro Thema)
+ Export der Ergebnisse (e.g. PDF)
+ Voting System
  + Top-Ideen
+ Präsentation der Top-Idee (Voting System (in verschiedenen Richtungen: Tags: Teuerste, Beste, Einfachste,...)
+ Historie über vergangene 6-3-5-Runden
+ Multilingual
+ Responsive Design 

#### Verwendete Technologie und Framework

<u>React & Express:</u>

Express ist eine der gängigsten Backend-Lösungen für Web-Development. Es baut auf NodeJS auf und bietet zusätzlich noch Features speziell für Web-Development, welche darauf abzielen den Code einfacher zu gestalten und doppelten Code zu vermeiden.

Express wird dabei im Frontend meistens von Angular oder React ergänzt (siehe MEAN-Stack und MERN-Stack). Hierbei sind für die angedachten Zwecke beide Frameworks angemessen. React zeichnet sich jedoch durch die (angebliche) schnelle Erlernbarkeit aus, welche für unser Projektteam essentiell ist.