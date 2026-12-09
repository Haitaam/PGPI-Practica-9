# PGPI - Practica 9

## Gestion de la configuracion del software

Asignatura: Planificacion y Gestion de Proyectos Informaticos
Curso: 2026/2027
Repositorio: https://github.com/Haitaam/PGPI-Practica-9

## Descripcion

Proyecto de simulacion para practicar la gestion de la configuracion del
software con Git, GitHub y Jira. Cada tarea se desarrolla en su propia rama y
cada miembro trabaja en una rama personal derivada de la rama de la tarea.

## Equipo

- Haitam El Ahmar (responsable de la Tarea 1)
- Sami (responsable de la Tarea 2)

## Tareas

### Tarea 1

- Responsable: Haitam
- Participantes: Haitam y Sami
- Rama: `Tarea1` (creada desde `main`)
- Ramas personales: `Tarea1_Haitam`, `Tarea1_Sami`
- Archivos: `tarea1_config.txt`, `tarea1_modulo.txt`

### Tarea 2

- Responsable: Sami
- Participantes: Sami y Haitam
- Rama: `Tarea2` (creada desde `main`)
- Ramas personales: `Tarea2_Sami`, `Tarea2_Haitam`
- Archivos: `tarea2_config.txt`, `tarea2_modulo.txt`

## Estado de las ramas

| Rama | Estado |
| --- | --- |
| `main` | Integracion final: Tarea 1, Tarea 2 y correccion de SCRUM-1 |
| `Tarea1` | Incluye los commits de Haitam y Sami |
| `Tarea2` | Incluye los commits de Haitam y Sami |
| `Tarea1_Haitam` | 2 commits de Haitam; integrada en `Tarea1` |
| `Tarea1_Sami` | 2 commits de Sami; integrada en `Tarea1` |
| `Tarea2_Haitam` | 2 commits de Haitam; integrada en `Tarea2` |
| `Tarea2_Sami` | 2 commits de Sami; integrada en `Tarea2` |
| `SCRUM-1` | Rama de la incidencia; integrada en `main` |

## Versiones

- `v1.0`: hito con las Tareas 1 y 2 integradas en `main`.
- `v1.1`: version posterior a la correccion de la incidencia `SCRUM-1`.

## Integracion con Jira

- Proyecto: https://haitamelahmar.atlassian.net/jira/software/projects/SCRUM/boards/1/backlog
- Incidencia: `SCRUM-1` - "Falta validacion de los parametros de configuracion del modulo"
  https://haitamelahmar.atlassian.net/browse/SCRUM-1
- La aplicacion "GitHub for Atlassian" esta conectada al repositorio, por lo
  que la rama `SCRUM-1` y sus commits aparecen en el panel Development.
- El repositorio es publico, por lo que no requiere invitacion en GitHub.
- El profesor `dperalta@ugr.es` debe tener acceso al proyecto Jira.

### Correccion de SCRUM-1

- Rama: `SCRUM-1`
- Commit: `ef919bf` - `SCRUM-1: valida los parametros de configuracion del modulo`
- Fix: `validar_config.ps1` comprueba que `entorno`, `idioma` y
  `modo_depuracion` tengan valores permitidos.
- Uso:
  `powershell -ExecutionPolicy Bypass -File ./validar_config.ps1 -ConfigPath tarea2_config.txt`
- El script devuelve 0 si la configuracion es valida, 1 si hay valores
  incorrectos o parametros ausentes y 2 si el archivo no existe.
- La rama `SCRUM-1` se fusiona en `main` y se etiqueta como `v1.1`.
