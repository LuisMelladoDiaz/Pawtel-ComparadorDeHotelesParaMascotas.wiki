# Resumen de Plan de gestión de la configuración - ISPP

## Portada

**Universidad de Sevilla**  
**Escuela Técnia Superior de Ingeniería Informática**  
**Ingeniería de Software y Práctica Profesional (ISPP)**  
**Curso 2024-25**




<br>

---

<br>




## Índice

1. [Introducción](#1-introducción)    
2. [Gestión de artefactos](#2-gestión-de-artefactos)  
   - [Alojamiento de artefactos](#alojamiento-de-artefactos)  
   - [Proceso de integración continua y despliegue continuo](#proceso-de-integración-continua-y-despliegue-continuo)  
   - [Gestión de actividades](#gestión-de-actividades)  
   - [Política de ramas](#política-de-ramas)  
   - [Frecuencia de _commit_ y _merge_](#frecuencia-de-commit-y-merge)  
   - [Cierre de actividades: _merge_ de _pull requests_ y borrado de ramas](#cierre-de-actividades-merge-de-pull-requests-y-borrado-de-ramas)
   - [Mensajes de _commits_](#mensajes-de-commits)  
   - [_Milestones_ del proyecto](#milestones-del-proyecto)
   - [Títulos de _pull requests_](#títulos-de-pull-requests)
   - [Versionado del producto](#versionado-del-producto)  
3. [Gestión de _issues_](#3-gestión-de-issues)
   - [Asignación de _actividades_](#asignación-de-actividades)
   - [Tipos de _issues_](#tipos-de-issues)
   - [Roles en _issues_](#roles-en-issues) 
   - [Prioridad de _issues_](#prioridad-de-issues)
   - [Estados de _issues_](#estados-de-issues)
   - [Etiquetas de _issues_](#etiquetas-de-issues)
   - [Nomenclatura de _issues_](#nomenclatura-de-issues)




<br>

---

<br>




## 1. Introducción

El presente documento es un resumen de los aspectos más útiles del Plan de gestión de la configuración de este proyecto, enfocándose casi exclusivamente al repositorio de GitHub.

El Plan de gestión de la configuración tiene como objetivo definir los aspectos clave de la gestión de la configuración del proyecto de Pawtel, describiendo la forma en la que los elementos del proyecto se registran y actualizan para asegurar la integridad y consistencia del proyecto. Se abordan temas como las políticas de *issues* y ramas, los formatos de los documentos, los roles y permisos de modificación y las tareas de automatización.




<br>

---

<br>





## 2. Gestión de artefactos


### Alojamiento de artefactos
Se usará un único repositorio de GitHub para almacenar todos los artefactos de código, de este modo se facilitará la integración continua.
La documentación quedará alojada en su totalidad en el canal de Microsoft Teams del equipo.



### Proceso de integración continua y despliegue continuo
Para llevar a cabo un sistema de integración continua (CI) y despliegue continuo (CD), nos basamos en los siguientes conceptos:
 1. El código se mantiene en un único repositorio remoto. Los repositorios locales se extraen de él.
 2. Los builds se automatizarán con herramientas de Git.  
 3. Los commits se realizarán con frecuencia para asegurar la integración continua. 
 4. Todos los commits realizados en el repositorio remoto lanzan un trabajo de CI.
 5. Las pruebas serán realizadas en una copia del entorno de producción.
 6. Los cambios en la rama `main` remota dispararán un trabajo de CD para desplegar automáticamente la nueva versión.



### Gestión de actividades
Se usarán _issues_ de GitHub para representar las actividades a realizar por el equipo y un Project de GitHub para gestionarlas.



### Política de ramas
El equipo ha decidido descartar GitFlow y adoptar un enfoque alternativo. Por norma general, se creará una rama para cada actividad de código a realizar. Salvo excepciones, las ramas seguirán los siguientes patrones en función del tipo de *issue*.

Si son tareas (task):
```
task/<nombre_de_tarea>/<número_issue>
```

Si son funcionalidades (features):
```
feature/<nombre_de_feature> /<número_issue>
```

Si son incidencias (incidence):
```
incidence/<nombre_de_incidencia> /<número_issue>
```

No se permiten caracteres especiales de ASCII como tildes o dos puntos.

He aquí un ejemplo de una issue:
```
feature/login_and_register/33
```

Entre las excepciones, se incluye la rama `main`, que funcionará como la rama principal destinada al despliegue y la rama `build`, que se empleará para realizar cambios específicos en la configuración del entorno.




### Frecuencia de _commit_ y _merge_
No se establece ninguna frecuencia fija de realización de *commit* o *merge* en el repositorio.



### Cierre de actividades: _merge_ de _pull requests_ y borrado de ramas
El encargado de una actividad de desarrollo de código y sus tests pertinentes creará sus propias _pull requests_ con la rama correspondiente. Él mismo, o en su defecto, un director, asignará como revisor de la *pull request* al miembro que haya sido designado como su revisor al comienzo del sprint. Se le pondrá las etiquetas pertinentes y se conectará con su issue. El revisor revisará cualitativamente el contenido de la *pull request* y el cumplimiento con los requisitos. Cabe recalcar que las actividades de desarrollo siempre incluirán la implementación o actualización de las pruebas pertinentes para confirmar que el nuevo código funciona. Las *pull requests*, por tanto, deberán incluir dichos tests.

Si el revisor aprueba la _pull request_, éste mismo se encargará en el momento de hacer _merge_. Si no la aprueba, el revisor dejará abierta la _pull request_, y escribirá sus comentarios en ella. Notificará al encargado de la tarea para que revise los errores. Una vez supuestamente arreglados, los cambios aparecerán en la misma _pull request_, y se volverá a empezar este ciclo.

Una vez se le ha hecho _merge_ a una tarea y se ha cerrado, el encargado de la tarea para la cual se ha creado la rama se encargará de borrar la rama.



### Mensajes de commits

El proyecto utilizará [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/), una especificación que tiene como objetivo hacer que los mensajes de _commit_ sean legibles tanto para humanos como para máquinas. La información correspondiente a este apartado se ha extraído de la página oficial. Se escribirá en inglés. Por tanto, los _commits_ deben seguir la siguiente estructura:

```
    <type>(<scope>): <subject>
    <BLANK LINE>
    <body>
    <BLANK LINE>
    <footer>
```
Explicación:
- `<type>` se refiere a uno de los varios tipos preestablecidos de operaciones que se pueden realizar en el proyecto. Este atributo es **obligatorio**. Los tipos recomendados y su uso son:
   - `feat`: nueva funcionalidad.
   - `fix`: corrección de errores.
   - `docs`: cambios solo en la documentación.
   - `build`: cambios de construcción del repositorio o la aplicación.
   - `style`: cambios que no afectan el significado del código (espacios en blanco, formato, punto y coma faltante, etc.).
   - `refactor`: cambio de código que no corrige un error ni agrega una funcionalidad.
   - `perf`: cambio de código que mejora el rendimiento.
   - `test`: cambios en el banco de pruebas.
   - `chore`: cambios en el proceso de construcción o en herramientas auxiliares y bibliotecas, como la generación de documentación.
   - `revert`: reversión de uno o más commits.
   - `misc`: cambios que no cumplen con los requisitos anteriores.

- `<scope>` es el area afectado por el cambio del commit. Este atributo es opcional. Por ejemplo, `api`, `lang`, o `owner`.

- `<subject>` contiene el mensaje del commit, o en otras palabras, la descripción corta del cambio realizado. Incluirá cuando haga falta la palabra clave 'Closes' y el ID de la _issue_, para poder cerrarla automáticamente al aceptar la _pull request_ correspondiente. Se usará minúscula al comienzo, y no se usará punto al final. Empezaremos por un verbo en imperativo, a poder ser. Este atributo es obligatorio. 

- `<body>` contiene una explicación más detallada de la motivación del cambio y/o cómo este contrasta con el código anterior. Este atributo es opcional.

- `<footer>` contiene cualquier información extra, como cambios importantes en la API o referencias a problemas de GitHub o _commits_ revertidos. Incluirá el ID de la issue (si procede), para poder relacionar el _commit_ con ella. Este atributo es obligatorio.

Ejemplo:

```
feat(user-profile): add prophile picture in backend. Closes #123

It adds a new feature that allows users to upload prophile pictures by themselves.
This commit includes the backend implementation. The frontend one will be made soon.

issue: #123
author: David Villa <dv7@example.com>
reviewer: Fabián Ruiz <fr8@example.com>
```

Se hará uso de un _hook_ para controlar que no se realiza un _commit_ con mensaje erróneo.



### *Milestones* del proyecto
Las fechas marcadas del desarrollo del proyecto serán representadas en GitHub como *milestones*. Las actividades a realizar se vincularán a una determinada *milestone* y deben estar acabadas. Cada *sprint* contará con una *milestone* que representará su fecha de finalización.



### Títulos de _pull requests_
Por motivos de claridad y unificación, el equipo ha definido unas directrices para el nombramiento de las _pull requests_. No es un formato fijo, sino que se basa en los siguientes principios:
 - No se usará el nombre por defecto que provee GitHub, el cual parsea el nombre de la rama de origen.
 - No se usará el formato de Conventional commits.
 - Será una descripción breve y sin adornos del objetivo de la _pull request_. Se ha de asemejar en parte al título de la _issue_ a la que corresponde, si procede.



### Versionado del producto
El proyecto seguirá las directrices de versionado conocidas como [versionado semántico](https://semver.org/). La información correspondiente a este apartado se ha extraído de la página oficial. Por lo tanto, el versionado funcionará de la siguiente manera:

- **Versión mayor**: Este número se incrementa cuando se realizan cambios significativos e incompatibles en la API del proyecto. Indica que la nueva versión puede no ser compatible con las versiones anteriores y requiere una cuidadosa consideración durante las actualizaciones. (Ejemplo: 2.2.2 -> 3.0.0)

- **Versión menor**: Incrementar este número significa la adición de nuevas funcionalidades al proyecto de manera compatible con versiones anteriores. Los usuarios pueden esperar que las características existentes se mantengan intactas, lo que garantiza transiciones suaves entre versiones. (Ejemplo: 2.2.2 -> 2.3.0)

- **Parche**: Los incrementos en la versión de parche están reservados para correcciones de errores que son compatibles con versiones anteriores. Estos cambios abordan problemas sin introducir nuevas funcionalidades o romper la funcionalidad existente, proporcionando a los usuarios una experiencia fluida durante las actualizaciones. (Ejemplo: 2.2.2 -> 2.2.3)




<br>

---

<br>




## 3. Gestión de _issues_


### Asignación de actividades
Al comienzo de cada sprint, los directores definirán las actividades a realizar y las asignarán a los miembros del equipo. Contarán con la ayuda de los analistas, jefes de equipo y cualquier miembro necesario. Se intentará equilibrar el tiempo y esfuerzo de trabajo, a la vez que aprovechar las habilidades e intereses de cada miembro.



### Tipos de _issues_
Una _issue_ representará una necesidad o solicitud de cambio para el sistema. Consideraremos los siguientes tipos:

 - **Funcionalidad (Feature):** nueva funcionalidad para el proyecto.
 - **Tarea (Task):** actividades adicionales para el proyecto que no sean funcionalidades.
 - **Incidencias (Incidence):** creadas por el equipo o por usuarios para reportar un problema con el funcionamiento o una solicitud de cambio.

A las _issues_ generadas automáticamente por bots no se les aplicarán estas políticas.



### Roles en _issues_
Cada _issue_ será asignada a un único miembro del equipo para su ejecución. Si se necesitara llevarla a cabo por una persona más, se crearía una _issue_ adicional, repartiendo el trabajo.



### Prioridad de _issues_
- **Alta:** tareas críticas para el progreso del proyecto. Estas tareas afectan directamente el avance, ya que otras tareas dependen exclusivamente de su finalización.
- **Media:** tareas que tienen una doble función: dependen de otras tareas para empezar o completarse y, al mismo tiempo, otras tareas dependen de ellas. Son importantes, pero no bloquean el progreso de manera inmediata.
- **Baja:** tareas independientes que no tienen ninguna otra tarea que dependa de ellas. Su ejecución no afecta directamente el avance del proyecto.



### Estados de _issues_
Una _issue_ de tarea pasará por cuatro estados. En GitHub Projects serán representados mediante columnas.

| Estado                      | Descripción                                                                                                 |
|-----------------------------|-------------------------------------------------------------------------------------------------------------|
| **_TODO_**                  | Para tareas sin empezar.                                                                                    |
| **_In Progress_**           | Para tareas en las que se está trabajando.                                                                  |
| **_Pending Review_**        | Para tareas supuestamente acabadas sin errores de integración, pero que aún necesitan revisión.             |
| **_Done_**                  | Para tareas aprobadas.                                                                                      |



### Etiquetas de _issues_
Se usarán las siguientes etiquetas para definir un cambio:
 - Tipo de issue: `feature`, `task` e `incidence`.
 - Tipo de cambio: `build`, `database`, `deployment`, `documentation`, `feat`, `fix`, `hotfix`, `meeting`, `refactor`, `release`, `style` y `test`.
 - Área del sistema: `backend`, `frontend`, `full stack`.



### Nomenclatura de _issues_

La nomenclatura para cada tipo de *issue* se implementará mediante una plantilla en GitHub.