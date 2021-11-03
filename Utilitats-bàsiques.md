# Sistemes Operatius
## Linux
Conèixer els ports que està escoltant amb el seu procés

`ss -lntp`

Filtrar línia per qualsevol camp, en aquest cas pel port 80:

`ss -lntp | grep 80`

# Docker
Engegar els serveis "web" (apache + PHP + composer) i "database" (motor de base de dades mysql)

`docker# docker-compose up -d`

Parar els serveis

`docker-compose stop`

Conèixer estat dels contenidors

`docker ps`

# Symfony
Creació de base de dades (definida al fitxer .env)

`php bin/console doctrine:database:create`

Update de la base de dades (segons les entitats definides)

`php bin/console doctrine:schema:update --force`

[Més informació a prop de doctrine (interficie de base de dades amb symfony)](https://symfony.com/doc/current/doctrine.html)