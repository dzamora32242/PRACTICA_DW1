# Documento de requisitos — Práctica Final Desarrollo Web I

> Recoge lo decidido en la entrevista inicial. Lo marcado **[PENDIENTE PROFESOR]** se confirmará en la consultoría por Teams (ver `preguntas_profesor.md`). Mientras tanto se usa la propuesta provisional indicada.

## 1. Visión general

Interfaz web (sin backend) de una startup tecnológica que gestiona su catálogo de proyectos software: los ya desarrollados, los que están en desarrollo y los planificados.

| Aspecto | Decisión |
|---|---|
| Nombre de la startup | Genérico: **DevBoard** (se puede cambiar en cualquier momento) |
| Tecnología | HTML + CSS + JavaScript **vanilla**, sin librerías ni frameworks |
| Estilo visual | SaaS moderno (tipo Trello/Linear): limpio, tarjetas, sombras suaves, tipografía sans-serif, un color de acento |
| Responsive | Sí, **mobile-first** (móvil → tablet → escritorio) |
| Idioma | Español |
| Contenido | 100 % estático; JS solo para validación e interacción |
| Cabecera/menú | Copiados en cada HTML (sin inyectar con JS) |
| Persistencia | Ninguna. No se usa localStorage/sessionStorage para credenciales |
| Autor del código | El alumno; Claude orienta, explica y revisa |

## 2. Perfiles de acceso

### 2.1 Público (sin autenticación)
- Landing page (presentación de la empresa).
- Catálogo de proyectos (solo información pública).
- Contacto/soporte (formulario con validación).
- Login y registro de partner.

### 2.2 Developer (empleado, dado de alta por la empresa)
- Editar su perfil: nombre, apellidos, email, teléfono.
- Hacer *enrolment* en un proyecto eligiendo rol: **Front-end developer, Back-end developer, Data scientist, QA engineer**.
- Ver todos los proyectos, **destacando** aquellos en los que está enrolado (insignia «Enrolado» + borde de color).
- En el tablero Kanban: cambiar el estado de una tarjeta (solo a estados admisibles) y rellenar información en ella.

### 2.3 Project leader (empleado, dado de alta por la empresa)
- Editar su perfil.
- Crear / editar / archivar proyectos.
- Ver todos los proyectos, **destacando** aquellos de los que es leader (insignia «Leader»).
- Crear / modificar tarjetas Kanban y asignarlas a developers del proyecto.

### 2.4 Partner tecnológico (se registra él mismo)
- Editar su perfil.
- Ver solo los proyectos a los que se le ha dado acceso.
- En el tablero: rellenar información **solo** en las tarjetas a las que está asignado.

### 2.5 Simulación de sesión
- Cada perfil tiene **sus propias páginas HTML** en una carpeta (`developer/`, `leader/`, `partner/`).
- El login valida el formulario y, con JS, redirige según el email de un usuario de prueba:

| Email de prueba | Redirige a |
|---|---|
| `dev@devboard.com` | `developer/proyectos.html` |
| `leader@devboard.com` | `leader/proyectos.html` |
| `partner@devboard.com` | `partner/proyectos.html` |
| cualquier otro email válido | mensaje «Usuario o contraseña incorrectos» |

(Contraseña: cualquiera que cumpla el formato; no se comprueba.)

## 3. Pantallas

### 3.1 Obligatorias

| # | Pantalla | Perfiles | Archivo(s) |
|---|---|---|---|
| 1 | Landing page | Público | `index.html` |
| 2 | Registro de partner | Público | `registro.html` |
| 3 | Login | Público | `login.html` |
| 4 | Edición de perfil | Dev, Leader, Partner | `*/perfil.html` |
| 5 | Listado de proyectos | Dev, Leader, Partner (+ catálogo público) | `*/proyectos.html`, `proyectos.html` |
| 6 | Tablero Kanban | Dev, Leader, Partner | `*/kanban.html` |
| 7 | Formulario de tarjeta Kanban | Dev, Leader, Partner (3 vistas) | `*/tarjeta.html` |
| 8 | Creación de proyecto | Leader | `leader/proyecto-form.html` |
| 9 | Historial de cambios | Dev, Leader, Partner | `*/historial.html` |

### 3.2 Adicionales
| Pantalla | Perfiles | Archivo |
|---|---|---|
| Contacto / soporte | Público | `contacto.html` |
| Enrolment en proyecto | Dev | `developer/enrolment.html` |
| Vista Gantt | Dev, Leader, Partner | `*/gantt.html` |

## 4. Detalle por pantalla

### 4.1 Landing (`index.html`)
Secciones: cabecera con logo + menú (Inicio, Proyectos, Contacto, Iniciar sesión, botón «Hazte partner»); hero con eslogan y llamadas a la acción; «Qué hacemos» (3-4 tarjetas de servicios); proyectos destacados (3, enlazan al catálogo); cifras (proyectos, clientes, empleados); testimonios de partners; CTA final de registro; pie de página con enlaces, contacto y redes.
*Investigar landings de referencia: Trello, Linear, Asana, Notion, Atlassian.*

### 4.2 Catálogo público (`proyectos.html`)
Rejilla de tarjetas de proyecto con: nombre, descripción corta, estado (Completado / En desarrollo / Planificado), tecnologías (etiquetas) y año. Filtro por estado hecho con JS (mostrar/ocultar tarjetas). No muestra proyectos archivados ni información interna.

### 4.3 Contacto (`contacto.html`)
Formulario: nombre, email, asunto (select: Soporte, Comercial, Partners, Otro), mensaje (mín. 20 caracteres), aceptar política de privacidad.

### 4.4 Login (`login.html`)
Campos: email, contraseña, «Recordarme» (decorativo). Enlaces a registro y a «¿Olvidaste tu contraseña?» (puede apuntar a contacto).

### 4.5 Registro de partner (`registro.html`) — **[PENDIENTE PROFESOR]**
Propuesta provisional (básica): nombre, apellidos, empresa, email, teléfono, contraseña, confirmar contraseña, aceptar términos.

### 4.6 Perfil (`*/perfil.html`)
Campos obligatorios del enunciado: nombre, apellidos, email, teléfono. El partner podría añadir empresa **[PENDIENTE PROFESOR]**. Botones Guardar / Cancelar. Al guardar con datos válidos, mensaje «Cambios guardados» (sin almacenar nada).

### 4.7 Listados de proyectos
- **Developer:** todos los proyectos; los suyos destacados con insignia «Enrolado» y su rol. Botón «Enrolarme» en los que no lo está → `enrolment.html`. Botón «Ver tablero» en los suyos.
- **Leader:** todos los proyectos; los suyos con insignia «Leader». Botón «Nuevo proyecto». En los suyos: Ver tablero, Editar, Archivar (el archivado se simula con JS: confirm() + la tarjeta pasa a estilo archivado).
- **Partner:** solo los proyectos con acceso concedido.
- Los tres: filtro por estado con JS.

### 4.8 Tablero Kanban (`*/kanban.html`)
- 4 columnas: **Pendiente → En curso → Pruebas → Hecho**.
- Cada tarjeta muestra: título, prioridad, asignados (iniciales en círculo), fecha límite.
- Pulsar una tarjeta abre `tarjeta.html`.
- Pestañas del proyecto: Tablero · Gantt · Historial.
- Leader: botón «Nueva tarjeta».
- Partner: sus tarjetas asignadas destacadas; las demás atenuadas y sin enlace.
- Responsive: en móvil las columnas se apilan o se desplazan horizontalmente.

**Estados admisibles** (el cambio se hace solo con un desplegable en el formulario de la tarjeta, no con drag & drop). Propuesta: solo se puede pasar al estado anterior o al siguiente:

| Desde | Puede pasar a |
|---|---|
| Pendiente | En curso |
| En curso | Pendiente, Pruebas |
| Pruebas | En curso, Hecho |
| Hecho | Pruebas |

**[PENDIENTE PROFESOR]** confirmar las transiciones.

### 4.9 Formulario de tarjeta (`*/tarjeta.html`) — campos **[PENDIENTE PROFESOR]**
Propuesta provisional de campos y permisos por vista:

| Campo | Leader | Developer | Partner |
|---|---|---|---|
| Título | Editar | Solo lectura | Solo lectura |
| Descripción | Editar | Editar | Solo lectura |
| Estado | Editar | Editar (solo transiciones admisibles) | Solo lectura |
| Prioridad | Editar | Solo lectura | Solo lectura |
| Asignados (developers del proyecto) | Editar | Solo lectura | Solo lectura |
| Fecha límite | Editar | Solo lectura | Solo lectura |
| Comentario / notas | Editar | Editar | Editar |

Para «solo lectura» se usan los atributos `disabled` o `readonly` en el HTML de cada vista.

### 4.10 Formulario de proyecto (`leader/proyecto-form.html`) — campos **[PENDIENTE PROFESOR]**
Propuesta provisional (intermedia): nombre, descripción, estado, fecha de inicio, fecha de fin (posterior a la de inicio), tecnologías, partners con acceso.

### 4.11 Historial de cambios (`*/historial.html`)
**Tabla simple** con columnas: fecha y hora, autor, tarjeta afectada, descripción del cambio. Unas 15-20 filas inventadas y coherentes con el tablero.

### 4.12 Enrolment (`developer/enrolment.html`)
Formulario: proyecto (select o fijo), rol (radio o select: Front-end, Back-end, Data scientist, QA engineer), motivación/comentario opcional, disponibilidad (horas/semana).

### 4.13 Gantt (`*/gantt.html`)
Cronograma estático del proyecto estrella con CSS Grid: filas = tareas o fases, columnas = semanas, barras de colores según estado. Leyenda de colores.

## 5. Validación de formularios (JavaScript)

Enfoque **lo más sencillo posible**:
- El `<form>` lleva el atributo `novalidate` para que la validación la haga **nuestro JS**.
- Se valida **al enviar** (evento `submit`): si hay errores se llama a `event.preventDefault()` y se muestra un mensaje de texto bajo cada campo erróneo (y el campo se marca con una clase CSS `error`).
- Si todo es correcto: mensaje de éxito o redirección.

Reglas comunes:

| Campo | Regla |
|---|---|
| Nombre / apellidos | Obligatorio, 2-50 caracteres, solo letras y espacios |
| Email | Obligatorio, formato válido (expresión regular) |
| Teléfono | Obligatorio, 9 dígitos (formato español) |
| Contraseña | Mín. 8 caracteres, al menos 1 mayúscula y 1 número |
| Confirmar contraseña | Igual a la contraseña |
| Checkbox de términos | Debe estar marcado |
| Select | Debe elegirse una opción distinta de la vacía |
| Textos largos | Longitud mínima/máxima según el campo |
| Fechas | Obligatorias; fin ≥ inicio |

## 6. Datos inventados

- **6-8 proyectos**, mezclando estados: 2 completados, 3 en desarrollo, 1-2 planificados, 1 archivado.
- **1 proyecto estrella** con tablero completo (12-16 tarjetas), Gantt e historial.
- Unos **8 empleados** (incluyendo leaders) y **2-3 partners**.
- Usuario developer de prueba: enrolado en 2-3 proyectos. Leader de prueba: leader de 2 proyectos. Partner de prueba: acceso a 2 proyectos.
- Los enlaces «Ver tablero» de los demás proyectos apuntan también al tablero del proyecto estrella **[PENDIENTE PROFESOR: confirmar si basta un tablero de ejemplo]**.

## 7. Estructura de carpetas

```
/
├── index.html            Landing
├── proyectos.html        Catálogo público
├── contacto.html
├── login.html
├── registro.html
├── css/
│   └── estilos.css       Un único CSS para todo el sitio
├── js/
│   ├── validacion.js     Funciones de validación reutilizables
│   ├── login.js
│   ├── registro.js
│   └── ...               Un JS por formulario/página que lo necesite
├── img/
├── developer/            perfil, proyectos, enrolment, kanban, tarjeta, historial, gantt
├── leader/               perfil, proyectos, proyecto-form, kanban, tarjeta, historial, gantt
├── partner/              perfil, proyectos, kanban, tarjeta, historial, gantt
└── docs/                 Enunciado, requisitos, diseño (sitemap y bocetos)
```

## 8. Entregables

1. Diseño de la solución: diagrama de estructura web (sitemap) y bocetos de las páginas, **como imágenes**. *Forma de hacerlo: por decidir.*
2. Código fuente: HTML, CSS, JS e imágenes.

## 9. Fuera de alcance
- Backend, base de datos o almacenamiento de credenciales.
- Contenido generado dinámicamente (las páginas son estáticas; JS solo valida y muestra/oculta).
- Drag & drop en el Kanban.
