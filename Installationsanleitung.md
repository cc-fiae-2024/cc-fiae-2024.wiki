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