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
  - gd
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
2. Neue PHP, Apache & Node.js Versionen herunterladen und in Laragon importieren:
   - Apache 2.4.x: [Guide](https://github.com/leokhoa/laragon/wiki/%5BTutorial%5D-How-to-add-another-Apache-version)
     - [Download-Seite](https://www.apachelounge.com/download/) -> httpd-2.4.xx-yyyyy-win64-VS17.zip
   - PHP 8.3: [Guide](https://github.com/leokhoa/laragon/wiki/%5BTutorial%5D-How-to-add-another-PHP-version-(PHP-8.3.4))
     - [Download-Seite](https://windows.php.net/) -> PHP 8.3 -> VS16 x64 Non Thread Safe (zip)
     - Alternativ die "Quick Add" Funktion von Laragon verwenden: [Link](https://github.com/leokhoa/laragon/wiki/%5BTutorial%5D-How-to-add-another-PHP-version-(PHP-8.3.4)#quick-add)
   - Node.js: [Guide](https://github.com/leokhoa/laragon/wiki/%5BTutorial%5D-How-to-add-another-Node.js-version-to-Laragon)
     - [Download-Seite (Prebuilt Binaries)](https://nodejs.org/en/download/prebuilt-binaries) -> **v20.x (LTS)** for **Windows** running **x64**
3. Laragon zu PATH hinzufügen
    - Tools -> Path -> Add Laragon to Path
4. Laragon bzw. Dienste neu starten
5. Projekt in den `www` Ordner von Laragon kopieren/verschieben/klonen
6. In MySQL eine neue Datenbank anlegen, z.B. `eventguru`
7. Die `.env` Datei mit den Daten der Laragon-Installation anpassen:
    ```ini
    APP_URL=http://eventguru-app.test
    DB_CONNECTION=mysql
    DB_HOST=127.0.0.1
    DB_PORT=3306
    DB_DATABASE=eventguru
    DB_USERNAME=root
    DB_PASSWORD=    
    ```
8. Kommandozeile im Projekt-Ordner (z.B. `www/eventguru-app`) öffnen und nacheinander die Befehle zur Installation ausführen:
    ```bash
    composer install
    php -r "file_exists('.env') || copy('.env.example', '.env');"
    php artisan key:generate
    php artisan migrate
    npm install
    npm run build
    ```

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