<!-- TOC --><a name="gestion-de-la-configuraciommn"></a>  
# Gestión de la Configuración  

## **Portada**

**Universidad de Sevilla**  
**Escuela Técnia Superior de Ingeniería Informática**  
**Ingeniería de Software y Práctica Profesional (ISPP)**  
**Curso 2024-25**  

---

## Tabla de Contenidos  
- [Gestión de la Configuración](#gestion-de-la-configuracion)  
   * [Estándares de Codificación](#estandares-de-codificacion)  
   * [Política de Mensajes de Commit](#politica-de-commits)  
      + [Plantilla](#plantilla)  
      + [Explicación](#explicacion)  
      + [Ejemplo](#ejemplo)  
   * [Estrategia de Ramas, GitFlow](#estrategia-de-ramas-gitflow)  
      + [Introducción](#introduccion)  
      + [Tipos de Ramas](#tipos-de-ramas)  
         - [Ramas Permanentes](#ramas-permanentes)  
         - [Ramas Temporales](#ramas-temporales)  
      + [Convención de Nombres de Ramas](#convencion-de-nombres-de-ramas)  
      + [Guía para Pull Requests (Revisión por Pares)](#guia-pull-requests)  

---

## Estándares de Codificación  

Como estándar de codificación, se tomará como referencia la definición de los estándares de codificación de Google para código fuente en el lenguaje de programación Java™.  
Consulta el documento completo en:  
[docs/Java_Coding_Standards.md](https://github.com/gii-is-psg2/psg2-2324-g8-83/blob/develop/docs/Java_Coding_Standards.md)  

---

## Política de Commits  

Es importante establecer una política de commits para el proyecto, ya que los mensajes de commit claros y descriptivos ayudarán a los miembros del equipo a comprender los cambios realizados y a seguir el progreso del proyecto.  
La plantilla que utilizaremos, siguiendo las mejores prácticas, será la siguiente:  

### Plantilla  

```plaintext
# No más de 60 caracteres.

<tipo>[alcance]:<descripcion_del_issue> #id
[cuerpo opcional]
[pie opcional]
```

### Explicación

```
### type
# feat (new functionality)
# fix (bug fix)
# refactor (code refacoring)
# docs (updating documentation)
# test (addition or update of tests)
# style (formatting and aesthetic improvements)

### scope (optional)
Represents a specific area or component of your project that the commit affects. 

### issue description
# Brief description of the problem.
# Written in the imperative -use add instead of adds or added
# Refer to the issue using #id.

### body (optional)
# Write a body in case the issue description is not enough.

### footer (optional)
Provide additional context, traceability, and organization. 

```
<!-- TOC --><a name="example"></a>
### Ejemplo

```
feat(user-profile): Add avatar upload feature #123

Adds a new feature to allow users to upload their profile avatars. 
This commit includes frontend and backend changes to support avatar upload functionality.

Co-authored-by: John Doe <johndoe@example.com>
Reviewed-by: Jane Smith <janesmith@example.com>
Tested-by: Alex Johnson <alex.johnson@example.com>
Signed-off-by: Developer Name <developer@example.com>er Name <developer@example.com>

```
## Estrategia de Ramas, GitFlow  

### Introducción  

Este documento describe la política de ramas a seguir, específicamente, GitFlow. GitFlow es un modelo de ramificación popular diseñado para facilitar la colaboración y el control de versiones en proyectos de desarrollo de software.  

### Tipos de Ramas  

#### Ramas Permanentes  

- **main**: La rama principal contiene código estable que se implementa en entornos de producción.  
- **develop**: La rama develop sirve como rama de integración, donde se fusionan las ramas de características para su prueba antes de ser promovidas a main.  

#### Ramas Temporales  

- **feature**: Las ramas de características se crean a partir de develop para implementar nuevas funcionalidades. Una vez finalizada la funcionalidad, se fusiona de nuevo en develop.  
- **docs**: Las ramas de documentación se crean a partir de develop para implementar nueva documentación. Al igual que las ramas de características, cuando la documentación está terminada, se fusiona de nuevo en develop.  
- **release**: Cuando se prepara una nueva versión, se crea una rama de release a partir de develop. Esta rama se usa para ajustes finales, corrección de errores y pruebas antes de fusionarse tanto en main como en develop.  
- **hotfix**: En caso de problemas críticos en producción, se crea una rama de hotfix a partir de main. Se aplican las correcciones y luego se fusionan tanto en main como en develop.  

### Convención de Nombres de Ramas  

- **Ramas de características**: `feature/{nombre-de-la-caracteristica}`  
- **Ramas de lanzamiento**: `release/{version}`  
- **Ramas de corrección rápida**: `hotfix/{descripcion-del-problema}`  

### Guía para Pull Requests (Revisión por Pares)  

- Todos los cambios deben pasar por un pull request para revisión y aprobación.  
- Los pull requests deben ser revisados por al menos un miembro del equipo antes de su fusión.  
- Cada pull request debe seguir la política de commits del repositorio.  
