Unser gesamtes Backend wird mithilfe von [Docker](https://de.wikipedia.org/wiki/Docker_(Software)) entwickelt. Damit können wir einzelne Teile des Systems isoliert ausführen. In der Datei `docker-compose.yml` werden alle Container definiert. Wir nutzen:
* Ghost: Ein Headless CMS; wird als Image von [Dockerhub](https://hub.docker.com/) geladen
* MySQL: Ein SQL-Datenbanksystem; wird als Image von [Dockerhub](https://hub.docker.com/) geladen
* Node.js: Eine JavaScript-Laufzeitumgebung, in der unser Code ausgeführt wird. Dieser Container wird in der Datei `Dockerfile` definiert
* MongoDB: Ein NoSQL-Datenbanksystem; wird als Image von [Dockerhub](https://hub.docker.com/) geladen
Wir verwenden noch zusätzlich die Dateien `docker-compose-prod.yml` und `docker-compose.override.yml`, damit wir in der Produktivumgebung den Node.js-Container anders starten können (Ohne Nodemon).