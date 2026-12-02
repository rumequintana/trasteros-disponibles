# Trasteros Plaza Peñón 4, 5 y 6 — Vista pública

Página de catálogo de trasteros disponibles para compradores.

## Archivos

- `index.html` — página pública (estructura y diseño). No requiere tocar al actualizar estados.
- `data.json` — datos de los 88 trasteros. **Este es el único fichero que hay que actualizar** cuando cambie un estado de venta o reserva.

## Cómo actualizar los estados

1. Desde la aplicación de gestión, exporta de nuevo `ESTADO_TRASTEROS.xlsx` con los estados al día.
2. Regenera el `data.json` (pídemelo o te paso un script Python de 10 líneas).
3. `git commit` + `git push` del `data.json` únicamente.
4. GitHub Pages servirá la nueva versión en pocos segundos.

## Estructura de `data.json`

Array de 88 objetos, uno por trastero. Campos:

| Campo | Descripción |
|---|---|
| `fase` | `"A"` o `"B"` |
| `numero` | Número del trastero dentro de su fase |
| `s_util` | Superficie útil en m² |
| `sczc` | Superficie construida + zonas comunes (la que se publica) |
| `precio` | Precio de venta en € |
| `estado` | `"V"` vendido · `"R"` reservado · `""` disponible |
| `tarifa_m2` | €/m² de referencia para alquiler |
| `alq_est` | Renta mensual estimada en € (solo para disponibles) |

Si editas `estado` a mano en el JSON, un trastero marcado como `""` (vacío) pasará automáticamente a mostrarse como disponible al recargar la página.

## Publicar en GitHub Pages

1. Crea un repositorio en GitHub (puede ser privado o público).
2. Sube `index.html` y `data.json` a la raíz.
3. `Settings` → `Pages` → `Source: Deploy from a branch` → `main` / `/ (root)`.
4. A los pocos minutos tendrás una URL tipo `https://tu-usuario.github.io/nombre-repo/`.

## Nota sobre abrir el HTML desde el disco

Si haces doble clic sobre `index.html` en tu ordenador, algunos navegadores bloquean el `fetch('data.json')` por seguridad (política de origen `file://`). Dos opciones:

- **Servidor local**: abre terminal en la carpeta y ejecuta `python3 -m http.server 8000`, luego entra a `http://localhost:8000`.
- **GitHub Pages** (recomendado): funciona sin problemas porque sirve por `https://`.
