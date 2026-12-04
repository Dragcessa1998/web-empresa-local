# web-empresa-local

![Horno de Barrio - Un buen día empieza con buen pan](img/banner.webp)

Web de **Horno de Barrio**, una panadería de barrio. Es la práctica de Git y GitHub de Despliegue de aplicaciones web (U2 A1).

![Portada para GitHub de Horno de Barrio](img/github-social-preview.png)

Repositorio: https://github.com/Dragcessa1998/web-empresa-local

## Archivos

- `index.html`: la página (inicio, productos, historia y contacto).
- `style.css`: los estilos, adaptados también al móvil.
- `img/horno-logo.svg`: logo de la cabecera.

Para verla basta con abrir `index.html` en el navegador.

## Pasos que he seguido con Git

1. Creé el repositorio `web-empresa-local` en GitHub y lo cloné:
   `git clone https://github.com/Dragcessa1998/web-empresa-local.git`
2. Primer commit en `main` con este README y lo subí: `git push -u origin main`.
3. Creé la rama de trabajo: `git checkout -b desarrollo`.
4. En `desarrollo` hice dos commits:
   - «Crea la estructura HTML de la web y el logo»
   - «Añade la hoja de estilos y adapta la web al móvil»
5. Volví a `main` y fusioné la rama: `git checkout main` y `git merge --no-ff desarrollo`.
6. Subí las dos ramas: `git push origin main desarrollo`.

Para ver el historial: `git log --oneline --graph --all`.

## Por qué usar Git

Con Git cada cambio queda guardado con su mensaje, así que se puede ver quién cambió qué y volver atrás si algo falla.
Las ramas sirven para trabajar en algo nuevo sin romper `main`, y GitHub permite compartir el proyecto con el equipo.
