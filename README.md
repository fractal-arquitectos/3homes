# 3homes

Páginas de acceso (cascarones) de 3 Homes, publicadas con GitHub Pages. No contienen datos ni claves: cada página pide su
contenido al web app de Apps Script con la clave que va en el link, después del `#`.

| Carpeta | Link | Qué abre |
|---|---|---|
| `obra/` | `https://fractal-arquitectos.github.io/3homes/obra/#<clave>` | Calendario de obra (revisión) |
| `consulta/` | `https://fractal-arquitectos.github.io/3homes/consulta/#<clave>` | Consulta de facturas y pagos |
| `autorizacion/` | `https://fractal-arquitectos.github.io/3homes/autorizacion/#<clave>` | Autorización de pagos (autorizar o solo lectura, según la clave) |
| `pagos/` | `https://fractal-arquitectos.github.io/3homes/pagos/#<clave>` | Registro de pagos |

- Modo prueba: `?prueba=1` antes del `#`.
- Cada carpeta tiene su propio título y vista previa (`og:*` y `vista.png`), que es lo que se ve al compartir el link.
- El web app decide por la clave qué página entrega; la carpeta solo cambia el título, la vista previa y el texto de carga.
  Los links viejos (`tablero-proveedores/#<clave>`) siguen abriendo con las mismas claves.
- Si cambia la URL del web app, hay que actualizar la constante `WEBAPP` de cada `index.html` (y la de `tablero-proveedores`).
- El código del sistema y la copia de referencia de estas páginas están en el repositorio privado `tz-sincronizar`
  (`paginas/3homes/`).
