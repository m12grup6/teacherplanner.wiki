## Diagrama de base de dades

[Diagrama BBDD Teacher Planner](https://dbdiagram.io/d/61dc8224f8370f0a2eeecb7e)

Taula teacher: aquesta taula recull l'entitat usuari. Els professors que s'afegeixin a l'aplicatiu, es graben en aquesta taula. El professor podrà ser admin (coordinador) o simplement professor (nomès tindrà lectura sobre l'aplicatiu). 

Taula course:  indica els cursos disponibles. 

Taula subject: aquesta taula recollirà l'entitat assignatura. Una assignatura pertany a un curs, però un curs pot tenir múltiples assignatures. 

Taula user_subject: taula auxiliar on tindrem la relació professor/user - assignatura. Aquesta relació serà única, però podrem tenir diversos registres sobre el mateix professor, doncs un professor podrà donar més d'una assignatura.

Taula schedule: creada per tal de persistir l'horari generat. L'objecte schedule farà referència a una assignatura donada per un professor en una franja horaria determinada. Un conjunt de schedule farà l'horari final. 


## Estructura de fitxers
Per tal d'estructurar els fitxers hem seguit l'estandar de Symfony, de manera que tenim la següent estructura de carpetes dins la carpeta SRC.
* Controller: on s'han desenvolupat el mètodes del controller de les diferents entitats o classes.
* Entity: on estan les classes del projecte.
* Form: on s'inclouen els formularis de l'aplicació
* Repository: on s'inclouran els mètodes que tenen la lògica de queries. 

Per altra banda, tenim la carpeta templates on es guarden els fitxers twig que contenen la lógica del front amb html i js. 

## Entities

### Course Entity
La classe course fa referència als cursos (1º Primària, 2º Primària, etc.) i té els següents atributs:
* id: codi del curs. És un integer.
* name: nom de del curs. És un string i com a màxim pot tenir 30 caracters.
* cicle: el cicle al qual pertany el curs: Primària o Secundaria. És un string. 

### Schedule Entity
La classe schedule fa referència a l'horari. Cada forat de l'horari entès com el dia i hora en què una assignatura s'impartirà per un professor és una entitat schedule. Un horari serà un array de schedules. La classe schedule té els següents atributs:
* id:identificador del dia i hora en què una assignatura es donarà per un professor. 
* day:dia de la setmana en què es donarà l'assignatura (va de dilluns a divendres). 
* hour: franja horària en la que es donarà l'assignatura (ex. de 08:00:00 a 09:00:00)
* teacher:professor que impartirà l'assignatura. 
* subject: assignatura impartida. 

### Subject Entity
La classe assignatura té els següents atributs:
* id: codi de l'assignatura. És un integer. 
* name: nom de l'assignatura. És un string i com a màxim pot tenir 50 caracters.
* course_id: el id del curs al qual pertany l'assignatura. Per exemple, a Primer. És un integer.
* hours_week: el número d'hores que s'imparteix a la setmana aquesta assignatura. No pots ser inferior a 0h.

### User Entity
La classe user té els següents atributs:

## Controllers

### Registre Controller

**Method: index**
* Descripció: Endpoint amb el formulari i controlador de registre
* @Route ("/register", name="app_registerAdmin")

### Security Controller

**Method: login**
* Descripció: Mètode per realitzar el login
* @Route ("/login", name="app_login")

**Method: logout**
* Descripció: Mètode per realitzar la desconnexió de variables de sessió
* @Route ("/logout", name="app_logout")

**Method: homepage**
* Descripció: Redirecció inicial cap al controller de login. Aquest comprovarà si ja està iniciat.
* @Route ("/", name="homepage")

### Reset Password Controller

**Method: request**
* Descripció: Mostra i processa el formulari de petició reset de contrasenya
* @Route ("/", name="app_forgot_password_request")

**Method: checkEmail**
* Descripció: Confirmació de la pàgina després de que un usuari hagi demanat reset de password
* @Route ("/check-email", name="app_check_email")

**Method: reset**
* Descripció: Valida i processa el reset de la URL que ha arribat des del email
* @Route ("/reset/{token}", name="app_reset_password")

### Subject Controller

**Method: addSubject**
* Descripció: Mètode per afegir una assignatura i grabar-la a la BBDD.
* @Route ("/add", name="app_subject")
* @param request $request informació del formulari subject que ens envien per tal d'afegir l'assignatura a la BBDD.


**Method: showSubjects**
* Descripció: Mètode per llistar totes les assignatures guardades a BBDD. 
* @Route("/", name="app_getSubjects")

**Method: deleteSubject**
* Descripció: Mètode per borrar l'assignatura pasada per paràmetre
* @Route("/delete/{id}", name="app_deleteSubjects")
* @param Integer $id id de l'assignatura a borrar.

**Method: updateSubject**
* Descripció: Mètode per editar l'assignatura pasada per paràmetre
* @Route("/edit/{id}", name="app_updateSubjects")
* @param Integer $id id de l'assignatura a editar.


**Method: detailSubject**
* Descripció: Mètode per mostrar el detall d'una assignatura. Mostra el valor dels seus atributs.
* @Route("/{id}", name="app_detailSubject")
* @param Subject $subject objecte subject amb les dades de l'assignatura.

     
    
### Course Controller

**Method: addCourse**
* Descripció: Mètode per afegir un curs i grabar-lo a la BBDD.
* @Route("/add", name="app_course")
* @param request $request informació del formulari curs que ens envien per tal d'afegir el curs a la BBDD. 

**Method: showCourses**
* Descripció: Mètode per llistar tots els cursos donats d'alta. 
* @Route("/", name="app_getCourses")

**Method: deleteCourse**
* Descripció: Mètode per borrar el curs passat per paràmetre.
* @Route("/delete/{id}", name="app_deleteCourses")
* @param Integer $id id del curs a borrar.

**Method: updateCourse**
* Descripció: Mètode per editar el curs per paràmetre
* @Route("/edit/{id}", name="app_editCourses")
* @param Integer $id id del curs a editar.

**Method: detailCourse**
* Descripció: Mètode per mostrar el detall d'un curs. Mostra el valor dels seus atributs.
* @Route("/{id}", name="app_detailCourses")
* @param Course $course objecte subject amb les dades de l'assignatura.

**Method: showSubjectsByCourse**
* Descripció: Mètode que retorna les assignatures associades a un curs. 
* @Route("/{id}/showsubjects", name="app_subjectByCourse")
* @param Integer $id id del curs del qual es vol obtenir el llistat d'assignatures que pengen d'ell.
 
### Schedule Controller

**Method: showSchedule**
* Descripció: Mètode que retorna l'horari per mostrar-ho al front.
* @Route("/", name="app_showSchedule")

**Method: generateSchedule**
* Descripció: Mètode que borra l'horari anterior cridant amb mètode deleteSchedules per posteriorment cridar al mètode generateProposedSchedule per generar un nou horari. Redirecciona a la pàgina que mostra l'horari.
* @Route("/generate", name="app_generateSchedule")

**Method: generateProposedSchedule**
* Descripció: Mètode que genera una proposta d'horari tenint en compte les restriccions dels profes i els espais lliures de cada curs. 
* @return Array $proposal retorna una array d'horaris, entenent com a horari el dia-hora en que una assignatura es donara per un professor.

**Method: deleteSchedule**
* Descripció: Mètode que esborra els schedules actuals a la base de dades.

**Method: createTeacherScheduleAvailability**
* Descripció: Mètode que crea la matriu horaria de cada professor. Aquesta matriu serveix per bloquejar el seu horari quan se'ls hi assigni una hora.
* @return Array matriu horaria de cada professor. 

**Method: checkTeacherConstraints**
* Descripció: Mètode que retorna true si el dia i hora proposats per una assignatura i un professor és dins d'una restricció horària del professor que donarà l'assignatura.
* @param Array $franja dia i hora proposats per una assignatura
* @param Array $constraints indisponibilitat del professor
* @return Boolean false si no hi ha incompatibilitat; true si es solapa el dia i hora amb les restriccions del professor. 

## Repository

### Course Repository
**Method: getAllCourses()**
*Mètode que retorna tots els cursos disponibles

### Schedule Repository
**Method: findByScheduleByCourseId()**
* Mètode que retorna l'horari d'un curs determinat
* @param Integer $id id del curs.

### Schedule Repository
**Method: findByScheduleByCourseId()**
* Mètode que retorna l'horari d'un curs determinat
* @param Integer $id id del curs.

