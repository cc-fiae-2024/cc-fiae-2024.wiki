Nachfolgend werden [Entscheidungen im Bezug auf die Software-Architektur](https://adr.github.io/) festgehalten.

## Software-Architektur

### Monolith versus Microservices

#### Kontext und Problemdefinition

Im Hinblick auf den gesetzten Zeitrahmen von weniger als vier Wochen, unterschiedlichen Vorerfahrungen haben wir den Wunsch, eine Web-Anwendung präsentieren zu können.

#### Erwogene Optionen

* Monolith
* Microservices

#### Entscheidung

Wir haben uns für einen Monolithen entschieden, weil dieser gerade in der Anfangsphase eines Prototypen leichter zu verstehen und zu warten ist. Dieser beinhaltet Backend und Frontend und spricht mit einer Datenbank.

## Technologie-Stack

### Backend in PHP / Laravel

#### Kontext und Problemdefinition

Um Erfahrungen in einem praxisähnlichen Umfeld sammeln zu können, haben wir unsere Vorerfahrungen mit serverseitigen Programmiersprachen vergleichen.

#### Erwogene Optionen

* Java
* JavaScript
* PHP

#### Entscheidung

Die größte Schnittmenge gibt es bei PHP und JavaScript. Aufgrund der leichten Verfügbarkeit wird das Backend in PHP geschrieben.
Laravel eignet sich für die schnelle Entwicklung und ist am Markt gefragt.

### Breeze oder Jetstream

#### Kontext und Problemdefinition

Breeze ist leichter zu erlernen, aber Jetstream bietet mehr Funktionalität. Im Hinblick auf die Domäne brauchen wir gruppenbasierte Autorisierung.

#### Erwogene Optionen

* Breeze
* Jetstream

#### Entscheidung

Wir haben das Repo mit Jetstream erzeugt, um weniger eigenen Code schreiben zu müssen und stattdessen von der Laravel-Community zu profitieren.

### Frontend

#### Kontext und Problemdefinition

Um unsere Erwartungen an Barrierefreiheit zu erfüllen, wollen wir nur dort Frontend-Technologien einsetzen, wo sie mit Laravel zusammenarbeiten.

#### Erwogene Optionen

* Vue
* React
* Alpine
* Blade

#### Entscheidung

Wir haben uns für vollständige serverseitiges Rendering mit Blade entschieden, um die Lernkurve gering zu halten.

### Datenbank

#### Kontext und Problemdefinition

Wir wollen eine relationale Datenbank verwenden, um Einträge zu persistieren. Wir rechnen mit mehr als einem gleichzeitigen Zugriff.

#### Erwogene Optionen

* SQLite
* MariaDB
* MySQL
* PostgreSQL
* Dateisystem

#### Entscheidung

Wir haben uns für MariaDB entschieden, weil dies größtenteils kompatibel zu MySQL ist, während es gleichzeitig in vielen LAMP (Linux, Apache, MySQL, PHP) angeboten wird.

### Testing-Framework

#### Kontext und Problemdefinitionen

Um Qualität sichern zu können, wollen wir Unit Tests schreiben. Diese werden lokal und in einer CI ausgeführt.

#### Erwogene Optionen

* PHPUnit
* Pest

#### Entscheidung

Wir haben uns für Pest und damit BDD (Behaviour Driven Development) entschieden, weil sich damit Tests leichter lesen lassen.
