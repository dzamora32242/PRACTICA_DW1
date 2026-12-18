---
tags: [dw1, practica, javascript]
---
# Validación de formularios
↑ [[00 PRACTICA DW1 - Índice]]

Enfoque **sencillo**:
1. El `<form>` lleva `novalidate`, para que valide nuestro JS y no el navegador.
2. Se escucha el evento `submit`.
3. Si hay errores: `evento.preventDefault()` + mensaje en un `<p class="mensaje-error">` bajo el campo + clase CSS `error`.
4. Si todo está bien: mensaje de éxito o redirección.
5. Las funciones repetidas se reutilizan desde `js/validacion.js` (`esEmailValido`, `esTelefonoValido`, `mostrarError`, `limpiarErrores`).

## Reglas
| Campo | Regla |
|---|---|
| Nombre / apellidos | Obligatorio, 2-50 caracteres, solo letras y espacios |
| Email | `/^[^\s@]+@[^\s@]+\.[^\s@]+$/` |
| Teléfono | 9 dígitos |
| Contraseña | Mín. 8 caracteres, al menos 1 mayúscula y 1 número |
| Confirmar contraseña | Igual a la contraseña |
| Checkbox de términos | Marcado |
| Select | Distinto de la opción vacía |
| Fechas | Obligatorias; fin ≥ inicio |

## Ejemplo mínimo
```js
const formulario = document.getElementById("form-login");
formulario.addEventListener("submit", function (evento) {
  let hayErrores = false;
  const email = document.getElementById("email").value.trim();
  document.getElementById("error-email").textContent = "";
  if (email === "") {
    document.getElementById("error-email").textContent = "El email es obligatorio";
    hayErrores = true;
  } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)) {
    document.getElementById("error-email").textContent = "El formato del email no es válido";
    hayErrores = true;
  }
  if (hayErrores) evento.preventDefault();
});
```
