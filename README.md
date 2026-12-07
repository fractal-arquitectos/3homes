# 3homes

Páginas de acceso (cascarones) de 3 Homes, publicadas con GitHub Pages. No contienen datos ni claves: cada página pide su
contenido al web app de Apps Script con la clave que va en el link, después del `#`.

| Carpeta | Link | Qué abre |
|---|---|---|
| `obra/` | `https://fractal-arquitectos.github.io/3homes/obra/#<clave>` | Calendario de obra (revisión) |

- Modo prueba: `?prueba=1` antes del `#`.
- Cada carpeta tiene su propio título y vista previa (`og:*` y `vista.png`), que es lo que se ve al compartir el link.
- Si cambia la URL del web app, hay que actualizar la constante `WEBAPP` de cada `index.html` (y la de `tablero-proveedores`).
- El código del sistema y la copia de referencia de estas páginas están en el repositorio privado `tz-sincronizar`
  (`paginas/3homes/`).
