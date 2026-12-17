# SportTrack

Aplicación PWA educativa para registrar y analizar evaluaciones físicas.

## Uso local
Abre `index.html` en un navegador moderno. El registro como PWA y el modo sin conexión requieren servir la carpeta mediante HTTPS o localhost.

## Publicación gratuita con GitHub Pages
1. Crea una cuenta gratuita en GitHub.
2. Crea un repositorio público, por ejemplo `sporttrack`.
3. Sube el contenido de esta carpeta a la raíz del repositorio.
4. En Settings > Pages, selecciona Deploy from a branch, rama `main` y carpeta `/ (root)`.
5. Espera a que GitHub Pages publique la URL.
6. Abre esa URL en el móvil y usa "Añadir a pantalla de inicio" (iOS) o "Instalar aplicación" (Android/Chrome).

## Funciones
- Fichas de deportistas por deporte y nivel.
- Tests sugeridos por modalidad.
- Registro de resultados, unidades, fecha y protocolo.
- Evolución y comparación de mediciones repetidas.
- Informe imprimible / guardar como PDF.
- Exportación e importación JSON.
- Almacenamiento local en el navegador.
- PWA con caché básica para uso sin conexión.

## Límites importantes
- Los datos no se sincronizan entre dispositivos: exporta e importa una copia.
- El análisis automático es orientativo y no es diagnóstico médico.
- Los baremos no están incorporados porque deben seleccionarse y validarse según población, edad, sexo cuando proceda, nivel y protocolo.
- Para un uso real con deportistas, minimiza datos personales, informa a los participantes y cumple RGPD/LOPDGDD. No subas datos de deportistas a GitHub.
- La publicación como app nativa en App Store o Google Play no está incluida; la PWA se instala desde el navegador sin pasar por esas tiendas.
