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