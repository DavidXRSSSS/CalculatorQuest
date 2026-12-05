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
- Proyecto Next.js; la app vivía en la subcarpeta `calculadora-rpg-pixel-art/`, lo que rompía el despliegue (buscaba `next` en la raíz). Solución: mover todos los archivos (páginas, componentes, imágenes, sonidos, configuración) a la raíz y eliminar la subcarpeta para evitar duplicados. La compilación desde la raíz funciona; usuario pendiente de reintentar despliegue.

## Open questions & assumptions

- Supuesto: no hay intención de reintroducir funcionalidad online/multijugador a futuro.
- Pendiente confirmar qué es exactamente la "calculadora" dentro del juego y su rol en la mecánica principal.
- Pendiente confirmar que el despliegue funciona tras mover la app a la raíz.