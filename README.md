# Vortex64 — sitio oficial

🇪🇸 Español · [🇬🇧 English](README.en.md)

![Licencia](https://img.shields.io/badge/licencia-GPL--3.0--or--later-blue)
![HTML](https://img.shields.io/badge/HTML%20%2F%20CSS%20%2F%20JS-sin%20dependencias-lightgrey)

Sitio web de **[Vortex64](https://github.com/SugarSV11/Vortex64)**, emulador de Nintendo 64 nativo para Windows 10/11 x64 y Linux, creado por SugarSV11.

**➡️ https://sugarsv11.github.io/vortex64-site/**

## Qué es

Una landing page estática, sin frameworks ni paso de compilación: HTML, CSS y JavaScript puros, publicada con GitHub Pages.

- Portada con presentación de capturas reales (Super Mario 64 USA en Vortex64).
- Secciones de características, recorrido por la interfaz, galería con visor ampliado, primeros pasos, especificaciones técnicas y descarga.
- Selector de plataforma Windows / Linux: detecta el sistema del visitante y cambia el enlace de descarga, el código fuente y el repositorio.
- Idioma español / inglés con el botón de la barra superior o con `?lang=en`.
- Accesible: enlace de salto, `aria-*`, respeto a `prefers-reduced-motion`, y descarga de Linux disponible sin JavaScript (bloque `noscript`).
- SEO: metadatos, Open Graph, Schema.org, `sitemap.xml` y `robots.txt`.

## Capturas

| | |
|---|---|
| ![Pantalla de título](assets/screenshots/title.jpg) | ![Biblioteca](assets/screenshots/library.png) |
| ![Ajustes](assets/screenshots/settings.png) | ![Ajustes gráficos](assets/screenshots/settings-graphics.png) |

## Requisitos

- Cualquier navegador moderno.
- Para verlo en local: Python 3 (o cualquier servidor HTTP estático).

## Instalación y uso en local

```bash
git clone https://github.com/SugarSV11/vortex64-site.git
cd vortex64-site
python3 -m http.server 8000      # en Windows: py -m http.server 8000
```

Abre http://localhost:8000 (o http://localhost:8000/?lang=en para la versión en inglés).

## Compilación

No hace falta: el sitio se sirve tal cual. GitHub Pages publica la rama `main`; `.nojekyll` evita el procesado con Jekyll.

## Estructura

| Archivo | Contenido |
|---|---|
| `index.html` | Todo el contenido. El texto en inglés va en los atributos `data-en`, `data-en-alt` y `data-en-aria-label`. |
| `style.css` | Estilos y diseño adaptable. |
| `script.js` | Presentación de la portada, galería, recorrido, contadores, selector de plataforma, enlaces de descarga e idioma. |
| `assets/brand/` | Logotipos y favicon. |
| `assets/screenshots/` | Capturas de Vortex64. |
| `sitemap.xml`, `robots.txt` | SEO. |

### Actualizar una descarga

Los enlaces de Windows están directamente en `index.html`. El de Linux está en el objeto `builds` de `script.js` (y en el bloque `noscript` de `index.html`). Al publicar una versión nueva de Vortex64 hay que cambiar ambos.

## Estado del proyecto

En producción y mantenido. Se actualiza con cada versión de Vortex64. Historial de cambios en [CHANGELOG.md](CHANGELOG.md).

## Licencia

Copyright © 2026 SugarSV11.

El código del sitio (HTML, CSS y JavaScript) es software libre bajo la **GNU General Public License v3.0 o posterior** ([`LICENSE`](LICENSE)).

Las capturas muestran *Super Mario 64*, propiedad de Nintendo; no están cubiertas por esta licencia y se usan solo para ilustrar el emulador. Vortex64 se basa en Project64 (GPLv2); el crédito aparece en el pie de la página. Este proyecto no está afiliado a Nintendo.
