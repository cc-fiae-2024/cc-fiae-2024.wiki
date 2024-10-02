# Installation Laravel 11 + Jetstream + Sail

> Achtung - dieser Artikel beschreibt die Einrichtung des Projektes von Beginn an.  
> Für die Einrichtung des bestehenden Projektes bitte die Installationsanleitung hinzuziehen!

## Initiales Setup
- PHP 8
- [Composer](https://getcomposer.org/)
- [Laravel Installer](https://laravel.com/docs/11.x#creating-a-laravel-project)
- [Node.js](https://nodejs.org/en/download/) (hier wurde Version 20 LTS genutzt)

## Installation von Laravel 11 per CLI installer

1. Ausführung des Befehls:

```bash
laravel new cc-fiae-2024 --jet --stack=livewire --api --dark --teams --database=mariadb --verification --pest --github --organization=cc-fiae-2024
```

> `laravel new cc-fiae-2024` erstellt ein neues Laravel Projekt im Ordner cc-fiae-2024  
> `--jet` überspringt die Frage ob JetStream oder Breeze installiert werden darf (hier wird JetStream installiert)  
> `--stack=livewire` überspringt die Frage, ob Livewire oder Vue mit Inertia installiert wird (hier wird Livewire installiert)  
> `--api` fügt API support für granularen API Zugriff einzelner Benutzer hinzu  
> `--dark` fügt Dark Mode Support in JetStream hinzu  
> `--teams` fügt Teams Support in JetStream hinzu  
> `--verification` fügt E-Mail Verifizierung in JetStream hinzu  
> `--database=mariadb` setzt MariaDB als Standard-Datenbank  
> `--pest` nutzt Pest statt PHPUnit als Standard Testing Framework
> 
> `--github` benötigt eine authentifizierte `gh` [CLI](https://cli.github.com/), kann optional weggelassen werden  
> `--organization=cc-fiae-2024` fügt das Repository dieser (cc-fiae-2024) GitHub Organisation hinzu, nur in Verbindung mit `gh` möglich und als private Person nicht notwendig - es wird dann im eigenen Profil das Repository angelegt 

Alternativ kann auch nur `laravel new cc-fiae-2024` ausgeführt werden - hier kann man dann interaktiv die Technologien und Frameworks auswählen, der obere Befehl dient als "Einzeiler".

2. Es wird nur nach optionalen Features gefragt (alle sollten angehakt sein) - Wir bestätigen mit "Enter"

3. Es kommt die Frage "New database migrations were added. Would you like to re-run your migrations?" [ ] Yes [x] No
  - Wir haben noch keine Datenbank, also wählen wir "No"

## Laravel Sail / Docker

[Sail](https://laravel.com/docs/11.x/sail) ist ein Wrapper, um Laravel einfach im Docker Kontext nutzen zu können.  
Zu diesem Zweck müssen Docker und Docker Compose installiert sein.

Da Sail bereits Teil von neueren Laravel Installationen ist, muss nur folgender Befehl ausgeführt werden, um die docker-compose.yml vorkonfigurieren zu lassen sowie die entsprechenden Images herunterzuladen:
 
```bash
php artisan sail:install --with=mailpit,mariadb,selenium
```

Die hiermit erstellte docker-compose.yml liegt bereits im Repository und kann nach Belieben angepasst werden.  
Außerdem kann mit einem `$ php artisan sail:publish` die gesamte Konfiguration der Docker Images in das Repository kopiert werden - _dies ist bisher allerdings nicht geschehen_. Sollte der Bedarf bestehen, werden die Images selbst verwaltet.

Nun können die Container gestartet werden.
> Da der `sail` Befehl einige Umgebungsvariablen wie `$WWW_USER` setzt, die für manche Berechtigungen wichtig sind, empfiehlt es sich hier, diesen auch zu nutzen. Ansonsten kann `./vendor/bin/sail` in den folgenden Befehlen durch `docker compose` ersetzt werden, so z.B. `docker compose up -d`.

Mit folgendem Befehl werden die Container im Hintergrund (`-d` steht für "detached") gestartet:  
```bash
./vendor/bin/sail up -d
```

Zu beachten bei folgendem Hinweis:
> Error response from daemon: Ports are not available: exposing port TCP 0.0.0.0:80 -> 0.0.0.0:0: listen tcp 0.0.0.0:80: bind: address already in use

Sollte bereits ein Webserver lokal laufen, der Port 80 nutzt (z.B. weil XAMPP installiert wurde), muss in der `.env` Datei ein `APP_PORT` definiert werden, der mit einem Port versehen wird, der noch nicht auf dem System belegt ist - üblich ist zum Beispiel 8000 oder 8080.  
Das selbe gilt für MariaDB auf Port 3306 - ist der Port lokal bereits gelegt, kann in der `.env` die Variable `FORWARD_DB_PORT` mit einem Port definiert werden, der nicht belegt ist.  
Anschließend kann der Befehl erneut ausgeführt werden, um die Container zu starten.

Wenn es keine weiteren Meldungen gab, sollte die Laravel App unter [localhost](http://localhost) oder [127.0.0.1](http://127.0.0.1) erreichbar sein. Auf aktuellem Stand sollte eine Fehlerseite ("Internal Server Error") erscheinen, weil noch keine Datenbankverbindung besteht.

## Datenbank

Damit die Laravel Applikation auch mit einer Datenbank kommunizieren kann, muss die Datenbankverbindung korrekt konfiguriert sein.

### Mit Sail / Docker

Im Setup mit Sail ist die Konfiguration der Datenbankverbindung bereits automatisch geschehen - die `.env` Datei wurde mit dem Ausführen des `sail:install` Befehls entsprechend angepasst.

Um Funktionalität der Applikation zu gewährleisten, müssten die Datenbank-Migrationen ausgeführt werden:  
```bash
./vendor/bin/sail artisan migrate
```

Der Output sollte in etwa wie folgt aussehen:

![grafik](https://github.com/user-attachments/assets/11639a55-49c6-459a-b51d-be65f21c17d4)

### Nativ / ohne Docker

Dieser Artikel befasste sich bisher noch nicht mit der Einrichtung eines MySQL oder MariaDB Servers im Rahmen des Setups.  
Davon ausgehend, dass bereits ein MySQL oder MariaDB Server lokal läuft, kann die `.env` anfolgenden Konfigurationswerten angepasst werden:
- DB_CONNECTION=[mariadb|mysql]
- DB_HOST=[IP oder Hostname des Servers]
- DB_PORT=[Port des Servers]
- DB_DATABASE=[Datenbankname, z.B. cc_fiae_2024]
- DB_USERNAME=[Datenbankbenutzername]
- DB_PASSWORD=[Datenbankpasswort]

Ist die Konfiguration angepasst, so können die Migrationen mit folgendem Befehl ausgeführt werden:
```bash
php artisan migrate
```

Der Output sollte in etwa 1:1 wie im vorrangegangen Abschnitt "Sail / Docker" aussehen.

# Deployment auf Uberspace

Die folgenden Schritte wurden getätigt, damit automatisierte Deployments auf Deployer ausgeführt werden können:

1. Per SSH auf den Uberspace Server verbinden
2. SSH Key Pair für das Deployment __auf diesem Uberspace Server__ erstellen und im Repository hinzufügen:
    - `ssh-keygen -t ed25519 -C "GitHub Deployment Key"`
    - Inhalt des Public Keys kopieren
    - Unter der [Settings -> Deploy keys](https://github.com/cc-fiae-2024/eventguru-app/settings/keys) Seite den Key einfügen und mit read-only Berechtigungen hinzufügen
3. GitHub Server zu known_hosts hinzufügen
    - Entweder den Inhalt [dieser Seite](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints) in `~/.ssh/known_hosts` hinzufügen...
    - ... oder per `ssh -T git@github.com` die Verbindung testen und die Frage `Are you sure you want to continue connecting (yes/no)?` mit `yes` beantworten

Da die aktuelle Config in `deployer.yml` bereits vorliegt, muss kein initiales Setup mehr erledigt werden.  
Ansonsten würde man bei einer neuen Einrichtung ein `vendor/bin/dep init` ausführen und dort die Fragen entsprechend beantworten.  
Der Deployment Pfad sollte z.B. immer `/var/www/virtual/DEIN_UBERSPACE_NAME/eventguru` sein, während der Host vom Uberspace abhängt.

## Aktueller Stand

- Laravel ist mit einigen zusätzlichen Paketen installiert
- Docker ist über Laravel Sail konfiguriert und läuft mit vier Containern:
  - "laravel.test" als PHP Container
  - MariaDB für die Datenbank
  - Mailpit als Mail-Catcher
  - Selenium für ggfs. anfallende E2E-Tests
- Folgende Services sollten unter ihren exposed Ports in Docker vom System aus erreichbar/aufrufbar sein:
  - Laravel (Port 80 oder `APP_PORT`, [localhost](http://localhost) oder [127.0.0.1](http://127.0.0.1)
  - Mailpit (Port 8025 oder `FORWARD_MAILPIT_PORT`, [localhost](http://localhost:8025) oder [127.0.0.1](http://127.0.0.1:8025)
  - MariaDB ist unter Port 3306 oder `FORWARD_DB_PORT` z.B. von einer MySQL GUI, SQL Tools in VSCode oder vergleichbarem erreichbar