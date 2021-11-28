# Sistemes Operatius
## Linux
Conèixer els ports que està escoltant amb el seu procés

`ss -lntp`

Filtrar línia per qualsevol camp, en aquest cas pel port 80:

`ss -lntp | grep 80`

# Docker
Engegar els serveis "web" (apache + PHP + composer) i "database" (motor de base de dades mysql)

Cal fer-ho des de la carpeta on es troba l'arxiu `docker-compose.yaml`

`docker-compose up -d`

o bé

`docker compose up -d`

Parar els serveis

`docker-compose stop`

o bé

`docker compose stop`

Conèixer estat dels contenidors

`docker ps`

Netejar caché dels contenidors no actius:

`docker system prune -a`

# Symfony
Creació de base de dades (definida al fitxer .env)

En primer lloc cal accedir al shell del contenidor `docker_web`, obtenint el `id` del contenidor mitjançant `docker ps` i fent:

`docker exec -it id_del_contenidor_docker_web /bin/bash`

En segón lloc enllaçarem la base de dades amb doctrine

`php bin/console doctrine:database:create`

Update de la base de dades (segons les entitats definides)

`php bin/console doctrine:schema:update --force`

[Més informació a prop de doctrine (interficie de base de dades amb symfony)](https://symfony.com/doc/current/doctrine.html)

Funció debug al costat servidor per veure qualsevol element al moment d'execució

`php bin/console server:dump`

[Més informació a prop de VarDumper (funció per fer debug al costat servidor)](https://symfony.com/doc/current/components/var_dumper.html)