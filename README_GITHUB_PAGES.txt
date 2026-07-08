INSTRUCCIONES GITHUB PAGES

Sube estos archivos y carpeta a la raíz del repositorio:

- index.html
- .nojekyll
- data/alumnos.json

Luego activa GitHub Pages:
Settings > Pages > Deploy from a branch > main / root

Nota:
La consulta por ID usa fetch("data/alumnos.json").
Debe publicarse en GitHub Pages o servidor web para funcionar correctamente.
Si abres index.html directamente con doble clic en tu computadora, algunos navegadores pueden bloquear la carga del JSON.
