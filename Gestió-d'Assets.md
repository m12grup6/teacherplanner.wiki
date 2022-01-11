## Introducció

TeacherPlanner utilitza el gestor de tasques [Webpack Encore](https://github.com/symfony/webpack-encore) per gestionar les tasques de compilació, prefixament, concatenació, minimització, deployment etc, d'arxius CSS i JS.

Webpack Encore és un paquet basat en [Node.js](https://nodejs.org/es/) i per tant requereix instal·lar Node i, a continuació un gestor de paquets de Node com [npm](https://docs.npmjs.com/), [yarn](https://yarnpkg.com/) o equivalent.

Webpack es configura mitjançant l'arxiu `www/teacher_planner/webpack.config.js`.

TeacherPlanner es basa en una configuració bàsica de Webpack Encore que agafa els arxius css i js que trobem a `www/teacher_planner/assets`, els processa i els escup a `www/teacher_planner/public/build`, des d'on els enllacem als templates de Twig.

La configuració de Webpack Encore a TeacherPlanner inclou els moduls de [BabelJS](https://babeljs.io/) per usar funcions avançades de JS en qualsevol navegador, [SASS](https://sass-lang.com/) que estén la sintaxis disponible pels arxius CSS, així com PostCSS amb AutoPrefixer que es configuren en els arxius `www/teacher_planner/postcss.config.js` i `www/teacher_planner/.browserlistrc`

## Instal·lació

Webpack Encore està inclòs en l'arxiu composer.json

Per instal·lar Node, seguir [instruccions](https://nodejs.org/es/download/) segons OS.

Per instal·lar npm, seguir [instruccions](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm) segons OS.

Un cop instal·lats Node i npm, cal córrer `npm install` a la carpeta `www/teacher_planner/package.json`. Això agafa els paquest llistats a `package.json` i els instal·la a `www/teacher_planner/node_modules`.

## Ús

Webpack assumeix tres entorns d'execució de tasques, `dev` (per desenvolupament), `dev-server` (per desenvolupament a servidor) i `production`.

A diferència de `production`, a l'entorn `dev` WebPack no minimitza els arxius JS i CSS, afavorint el debugging.

Per executar les tasques de Webpack a l'entorn `dev` cal còrrer (a la carpeta `www/teacher_planner`):

`npm run encore dev` o bé `./node_modules/.bin/encore dev`

Per fer que Webpack executi tasques de forma automàtica quan modifiquem els arxius JS i CSS, cal còrrer:

`./node_modules/.bin/encore dev watch`

**Important** Si modifiquem l'arxiu `www/teacher_planner/webpack.config.js` cal parar i tornar a executar `./node_modules/.bin/encore dev watch`

## Possibles errors

En aquests moments hi ha un problema entre les últimes versions de Node i les de Webpack Encore.

Si en arrancar Encore rebem un error com:

```error:0308010C:digital envelope routines::unsupported```

Podem executar el següent codi al terminal, just abans d'executar Encore:

export NODE_OPTIONS=--openssl-legacy-provider

És possible que calgui incloure aquest codi entre les comandes del docker.




