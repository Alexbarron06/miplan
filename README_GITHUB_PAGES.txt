INSTRUCCIONES PARA GITHUB PAGES

Sube TODO el contenido del ZIP a la raíz del repositorio.

Debe quedar así:

/index.html
/alumnos.json
/data/alumnos.json
/.nojekyll

La página intentará cargar primero:
data/alumnos.json

Si esa ruta da 404, intentará:
alumnos.json

Para validar:
1. Abre tu página principal.
2. Luego prueba estas URLs:

https://TU-USUARIO.github.io/TU-REPOSITORIO/data/alumnos.json
https://TU-USUARIO.github.io/TU-REPOSITORIO/alumnos.json

Al menos una debe abrir y mostrar texto JSON.
