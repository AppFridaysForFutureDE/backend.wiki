Wie verwenden nginx für Routing, Caching und Authentification auf dem Produktivsystem. Im Ordner /docs liegt die nginx-Config-Datei, die wir im Produktivsystem verwenden. Eine Zusammenfassung findet sich hier:
* Die Pfadwurzel verweist auf eine statische HTML-Seite
* Die Pfade /socket.io und /internal/status sind passwortgeschützt und leiten zum Express-Container weiter
* Der Pfad /api wird 30 Minuten lang gecachet und leitet zum Express-Container weiter
* Der Pfad /ghost leitet zum Ghost-Container weiter
* Bei einem 404 Error wird eine statische HTML-Seite zurückgegeben

Das Repository https://github.com/AppFridaysForFutureDE/static ist auf dem Produktions-Server im Verzeichnis /var/www/html/static zu finden

Die NGINX config befindet sich in /etc/nginx/sites-available/default