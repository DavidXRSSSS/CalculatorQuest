# Project memory

## Product intent & audience

- Juego RPG arcade de pixel art con mecánica de "salas" que incluye: calculadora (posiblemente de progresión/daño), jefes secretos y sistema de logros.
- Audiencia: jugadores en español (interfaz en español).

## Brand personality & voice

- Tono casual y directo en las respuestas; la UI parece usar etiquetas cortas en español ("Rooms").

## Visual design & UX direction

- Layout con paneles en las esquinas de la pantalla (el panel "Rooms" estaba abajo a la izquierda).
- Preferencia del usuario: evitar elementos de UI que parezcan funcionales pero no lo estén; debe eliminarse lo que no funciona, no ocultarlo.

## Decisions, constraints & rationale

- Eliminado por completo el modo multijugador/online "Rooms" (panel abajo a la izquierda) porque no funcionaba y el usuario lo consideró inútil.
- La eliminación no afectó: calculadora, jefes secretos ni logros.
- Proyecto Next.js; la app vivía en la subcarpeta `calculadora-rpg-pixel-art/`, lo que rompía el despliegue (buscaba `next` en la raíz). Solución: mover todos los archivos (páginas, componentes, imágenes, sonidos, configuración) a la raíz y eliminar la subcarpeta para evitar duplicados. La compilación desde la raíz funciona.
- Despliegue en Netlify: el `netlify.toml` estaba configurado para export estático (`publish: out`), pero el sitio incluye rutas dinámicas (`/api/admin` con server-render), por lo que la compilación pasaba pero el plugin fallaba al no encontrar `out/`. Corregido a modo servidor (App Router de Next.js en Netlify). Compilación de Next.js verificada OK tras el cambio.
- Nota: el sitio tiene una ruta `/admin` protegida por `/api/admin` (propósito sin confirmar).

## Open questions & assumptions

- Supuesto: no hay intención de reintroducir funcionalidad online/multijugador a futuro.
- Pendiente confirmar qué es exactamente la "calculadora" dentro del juego y su rol en la mecánica principal.
- Pendiente: reintentar el despliegue en Netlify tras cambiar al modo servidor; confirmar que funciona en producción.
- Pendiente aclarar el propósito/rol de la ruta `/admin` y su API.