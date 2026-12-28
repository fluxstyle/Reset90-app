RESET 90 · FLUX — versión web/PWA autocontenida

Archivos:
- index.html: app principal, estilos, lógica, mascota y datos locales.
- manifest.webmanifest: identidad instalable.
- sw.js: caché básica para funcionamiento offline tras la primera visita.

Para actualizar GitHub:
1. En tu repositorio Reset90-app, vuelve a Code.
2. Pulsa Add file > Upload files.
3. Descomprime este ZIP en tu dispositivo y sube index.html, manifest.webmanifest y sw.js (no subas el ZIP como si fuera la app).
4. Commit changes en la rama main.
5. Espera a que GitHub Pages publique y recarga la app.

Datos: se guardan en localStorage del navegador/dispositivo. Exporta un respaldo desde Perfil antes de cambiar de navegador o borrar datos.
Limitación: las notificaciones no son push garantizadas en iOS; para push reales hace falta servidor/servicio y permiso.
