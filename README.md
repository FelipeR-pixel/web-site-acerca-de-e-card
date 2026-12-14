# E-card | Prototipo e investigación

Jhoan Felipe Rubiano Diaz — ADSO Developer

## Abrir en Visual Studio Code

1. Extraer el ZIP y abrir la carpeta `Ecard-GitHub` en VS Code.
2. Abrir `index.html` en el navegador (o con Live Server si está instalado).
3. Mantener `styles.css` y la carpeta `assets` junto al HTML.

## Archivos

- `index.html`: página principal y visor de Figma.
- `styles.css`: diseño y estilos responsive.
- `assets/`: PDF original y cinco imágenes de las páginas.

## Publicar en GitHub

Crear un repositorio vacío en GitHub. Desde la terminal de VS Code, ubicada dentro de esta carpeta, ejecutar:

```bash
git init
git add .
git commit -m "Entrega E-card"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/TU-REPOSITORIO.git
git push -u origin main
```

Para publicar la web: Settings > Pages > Deploy from a branch > main > / (root) > Save.

El visor de Figma requiere internet y que el archivo permita acceso de lectura a cualquier persona con el enlace. El PDF y sus páginas son archivos locales del repositorio. Revisa los datos personales antes de hacer público el repositorio.
