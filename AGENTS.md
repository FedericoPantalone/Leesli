# AGENTS.md

- Leesli es una aplicación web de lectura y audiolibros: importa libros y permite leerlos o escucharlos desde el navegador.
- `index.html` es toda la aplicación: HTML, CSS y JavaScript en varios bloques `<script>` ordenados. No hay `package.json`, dependencias locales ni configuración de build, lint o tests.
- Los bloques `<script>` comparten nombres globales; no los reordenes ni los extraigas sin revisar dependencias y probar la app en navegador. La versión visible se define en `APP_V`.
- GitHub Pages publica `main` desde la raíz en https://federicopantalone.github.io/Leesli/. `_headers` solo aplica a Cloudflare Pages; GitHub Pages lo ignora.
- No existe backend: biblioteca, progreso, ajustes y audios se guardan en IndexedDB del navegador. Solo los audios descargados permiten escucha sin conexión; no asumas sincronización entre dispositivos ni una app-shell offline.
- Algunas funciones cargan recursos externos bajo demanda (CDN, voces/modelos, fuentes y diccionario). No hay lockfile ni instalación de paquetes.
- `assets/logo-github.svg` se usa solo en el README de GitHub y contiene el PNG original incrustado; no lo conectes a la app. La mascota y el favicon de la aplicación están en `index.html` y deben conservarse como en el HTML original salvo petición explícita.
- `README.md` es documentación para usuarios finales. No añadir instrucciones de desarrollo o despliegue allí.
- No añadas libros ni datos personales al repositorio. Para verificar cambios en la app, ábrela en un navegador y comprueba la consola y las funciones afectadas.
