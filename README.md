# App agenda accesible PTVAL

Práctica 9 de **Planificación y Gestión de Proyectos Informáticos** (Máster en Ingeniería Informática, Universidad de Granada, curso 2026/27).

App móvil de agenda accesible para el alumnado del Programa de Transición a la Vida Adulta (PTVAL) del Colegio de Educación Especial Purísima Concepción (Granada).

## Equipo

| Miembro | Rol en el proyecto |
|---|---|
| Miembro A | Jefe/a de proyecto (JP) |
| Miembro B | Desarrollador/a (DEV AN) |
| Miembro C | Desarrollador/a (DEV RI) |

## Ramas, miembros y responsables

| Rama | Tarea | Responsable | Miembros |
|---|---|---|---|
| `main` | Rama principal: solo cambios terminados y que funcionan | Miembro A | Todos |
| `Tarea1_login` | Tarea 1: login accesible con pictogramas | Miembro A | Miembro A, Miembro B |
| `Tarea1_login_MiembroA` | Rama personal de la tarea 1 | — | Miembro A |
| `Tarea1_login_MiembroB` | Rama personal de la tarea 1 | — | Miembro B |
| `Tarea2_tareas` | Tarea 2: gestión de tareas personales | Miembro C | Miembro C, Miembro A |
| `Tarea2_tareas_MiembroC` | Rama personal de la tarea 2 | — | Miembro C |
| `Tarea2_tareas_MiembroA` | Rama personal de la tarea 2 | — | Miembro A |

## Flujo de trabajo

1. El responsable de cada tarea crea su rama desde `main` y la inicializa.
2. Cada miembro crea su rama personal desde la rama de la tarea (`TareaX_nombre_Miembro`), hace al menos dos commits y la une a la rama de la tarea.
3. Cuando todos han terminado, el responsable une la rama de la tarea a `main`.
4. Cada hito se marca con una etiqueta de versión.
5. Las incidencias se gestionan en Jira. La rama y el commit que las resuelven llevan su clave: `AGE-XX-descripcion` y `git commit -m "AGE-XX resumen"`.

## Versiones

| Versión | Contenido |
|---|---|
| `v1.0` | Hito 1: tareas 1 y 2 integradas en `main` |
| `v1.1` | Corrección de la incidencia de Jira AGE-1 |
