---
tags: [dw1, practica, requisitos]
---
# Perfiles y permisos
↑ [[00 PRACTICA DW1 - Índice]]

## Público (sin login)
Landing, catálogo público de proyectos (solo información pública), contacto/soporte, login y registro de partner.

## Developer (dado de alta por la empresa)
- Editar perfil (nombre, apellidos, email, teléfono).
- **Enrolment** en un proyecto eligiendo rol: Front-end developer · Back-end developer · Data scientist · QA engineer.
- Ver todos los proyectos, **destacando** en los que está enrolado.
- En el Kanban: cambiar el estado de una tarjeta (solo a estados admisibles) y rellenar información en ella.

## Project leader (dado de alta por la empresa)
- Editar perfil.
- Crear / editar / archivar proyectos.
- Ver todos los proyectos, **destacando** los que lidera.
- Crear y modificar tarjetas Kanban, asignándolas a developers del proyecto.

## Partner tecnológico (se registra él mismo)
- Editar perfil.
- Ver solo los proyectos a los que tiene acceso.
- Rellenar información en las tarjetas a las que está asignado.

## Simulación de sesión
| Email de prueba | Redirige a |
|---|---|
| `dev@devboard.com` | `developer/proyectos.html` |
| `leader@devboard.com` | `leader/proyectos.html` |
| `partner@devboard.com` | `partner/proyectos.html` |
| otro email válido | «Usuario o contraseña incorrectos» |

La contraseña no se comprueba: vale cualquiera que cumpla el formato.

## Permisos en la tarjeta (provisional, pendiente del profesor)
| Campo | Leader | Developer | Partner |
|---|---|---|---|
| Título | ✏️ | 👁 | 👁 |
| Descripción | ✏️ | ✏️ | 👁 |
| Estado | ✏️ | ✏️ (transiciones admisibles) | 👁 |
| Prioridad | ✏️ | 👁 | 👁 |
| Asignados | ✏️ | 👁 | 👁 |
| Fecha límite | ✏️ | 👁 | 👁 |
| Comentarios | ✏️ | ✏️ | ✏️ |

✏️ = editable · 👁 = solo lectura (`disabled`/`readonly`)
