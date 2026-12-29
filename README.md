# AeroMetrics

Panel estadístico del tráfico aerocomercial argentino, con datos de ANAC. Datos cargados hasta noviembre de 2026.

Es un sitio estático: no necesita compilación ni variables de entorno. Vercel publica los archivos de esta carpeta tal como están.

| Archivo | Contenido |
| --- | --- |
| `index.html` | Página y estilos |
| `app.js` | Aplicación, compilada y minificada |
| `data.js` | Datos del panel |
| `geo.js` | Mapa base |
| `vercel.json` | Caché y cabeceras |

## Cómo actualizar

`app.js`, `data.js` y `geo.js` son archivos generados por `build_site.py`, que está junto con los datos de origen en el backup de scripts del proyecto, fuera de este repositorio. Para actualizar, se genera el sitio de nuevo y se reemplazan todos los archivos juntos.

Los navegadores guardan los `.js` durante un año. Si se edita uno a mano, hay que cambiar también su `?v=` en `index.html` (los primeros 8 caracteres del MD5 del archivo); si no, quienes ya visitaron el sitio siguen viendo la versión anterior.
