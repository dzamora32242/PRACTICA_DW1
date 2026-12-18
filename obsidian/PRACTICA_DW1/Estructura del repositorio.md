---
tags: [dw1, practica, repo]
---
# Estructura del repositorio
↑ [[00 PRACTICA DW1 - Índice]]

Repo: `dzamora32242/PRACTICA_DW1`, rama `claude/tender-ramanujan-b7hn1a`.

```
/
├── index.html · proyectos.html · contacto.html · login.html · registro.html
├── css/estilos.css        CSS único, mobile-first
├── js/validacion.js       Funciones reutilizables (+ un JS por formulario)
├── img/
├── developer/  perfil, proyectos, enrolment, kanban, tarjeta, historial, gantt
├── leader/     perfil, proyectos, proyecto-form, kanban, tarjeta, historial, gantt
├── partner/    perfil, proyectos, kanban, tarjeta, historial, gantt
├── docs/       Enunciado (MD y PDF), requisitos, preguntas al profesor, plan de trabajo
└── obsidian/   Estas notas
```

> [!warning] Rutas relativas
> Las páginas dentro de `developer/`, `leader/` y `partner/` usan `../` para llegar a `css/`, `js/`, `img/` y a las páginas públicas.

El esqueleto ya está creado: los HTML están casi vacíos y cada uno tiene un comentario `TODO` que dice qué va en esa página.
