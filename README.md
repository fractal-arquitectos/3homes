# 3homes

Páginas de acceso (cascarones) de 3 Homes, publicadas con GitHub Pages. No contienen datos ni claves: cada página pide su
contenido al web app de Apps Script con la clave que va en el link, después del `#`.

| Carpeta | Link | Qué abre |
|---|---|---|
| `obra/` | `https://fractal-arquitectos.github.io/3homes/obra/#<clave>` | Calendario de obra (revisión) |
| `consulta/` | `https://fractal-arquitectos.github.io/3homes/consulta/#<clave>` | Consulta de facturas y pagos |
| `autorizacion/` | `https://fractal-arquitectos.github.io/3homes/autorizacion/#<clave>` | Autorización de pagos (autorizar o solo lectura, según la clave) |
| `pagos/` | `https://fractal-arquitectos.github.io/3homes/pagos/#<clave>` | Registro de pagos |
| `facturas/` | `https://fractal-arquitectos.github.io/3homes/facturas/#<clave>` | Captura de facturas (reemplaza al formulario de Tally) |
| `casas/` | `https://fractal-arquitectos.github.io/3homes/casas/#<clave>` | Alta, actualización y baja de casas (reemplaza al formulario de Tally) |
| `lien/` | `https://fractal-arquitectos.github.io/3homes/lien/#<clave>` | Captura de lien releases (reemplaza al formulario de Tally) |
| `acabados/` | `https://fractal-arquitectos.github.io/3homes/acabados/#<clave>` | Acabados de cada casa: elegir y definir con selectores (editar o solo lectura, según la clave) |
| `proveedores/` | `https://fractal-arquitectos.github.io/3homes/proveedores/#<clave>` | Proveedores: qué le falta a cada uno, alta y actualización (reemplaza al formulario de Tally) |
| `estados/` | `https://fractal-arquitectos.github.io/3homes/estados/#<clave>` | Estados de cuenta de proveedores por casa y totales (solo consulta) |

- Sin modo prueba en consulta, autorización, pagos, facturas, casas, lien (08/12/2026) y proveedores (09/12/2026): todo lo que se guarda es real. El calendario de obra conserva su `?prueba=1`.
- Cada carpeta tiene su propio título y vista previa (`og:*` y `vista.png`), que es lo que se ve al compartir el link.
- El web app decide por la clave qué página entrega; la carpeta solo cambia el título, la vista previa y el texto de carga.
  Los links viejos (`tablero-proveedores/#<clave>`) siguen abriendo con las mismas claves.
- Si cambia la URL del web app, hay que actualizar la constante `WEBAPP` de cada `index.html` (y la de `tablero-proveedores`).
- El código del sistema y la copia de referencia de estas páginas están en el repositorio privado `tz-sincronizar`
  (`paginas/3homes/`).
