# Erläuterung

Diese Seite erläutert die Installation des bestehenden Projektes auf den verschiedenen Plattformen.

## Bedingungen

Folgende Software ist Voraussetzung:

Mit Docker:
- git
- Docker
- [Docker Compose](https://github.com/docker/compose/releases/) (von GitHub, weil die Version in den Distributionen nicht funktioniert)

Ohne Docker:
- git
- PHP 8.1/8.2/8.3 mit folgenden Erweiterungen:
  - pdo-mysql
  - xml
- Composer
- Node.js (20 LTS bevorzugt)
- MariaDB Server

## Klonen des Projektes

```bash
git clone https://github.com/cc-fiae-2024/cc-fiae-2024.git
```

```bash
git clone git@github.com:cc-fiae-2024/cc-fiae-2024.git
```

## Windows

Für einen Schnellstart sollte auf Software zurückgegriffen werden, die die benötigten Services bereitstellt und verwaltet:
- [Laragon](https://laragon.org/download/) -> [Anleitung](#Laragon)
  - bringt wie XAMPP bereits PHP und MySQL mit, zusätzlich auch Composer und NodeJS (und damit das beste Gesamtpaket)
- [XAMPP mit PHP 8.2.x](https://www.apachefriends.org/download.html)
  - bringt PHP und MySQL mit
  - [Node.js](https://nodejs.org/en/download/prebuilt-installer/current) in Version 20.x wird zusätzlich benötigt
  - [Composer](https://getcomposer.org/download/) wird zusätzlich benötigt
- [Laravel Herd](https://herd.laravel.com/windows) + [Dbngin](https://dbngin.com/)
  - Herd hat eingebaute Datenbankverwaltung lediglich in der Pro Version, daher kann man hier DBngin hinzuziehen
  - Composer und Node.js sind bereits an Bord

### Laragon

1. Laragon herunterladen
2. PHP, Apache & Node.js updaten
3. Laragon zu PATH hinzufügen

## macOS

## Linux

Anpassen der `.env`-Datei:

```bash
cp .env.example .env
vim .env # Edit APP_PORT to 8080 for example, Add WWWGROUP=1000 and WWWUSER=1000 (see `id $USER` for value) at the end of the file.
```
Vergleiche [Error while installing Laravel in docker #RUN groupadd --force -g sail](https://stackoverflow.com/a/75070438)

Herunterladen und bauen der Docker-Images sowie Abhängigkeiten von PHP installieren:

```bash
composer install
./vendor/bin/sail up -d
./vendor/bin/sail artisan key:generate 
./vendor/bin/sail artisan migrate
./vendor/bin/sail npm install
./vendor/bin/sail npm run build
```