# Installation Guide

1. Zum einfachen Installieren von und Wechseln zwischen verschiedenen Ruby-Versionen empfiehlt sich ein Versionsmanager. Auf dem Server wird zu diesem Zweck [RVM](http://rvm.io) verwendet. Eine gute Alternative ist [rbenv](https://github.com/rbenv/rbenv). Installationsanleitungen finden sich auf den jeweiligen Webseiten.
2. Nun muss Ruby selbst installiert werden. Aktuell verwendet das Jobportal die Ruby-Version 2.5.1 (siehe [Gemfile](https://github.com/hpi-swt2/hpi-hiwi-portal/blob/master/Gemfile#L2)). Falls ein Versionsmanager verwendet wird, lautet der Befehl dazu `rvm install 2.5.1` bzw. `rbenv install 2.5.1`. Die Version sollte danach mit `rvm --default use 2.5.1` bzw. `rbenv local 2.5.1` als Default-Version eingestellt werden.

   Mit `ruby -v` kann geprüft werden, dass die richtige Ruby-Version installiert und aktiv ist.

   (Schlägt die Installation von Ruby fehl, fehlen evtl. Pakete auf dem Rechner. Z.B. unter Ubuntu werden folgende Pakete benötigt, die also zuerst installiert werden müssen, falls sie es noch nicht sind: `sudo apt-get install build-essential patch ruby-dev zlib1g-dev liblzma-dev libssl-dev libreadline-dev libpq-dev`)
3. Zum Installieren der restlichen Gems, die das Ruby-Projekt verwendet, wird das Gem `bundler` benötigt. Es wird mit dem Befehl `gem install bundler` installiert.
4. Nun können die Gems selbst installiert werden: `bundle install`.
5. Da Postgres als Datenbankserver verwendet wird, muss auch Postgres installiert sein und auf dem Rechner laufen. Z.B. unter Ubuntu ist die Installation mit dem Befehl `sudo apt install postgresql` möglich. Genauere Hinweise lassen sich im Internet finden, falls nötig.
6. Für die Verbindung zur Datenbank wird eine Konfigurationsdatei benötigt. Dazu kann eine Kopie der Datei [config/database.travis.yml](https://github.com/hpi-swt2/hpi-hiwi-portal/blob/master/config/database.travis.yml) erstellt werden. Die neue Datei soll `config/database.yml` heißen. Dann müssen `password`-Zeilen für die `development`- und `test`-Umgebungen hinzugefügt werden, z.B. so:
```development:
  adapter: postgresql
  encoding: unicode
  database: hpi_hiwi_portal_development
  pool: 5
  username: postgres
  password: meintollespasswort
  host: localhost
  port: 5432
```
7. Der passende Nutzer muss nun in der Postgres-Kommandozeile angelegt werden. Dazu den Nutzer wechseln: `sudo su - postgres` und dann die Postgres-Kommandozeile starten: `psql` und den Postgres-Nutzer anlegen: `create user postgres` sowie sein Passwort setzen: `\password postgres`.
8. Es sollten auch gleich Datenbanken namens `hpi_hiwi_portal_development` und `hpi_hiwi_portal_test` mit dem Owner `postgres` angelegt werden. Der Befehl dazu lautet `create database <dbname>;`. Dass die Datenbanken korrekt angelegt wurden, lässt sich mit dem Befehl `\l` prüfen. Die Postgres-Kommandozeile kann danach mit `\q` verlassen werden.
9. Mit dem Befehl `rake db:setup` werden nun die [benötigten Tabellen](https://github.com/hpi-swt2/hpi-hiwi-portal/blob/master/db/schema.rb) in der Datenbank sowie einige beispielhaften [Seed-Datensätze](https://github.com/hpi-swt2/hpi-hiwi-portal/blob/master/db/seeds.rb) angelegt. (Eine Übersicht der `rake`-Befehle gibt es z.B. [hier](https://stackoverflow.com/a/10302357).)
10. Das Setup ist abgeschlossen. Mit dem Befehl `rails s` kann nun der Server gestartet werden. Die Webseite sollte nun unter `localhost:3000` erreichbar sein, wenn alles geklappt hat. Man kann sich mit den [Zugangsdaten der Seed-User](https://github.com/hpi-swt2/hpi-hiwi-portal/blob/master/db/seeds.rb#L117) einloggen.
11. Die Tests können mit dem Befehl `bundle exec rspec` ausgeführt werden. Ein Bericht über die Testabdeckung ist danach unter `coverage/index.html` zu finden.