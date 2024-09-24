# Installation Laravel 11 + Jetstream + Sail

## Vorab muss folgendes für eine initiale Einrichtung ohne Docker installiert werden:
- Installation PHP 8
- Installation von [Composer](https://getcomposer.org/)
- Installation vom [Laravel Installer](https://laravel.com/docs/11.x#creating-a-laravel-project)
- Installation von [Node.js](https://nodejs.org/en/download/) (hier wurde Version 20 LTS genutzt)

## Installation von Laravel 11 per CLI installer

1. Ausführung des Befehls:

`$ laravel new cc-fiae-2024 --jet --stack=livewire --dark --teams --database=mariadb --verification --pest --github --organization=cc-fiae-2024`
> `--github` benötigt eine authentifizierte `gh` [CLI](https://cli.github.com/), kann optional weggelassen werden  
> `--organization=cc-fiae-2024` fügt das Repository dieser (cc-fiae-2024) GitHub Organisation hinzu, nur in Verbindung mit `gh` möglich 
>  
> `--jet` überspringt die Frage ob JetStream oder Breeze installiert werden darf  
> `--stack=livewire` überspringt die Frage, ob Livewire oder Vue mit Inertia installiert wird (hier wird Livewire installiert)  
> `--dark` fügt Dark Mode Support in JetStream hinzu  
> `--teams` fügt Teams Support in JetStream hinzu  
> `--verification` fügt E-Mail Verifizierung in JetStream hinzu  
> `--database=mariadb` setzt MariaDB als Standard-Datenbank  
> `--pest` nutzt Pest statt PHPUnit als Standard Testing Framework

2. Es wird nur nach optionalen Features gefragt (alle sollten angehakt sein) - Wir bestätigen mit "Enter"
3. Es kommt die Frage "New database migrations were added. Would you like to re-run your migrations?" [ ] Yes [x] No
  - Wir haben noch keine Datenbank, also wählen wir "No"
