# Leesli — Audiolibros

<p align="center"><img src="assets/logo-github.svg" alt="Logo de Leesli para GitHub" width="320"></p>

Aplicación web estática para leer libros y escucharlos. Esta versión se conserva en `index.html` y está preparada para publicarse como sitio estático en **Cloudflare Pages**, conectado a un repositorio de GitHub.

## Ejecutar localmente

Abre `index.html` en un navegador moderno. Para una prueba más parecida al sitio publicado, sirve esta carpeta con cualquier servidor estático local.

## Publicar en Cloudflare Pages desde GitHub

1. Sube esta carpeta a un repositorio de GitHub. No hace falta compilar ni instalar dependencias.
2. En Cloudflare, ve a **Workers & Pages → Create application → Pages → Connect to Git** y autoriza el repositorio.
3. Configura el despliegue:
   - **Production branch:** `main` (o la rama principal que uses).
   - **Build command:** vacío / sin comando.
   - **Build output directory:** `.`
   - **Root directory:** `/` (déjalo vacío si la app está en la raíz del repositorio).
4. Guarda la configuración. Cloudflare publicará el sitio y volverá a desplegarlo automáticamente con cada cambio enviado a la rama principal.

No se necesita Worker, API, `wrangler.toml`, `package.json` ni variables de entorno para servir la aplicación.

## Datos y servicios externos

- La app se entrega desde Cloudflare Pages, pero los libros, el avance, los ajustes y los audios descargados se guardan en el almacenamiento local del navegador (IndexedDB); no se suben a Cloudflare ni se sincronizan entre dispositivos.
- Para ciertas funciones, la app carga librerías, voces/modelos, fuentes o consultas de diccionario desde servicios externos. La primera descarga de una voz puede ser grande y requiere conexión a internet.
- Los archivos de libros que cada persona abre son datos privados locales. No añadas libros personales al repositorio.
- El almacenamiento del navegador depende del dominio. Si más adelante cambias del dominio `*.pages.dev` a un dominio propio, el navegador tratará ese dominio como un sitio distinto y no transferirá automáticamente los datos guardados.

## Estructura

- `index.html` — aplicación y lógica actual.
- `assets/logo-github.svg` — SVG contenedor con el PNG original incrustado sin modificar (conserva exactamente sus píxeles y textura); se usa solo en GitHub, no en la aplicación.
- `_headers` — cabeceras HTTP básicas para Cloudflare Pages.
