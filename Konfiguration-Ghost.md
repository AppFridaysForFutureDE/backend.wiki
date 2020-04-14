Interaktive Konsole im laufenden ghost docker container öffnen:

```
~/backend$ docker exec -it backend_ghost_1 /bin/sh
```

Im working directory innerhalb des docker containers befindet sich die config.production.json
```
/var/lib/ghost # vi config.production.json
```