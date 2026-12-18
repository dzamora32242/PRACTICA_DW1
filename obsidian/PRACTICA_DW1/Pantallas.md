---
tags: [dw1, practica, requisitos]
---
# Pantallas
↑ [[00 PRACTICA DW1 - Índice]]

## Públicas (raíz)
| Archivo | Pantalla | Notas |
|---|---|---|
| `index.html` | Landing | Hero, servicios, proyectos destacados, cifras, testimonios, CTA, pie. Referencias: Trello, Linear, Asana, Notion |
| `proyectos.html` | Catálogo público | Tarjetas con nombre, descripción, estado, tecnologías y año; filtro por estado en JS; sin proyectos archivados |
| `contacto.html` | Contacto/soporte | Nombre, email, asunto (select), mensaje (mín. 20 caracteres), privacidad |
| `login.html` | Login | Email, contraseña, «Recordarme» decorativo |
| `registro.html` | Registro de partner | Campos pendientes del profesor |

## Por perfil (`developer/`, `leader/`, `partner/`)
| Archivo | Pantalla |
|---|---|
| `perfil.html` | Edición de perfil |
| `proyectos.html` | Listado de proyectos (con lo propio destacado) |
| `kanban.html` | Tablero → [[Tablero Kanban]] |
| `tarjeta.html` | Formulario de tarjeta (permisos según el perfil) |
| `historial.html` | Tabla: fecha · autor · tarjeta · cambio |
| `gantt.html` | Cronograma hecho con CSS Grid |

## Exclusivas
- `developer/enrolment.html`: proyecto, rol, disponibilidad y comentario.
- `leader/proyecto-form.html`: crear/editar proyecto (campos pendientes del profesor; la fecha de fin debe ser igual o posterior a la de inicio).

## Listados por perfil
- **Developer:** insignia «Enrolado» + rol; botón «Enrolarme» o «Ver tablero».
- **Leader:** insignia «Leader»; botones Nuevo · Editar · Archivar (el archivado se simula con `confirm()` y un estilo atenuado).
- **Partner:** solo los proyectos con acceso.
