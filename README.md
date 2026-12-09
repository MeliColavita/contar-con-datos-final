# Cáncer de mama en Argentina

**Sitio en vivo:** https://cancerdemama.com.ar

**Primera mención, categoría Exploración interactiva, Concurso Contar con Datos 2026- Universidad de San Andrés.**

Sitio web de visualización de datos sobre detección de cáncer de mama, en 3 capítulos. Cuenta con datos y con una narración pensada para emocionar y concientizar, no solo para informar.

## Equipo

Proyecto desarrollado en equipo por [@brendaabatedaga](https://github.com/brendaabatedaga), [@emiwampl](https://github.com/emiwampl) y [@MeliColavita](https://github.com/MeliColavita).

**Reparto inicial**
- [@MeliColavita](https://github.com/MeliColavita): estructura base del sitio (`index.html`, `style.css` y `script.js`) y módulo 3.
- [@emiwampl](https://github.com/emiwampl): módulo 1.
- [@brendaabatedaga](https://github.com/brendaabatedaga): módulo 2.

Después los tres trabajamos juntos en el refinamiento de todos los módulos y en la limpieza y el cruce de datos. [@MeliColavita](https://github.com/MeliColavita) editó los videos y el audio.

| Capítulo | Módulo | Prefijo | Archivos |
|---|---|---|---|
| 1 Argentina hoy | 1 | `em-` | `modulo1.css`, `modulo1.js` |
| 2 El tiempo | 2 | `br-` | `modulo2.css`, `modulo2.js` |
| 3 El futuro | 3 | `me-` | `modulo3.css`, `modulo3.js` |

El HTML de cada módulo va dentro de su capítulo en `index.html` (hay un `<div class="ui-wrap ..-wrap">` esperándolo).

## Los datos

Los datos del sitio se limpiaron y cruzaron con scripts en Python y Pandas:

- `limpiar_mortalidad_mama.py`: calcula la mortalidad por cáncer de mama (CIE-10 C50) en mujeres de América Latina, con tasas brutas y ajustadas por edad. Fuentes: WHO Mortality Database y Naciones Unidas (World Population Prospects 2024).
- `limpiar_datos.py`: limpia la base de mamógrafos (códigos postales en los nombres, localidades repetidas y mamógrafos duplicados).
- `geocodificar_mamografos.py`: ubicación geográfica de los mamógrafos para el mapa.
- `convertir_sin_mamografo.py`: cruza el listado de localidades sin mamógrafo (Georef/INDEC/IGN) con la base de mamógrafos, para que el buscador muestre la localidad más cercana con cobertura.

## Reglas de trabajo
1. **Archivos generales** (`index.html` fuera de tu capítulo, `style.css`, `script.js`): no se tocan sin avisar al equipo. Ahí están los colores, la intro, el menú y los componentes compartidos `ui-*`.
2. Tus estilos y tu código van **solo** en tus archivos, con tu prefijo.
3. Usá las variables de color de `:root` (`--rose-strong`, `--panel`, `--text-dim`...) y los componentes `ui-*`. Nada de colores sueltos.
4. Un trabajo = una rama + Pull Request. Nadie sube directo a `main`.
5. Los videos y el audio **no** están en Git (`.gitignore`): copiarlos a mano a la carpeta del proyecto (`00_INTRO_FINAL.mp4`, `01_MODULO.mp4`, `02_MODULO.mp4`, `03_MODULO.mp4`, `AUDIO_FINAL.mp3`).

## Formato y herramientas
- Al abrir la carpeta en VS Code, aceptá instalar las extensiones recomendadas (**Prettier** ordena el código al guardar, **Live Server** abre el sitio).
- Datos del módulo 3: están en el objeto `DATOS` al principio de `modulo3.js`.
- Cada módulo puede tener sus propios datos del mismo modo.

## Animación (archivos generales)
- `animacion.js` usa **GSAP** (CDN en `index.html`). Anima el marco de cada capítulo (título, bajada, pestañas, leyendas) y el popover de "Fuente". No toca los gráficos de cada módulo.
- Primera entrada a un módulo: la hace `transicion.js` (bolitas). Desde la segunda vez: GSAP.
- `style.css` (final del archivo, "MOVIMIENTO COMPARTIDO"): variables `--ease-out`, `--dur-fast/med/slow`, `--stagger` y la clase opcional `.mov-cascada` (usá `--i` en cada hijo). Usalas en tus módulos en vez de inventar duraciones.
- Regla de oro: animar solo `opacity` y `transform`, con desplazamientos chicos. Nada que cambie el alto o ancho de las tarjetas (no debe aparecer scroll vertical).
- Si GSAP no carga o el sistema pide "reducir movimiento", el sitio funciona igual que antes.
