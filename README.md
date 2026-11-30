# SAsDoc 2.0 · Sistema de Asignación Docente

SAsDoc 2.0 es la evolución de [SAsDoc](https://github.com/vicencfernandez/sasdoc), la aplicación web que desarrollé en 2012 para gestionar la **asignación de la docencia** de un departamento universitario. Esta segunda versión se reescribió desde cero en **Python y Django** y se pensó para un departamento organizado en **secciones**, cada una con su jefe de sección, dentro del ámbito de la UPC.

> **Proyecto obsoleto.** El código se publica como proyecto histórico y ya no se mantiene. Funciona con las versiones fijadas en `requirements.txt` (ver [Versiones y avisos](#versiones-y-avisos)), pero no está preparado para usarse en producción tal cual.

## Para qué sirve

La aplicación reparte la docencia de cada curso académico entre el profesorado: qué profesor imparte qué asignatura, en qué cuatrimestre y con cuántos puntos de cada tipo, comparando lo asignado con la capacidad docente de cada profesor. Hay tres perfiles de usuario, cada uno con su panel:

**Dirección (`director`)**, que configura todo el sistema:

- Parámetros generales: cursos académicos, secciones, escuelas, titulaciones, asignaturas, campos de conocimiento, tipos de contrato e idiomas.
- Profesorado: alta y edición de profesores (con sus campos de conocimiento, idiomas y contrato) y nombramiento de los jefes de sección.
- Capacidad docente de cada profesor por curso: puntos totales, puntos liberados y reparto de los puntos entre secciones.
- Nomenclatura de los puntos docentes de cada sección y curso: hasta seis tipos de punto (A–F) con el nombre que use cada sección (teoría, laboratorio, etc.).
- Encargo docente: las asignaturas que se imparten cada curso, con su cuatrimestre (Q1/Q2), idioma y puntos de cada tipo.
- Importación y exportación en Excel de profesores, titulaciones, asignaturas, capacidades y encargo docente, y duplicado de un curso al siguiente.

**Jefe de sección (`section_chief`)**, que hace la asignación de su sección:

- Elige el curso académico y ve las asignaturas de su sección.
- Asigna profesores a cada asignatura, reparte los puntos de cada tipo y marca al coordinador.
- Consulta el saldo de cada profesor de la sección (capacidad, asignado y pendiente) y puede duplicar la asignación de un curso anterior.

**Profesorado (`professor`)**, que consulta su asignación:

- Ve las asignaturas y los puntos que tiene asignados en cada curso.
- Descarga un resumen de su asignación en PDF.

La interfaz está en **catalán**.

## Diferencias con la primera versión

| | SAsDoc (2012) | SAsDoc 2.0 |
|---|---|---|
| Lenguaje | PHP 5 con `mysql_*` | Python 3 con Django 5.1 |
| Base de datos | MySQL 5.1 | SQLite (cualquier base de datos de Django) |
| Interfaz | Páginas generadas con Dreamweaver | Plantillas de Django con Bootstrap 5 |
| Usuarios | Un administrador y acceso del profesorado con DNI y correo | Tres perfiles (dirección, jefe de sección y profesorado) con el sistema de autenticación de Django y contraseñas cifradas |
| Organización | Campus, escuelas y titulaciones | Secciones del departamento, cada una gestionada por su jefe |
| Puntos | Tipos de grupo fijos (G1, M1, M2, P1–P4) | Seis tipos de punto (A–F) con nombre configurable por sección y curso |
| Capacidad del profesorado | Puntos de contrato y liberaciones | Capacidad, liberaciones y reparto de puntos entre secciones |
| Datos del profesorado | Datos de contacto | Contrato, campos de conocimiento e idiomas |
| Carga de datos | Manual, formulario a formulario | Importación y exportación en Excel |
| Informes | Listados HTML | Paneles por perfil y resumen en PDF para cada profesor |
| Idioma de la interfaz | Castellano | Catalán |

## Tecnología

- **Python 3** y **Django 5.1**, organizado en varias apps de Django (ver [Estructura](#estructura)).
- **SQLite** como base de datos por defecto.
- **Bootstrap 5** (cargado desde CDN) para la interfaz.
- **openpyxl** y **pandas** para importar y exportar Excel, y **xhtml2pdf** para generar los PDF.
- **gunicorn** y **WhiteNoise** para el despliegue (hay un `Procfile` para plataformas tipo Heroku).

## Instalación

### Requisitos

- Python 3.11 o posterior (se ha comprobado con Python 3.13).

### Pasos

1. Clona el repositorio y crea un entorno virtual:

   ```bash
   git clone https://github.com/vicencfernandez/sasdoc2.git
   cd sasdoc2
   python3 -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```

2. Parte de una base de datos vacía. Si el repositorio incluye un fichero `db.sqlite3`, bórralo antes y crea las tablas:

   ```bash
   rm -f db.sqlite3
   python manage.py migrate
   ```

3. Crea el usuario de dirección. Es un superusuario de Django con el rol `director`:

   ```bash
   python manage.py shell -c "from UsersApp.models import CustomUser; CustomUser.objects.create_superuser('admin', 'admin@example.com', 'cambia-esta-contraseña', role='director')"
   ```

4. Arranca el servidor y entra en `http://localhost:8000/` con ese usuario:

   ```bash
   python manage.py runserver
   ```

5. Configura el sistema en este orden: cursos académicos, secciones, escuelas, titulaciones y asignaturas; después el profesorado y los jefes de sección; y por último la capacidad docente, la nomenclatura de puntos y el encargo docente de cada curso. A partir de ahí, cada jefe de sección hace la asignación de su sección.

Los usuarios de profesorado que se crean desde el formulario reciben la contraseña inicial `nombre_apellidos` (en minúsculas), y los que se importan desde Excel reciben `default_password`. El panel de administración de Django está en `/admin/`.

## Versiones y avisos

- Las dependencias están fijadas en `requirements.txt` con las versiones de 2024–2025. Con versiones más nuevas de Django o de las librerías de PDF y Excel puede hacer falta algún ajuste.
- Las páginas que dependen de un curso académico fallan si todavía no se ha creado ninguno: crea al menos un curso antes de usar el resto de pantallas.
- Las vistas del jefe de sección presuponen que el usuario es también un profesor; un superusuario sin ficha de profesor no puede entrar en ellas.

### Aviso de seguridad

La configuración es la de desarrollo y no debe exponerse en Internet tal cual:

- `TeachingManagement/settings.py` tiene la `SECRET_KEY` escrita en el código, `DEBUG = True` y `ALLOWED_HOSTS = ['*']`. Para desplegarlo hay que generar una clave nueva, leerla de una variable de entorno, desactivar `DEBUG` y limitar los hosts.
- Muchas vistas de `AcademicInfoApp`, `ProfSectionCapacityApp` y `AssignmentYearApp` no comprueban ni la sesión ni el rol, así que se pueden abrir sin iniciar sesión. Además, las vistas protegidas redirigen a `/accounts/login/`, que no existe: el inicio de sesión real está en `/users/login/` (habría que fijar `LOGIN_URL`).
- Las contraseñas iniciales del profesorado son previsibles (`nombre_apellidos` o `default_password`) y no se obliga a cambiarlas.

Úsalo como referencia o en un entorno local.

## Estructura

```
.
├── manage.py
├── requirements.txt, Procfile
├── TeachingManagement/        Configuración del proyecto Django (settings, urls, wsgi)
├── TeachingManagementApp/     Plantilla base, menú, página de inicio y control de acceso por rol
├── UsersApp/                  Usuarios con rol, profesorado, jefes de sección e inicio de sesión
├── AcademicInfoApp/           Cursos académicos, secciones, escuelas, titulaciones, asignaturas,
│                              campos de conocimiento, tipos de contrato e idiomas
├── ProfSectionCapacityApp/    Capacidad docente del profesorado, nomenclatura de puntos
│                              y encargo docente por curso
├── AssignmentYearApp/         Asignación de profesores a asignaturas
├── DirectorApp/               Panel de dirección
├── SectionChiefApp/           Panel del jefe de sección y selección de curso
├── ProfessorApp/              Panel del profesorado y resumen en PDF
└── staticfiles/               Ficheros estáticos recopilados (collectstatic)
```

### Modelo de datos

| Modelo | Contenido |
|---|---|
| `CustomUser` | Usuarios con su rol (dirección, jefe de sección o profesorado) |
| `Professor`, `ProfessorField`, `ProfessorLanguage` | Ficha del profesorado, con sus campos de conocimiento e idiomas |
| `Chief` | Jefe de cada sección |
| `Year` | Cursos académicos (p. ej. 2025-2026) |
| `Section`, `School`, `Degree`, `Course` | Secciones, escuelas, titulaciones y asignaturas |
| `Field`, `TypeProfessor`, `Language` | Campos de conocimiento, tipos de contrato e idiomas |
| `Capacity`, `Free`, `CapacitySection` | Capacidad docente de cada profesor por curso, puntos liberados y reparto por sección |
| `TypePoints` | Nombre de los tipos de punto A–F de cada sección y curso |
| `CourseYear` | Encargo docente: asignatura, curso, cuatrimestre, idioma y puntos de cada tipo |
| `Assignment` | Puntos de cada tipo que imparte cada profesor en cada asignatura y quién coordina |

## Autor

Mariona Farré Rapias y Vicenç Fernández.
