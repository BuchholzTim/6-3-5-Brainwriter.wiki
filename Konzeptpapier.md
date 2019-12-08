### Projektarbeit/Prüfungsleistung in Frameworkbasierte UI-Entwicklung

### Wintersemester 2019/2020

#### Projektname

*6-3-5 Brainwriter*

#### Grundidee der Anwendung

Zur Unterstützung bei der Durchführung der Kreativmethode *6-3-5* soll eine Web-Applikation entwickelt werden. Diese soll die Arbeit mit Stift und Papier ersetzen. 

#### Features der Anwendung

##### Grundfunktionalität


- [x] Synchrone Zeitgebung
- [x] Zeilen sollen rundenweise freigegeben werden
- [x] Thema/Überschrift muss jederzeit ersichtlich sein
- [x] Beitrittsmöglichkeit anbieten (Code, QR, URL, etc...)
- [x] *Lesezeit* zwischen runden (~ 10 Sekunden)
- [x] Moderator-Ansicht (Starten, Pausieren, Thema wählen, etc.)
- [x] Übersichts-Seite nach erfolgreichem Abschluss
- [x] Zielplatform: Desktop-Browser
- [x] 6-3-5 Standardablauf muss absolvierbar sein
  <img src="https://i.imgur.com/awLAvol.png" style="zoom: 33%;" />

##### Zusatzfeatures

- [ ] Parameterkonfiguration
  - [x] Zeit pro Runde
  - [x] Anzahl teilnehmender Personen
  - [ ] Anzahl Ideen pro Person
  - [ ] Lesezeit pro Runde
- [ ] Mehrere Kleingruppen pro Thema
- [ ] Export der Übersichts-Seite
- [ ] Voting System
  - [ ] Präsentation der Ideen nach Ranking
- [ ] Historie über vergangene 6-3-5 Runden
  - [ ] Über Join-Code
  - [ ] Über Historie in Account
- [ ] Multilingual
- [ ] Responsives Design

#### Verwendete Technologie und Framework

<u>React & Express:</u>

Express ist eine der gängigsten Backend-Lösungen für Web-Development. Es baut auf NodeJS auf und bietet zusätzlich noch Features speziell für Web-Development, welche darauf abzielen den Code einfacher zu gestalten und doppelten Code zu vermeiden.

Express wird dabei im Frontend meistens von Angular oder React ergänzt (siehe MEAN-Stack und MERN-Stack). Hierbei sind für die angedachten Zwecke beide Frameworks angemessen. React zeichnet sich jedoch durch die (angebliche) schnelle Erlernbarkeit aus, welche für unser Projektteam essentiell ist.