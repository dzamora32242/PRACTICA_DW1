# Plan de trabajo por fases

> Tú programas; Claude te orienta y revisa. Al terminar cada fase, pide una revisión («revisa la fase X»). Marca las casillas `[x]` según avances.

## Cómo trabajar cada página (rutina)
1. Escribe primero **solo el HTML** (estructura y contenido), sin estilos.
2. Ábrelo en el navegador y comprueba que los enlaces funcionan.
3. Añade el **CSS** en `css/estilos.css`.
4. Si tiene formulario, añade el **JS** de validación.
5. Comprueba en móvil (F12 → icono de dispositivo móvil).
6. Haz un commit: `git add . && git commit -m "Página X"`.

---

## Fase 0 — Preparación
- [ ] Enviar `preguntas_profesor.md` por Teams y anotar las respuestas.
- [ ] Actualizar `requisitos.md` con las respuestas.
- [ ] Mirar 3-4 landings de referencia (Trello, Linear, Asana, Notion) y anotar ideas.
- [ ] Decidir cómo se harán el sitemap y los bocetos.

## Fase 1 — Base de estilos (`css/estilos.css`)
Antes de cualquier página, define lo común:
- [ ] Variables CSS (colores, tipografía, espaciados, bordes) en `:root`.
- [ ] Reset básico (`box-sizing: border-box`, márgenes a 0).
- [ ] Tipografía y enlaces.
- [ ] Componentes: botones (`.btn`, `.btn-primario`, `.btn-secundario`), tarjetas (`.tarjeta`), insignias (`.badge`), formularios (`.campo`, `.error`, `.mensaje-error`).
- [ ] Cabecera y menú (con menú hamburguesa en móvil).
- [ ] Pie de página.

## Fase 2 — Parte pública
- [ ] `index.html` — landing.
- [ ] `proyectos.html` — catálogo público (+ filtro por estado en JS).
- [ ] `contacto.html` — formulario con validación.
- [ ] `login.html` — validación + redirección por email de prueba.
- [ ] `registro.html` — validación (contraseñas iguales, términos marcados...).
- [ ] `js/validacion.js` — funciones reutilizables (`esEmailValido`, `esTelefonoValido`, `mostrarError`, `limpiarErrores`...).

## Fase 3 — Perfil Developer (`developer/`)
- [ ] `proyectos.html` — listado con los suyos destacados.
- [ ] `perfil.html` — formulario de perfil.
- [ ] `enrolment.html` — formulario de enrolment con rol.
- [ ] `kanban.html` — tablero de 4 columnas del proyecto estrella.
- [ ] `tarjeta.html` — vista developer (campos editables según la tabla de permisos).
- [ ] `historial.html` — tabla de cambios.
- [ ] `gantt.html` — cronograma.

## Fase 4 — Perfil Project leader (`leader/`)
Copia las páginas de developer como punto de partida y adapta:
- [ ] `proyectos.html` — insignia «Leader», botones Nuevo/Editar/Archivar.
- [ ] `perfil.html`
- [ ] `proyecto-form.html` — creación/edición de proyecto (fecha fin ≥ inicio).
- [ ] `kanban.html` — con botón «Nueva tarjeta».
- [ ] `tarjeta.html` — vista leader (todo editable, asignar developers).
- [ ] `historial.html`, `gantt.html`

## Fase 5 — Perfil Partner (`partner/`)
- [ ] `proyectos.html` — solo proyectos con acceso.
- [ ] `perfil.html`
- [ ] `kanban.html` — sus tarjetas destacadas, el resto atenuadas.
- [ ] `tarjeta.html` — vista partner (solo comentarios).
- [ ] `historial.html`, `gantt.html`

## Fase 6 — Repaso final
- [ ] Revisar **todos los enlaces** (ninguno roto ni a `#` vacío si puede apuntar a una página).
- [ ] Probar **todos los formularios** con datos correctos e incorrectos.
- [ ] Probar en móvil, tablet y escritorio.
- [ ] Validar el HTML en https://validator.w3.org/ y el CSS en https://jigsaw.w3.org/css-validator/.
- [ ] Atributos `alt` en las imágenes y `<label>` en todos los campos.

## Fase 7 — Diseño y entrega
- [ ] Sitemap (diagrama de estructura web) como imagen.
- [ ] Bocetos de las páginas como imágenes.
- [ ] Preparar el ZIP de entrega en e-Campus.
- [ ] Preparar la defensa: saber explicar cada archivo JS y la organización del CSS.

---

## Chuleta para empezar

### Plantilla HTML de cada página
```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Título de la página | DevBoard</title>
  <link rel="stylesheet" href="css/estilos.css">   <!-- en subcarpetas: ../css/estilos.css -->
</head>
<body>
  <header> ... logo y menú ... </header>
  <main> ... contenido ... </main>
  <footer> ... pie ... </footer>
  <script src="js/validacion.js"></script>          <!-- solo si hace falta -->
</body>
</html>
```
**Cuidado con las rutas:** las páginas dentro de `developer/`, `leader/` y `partner/` deben usar `../` para llegar a `css/`, `js/`, `img/` y a las páginas públicas.

### Patrón de validación sencilla
```html
<form id="form-login" novalidate>
  <div class="campo">
    <label for="email">Email</label>
    <input type="email" id="email" name="email">
    <p class="mensaje-error" id="error-email"></p>
  </div>
  <button type="submit" class="btn btn-primario">Entrar</button>
</form>
```
```js
const formulario = document.getElementById("form-login");

formulario.addEventListener("submit", function (evento) {
  let hayErrores = false;
  const email = document.getElementById("email").value.trim();

  // Borramos los errores del intento anterior
  document.getElementById("error-email").textContent = "";

  if (email === "") {
    document.getElementById("error-email").textContent = "El email es obligatorio";
    hayErrores = true;
  } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)) {
    document.getElementById("error-email").textContent = "El formato del email no es válido";
    hayErrores = true;
  }

  if (hayErrores) {
    evento.preventDefault();   // impide que el formulario se envíe
  }
});
```
Cuando lo entiendas, mueve las comprobaciones repetidas (email, teléfono...) a funciones dentro de `js/validacion.js` para reutilizarlas en todos los formularios.
