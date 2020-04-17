Unser gesamtes Backend wird mithilfe von [Docker](https://de.wikipedia.org/wiki/Docker_(Software)) entwickelt.
Damit können wir einzelne Teile des Systems isoliert ausführen. 

Um in der Entwicklungsumgebung möglichst bequem arbeiten zu können (automatischer Restart bei Code-Änderungen)	

und die Produktivumgebung möglichst stabil zu halten, verwenden wir verschiedene Dockerfiles und docker-compose Konfigurationen:	
- `docker-compose.yml` enthält die Basis-Konfiguration all unserer Services	
- `docker-compose.override.yml` enthält Development-spezifische Erweiterungen	
- `docker-compose-prod.yml` enthält die Konfiguration für den Produktivbetrieb