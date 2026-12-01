# Makiicamii, tatuajes

Portafolio de Makiicamii, tatuadora en Viña del Mar, Chile.

## Qué trae
- Portada con tres fotografías completas de @makiicamii. Las fotos de esas publicaciones enlazan al original desde el visor.
- Galería con filtros por estilo y visor de fotos en grande.
- Sobre mí y cómo trabaja.
- Consentimiento informado en `consentimiento.html`, accesible desde el menú y el proceso. Se incorporó la versión del [repositorio de consentimiento](https://github.com/IsaiasOrtizC/Consentimiento-MAKI-) con un enlace para volver al portafolio. Si cambias el original, actualiza también la copia del portafolio.

## Agregar fotos
1. Copia la foto a la carpeta `images`.
2. Abre `index.html`, busca `WORKS` (cerca del final) y agrega una línea:
   `{title:'Nombre de la pieza',style:'blackwork',image:'images/mi-foto.jpg',alt:'Descripción de la foto'},`
   Los estilos disponibles son `blackwork`, `negro-gris`, `botanica`, `tribal` y `lettering`. Para enlazar una pieza con su publicación de Instagram, añade el campo `post` con la URL.

## Publicar con GitHub Pages
Sube `index.html`, `consentimiento.html`, `estudio.css` y las carpetas `images` y `fonts` a la raíz del repositorio. En **Settings, Pages**, elige la rama `main` y la carpeta `/ (root)`.

El motivo decorativo de los márgenes y el separador es [Black Tribal Ornamental Divider, de OpenClipart](https://freesvg.org/black-tribal-ornamental-divider), publicado bajo CC0.
