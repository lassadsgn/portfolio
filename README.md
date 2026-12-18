# Elena Lassa — Portfolio 2027

Versión 50, preparada para GitHub Pages. Web estática, sin instalaciones, compilación ni dependencias de servidor.

## Publicación

1. Descomprime el ZIP.
2. En la raíz de tu repositorio copia `index.html`, las carpetas `proyectos` y `recursos`, y opcionalmente `.nojekyll` y este archivo README. Conserva la estructura de carpetas. No subas el ZIP ni la carpeta contenedora como un único elemento.
3. Si subes los archivos desde github.com, hazlo en dos tandas desde la raíz: primero `index.html` y la carpeta `proyectos`; después la carpeta `recursos` y los demás archivos. Confirma los cambios (Commit changes) en cada tanda.
4. Si todavía no hay una página publicada, abre Settings → Pages. En Build and deployment usa Deploy from a branch, selecciona tu rama de publicación (normalmente main) y / (root); guarda.
5. Cuando termine el despliegue, abre el enlace que muestra Settings → Pages. Si el repositorio ya tiene Pages configurado, conserva la configuración y publica en la rama y carpeta correspondientes.

Para previsualizar, abre index.html en el navegador; si necesitas reproducir el contexto de publicación HTTP, usa un servidor estático local.

Todos los recursos son locales al repositorio, y las rutas son relativas para funcionar también en sitios de proyecto. El archivo CV y los contactos son los incluidos en la versión anterior; al publicar quedarán accesibles al público.

## Qué incluye esta versión
- Fondo de degradado interactivo tipo lámpara de lava: se mueve solo y reacciona al cursor, al dedo y al scroll.
- Textos y elementos con efectos de aparición y desaparición reversibles a lo largo de la navegación.
- Dado 3D con inercia: gira siguiendo el agarre, conserva el impulso al soltarlo, se desliza con fricción y rebota en los bordes.
- Compatibilidad iOS y Android: prefijos -webkit-, sin autodetección de números ni enlaces de iOS, sin menú de pulsación larga sobre el dado.
- Sin desbordes horizontales entre 320 px y 2560 px de ancho.

## Actualización desde versiones anteriores
Si el portfolio anterior ya está publicado con las carpetas proyectos y recursos, basta con reemplazar index.html en la misma ubicación. No borres los otros recursos.

## Estructura
- index.html — toda la web (estilos y scripts incluidos)
- proyectos/ — imágenes, GIF y vídeos de los 7 proyectos
- recursos/ — miniaturas, tipografías, texturas del dado y CV
- .nojekyll — evita que GitHub Pages procese los archivos con Jekyll
