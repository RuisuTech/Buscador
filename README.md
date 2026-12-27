# Buscador

Buscador web rápido que abre tus consultas en Google, con fondo personalizable y la piel del sistema de diseño de RuisuTech ([kit.ruisu.tech](https://kit.ruisu.tech)): cuarto oscuro, acento azul y tipografías Cormorant Garamond, Plus Jakarta Sans y JetBrains Mono.

## Estructura

- `index.html` — Página principal: buscador, controles de tema/fondo y pie del ecosistema.
- `styles.css` — Tokens y componentes visuales del kit RuisuTech.
- `PixelYelanLite.png` — Imagen de fondo predeterminada.
- `README.md` — Este archivo.

## Uso

Abre `index.html` en un navegador, escribe tu consulta y pulsa **Enter** o **Buscar**. Google se abrirá en una pestaña nueva.

- **Cargar ejemplo**: rellena el buscador con una consulta de prueba.
- `/` enfoca el buscador y `Escape` lo limpia.
- El botón de **tema** alterna entre oscuro y claro; se recuerda en `localStorage`.
- El botón de **fondo** permite subir una imagen propia; también se guarda en `localStorage`.
- Todo funciona sin registro, sin dependencias y sin build.
