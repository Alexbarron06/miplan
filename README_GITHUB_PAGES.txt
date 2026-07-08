INSTRUCCIONES GITHUB PAGES

Sube TODO el contenido del ZIP a la raíz del repositorio.

Debe quedar así:

/index.html
/alumnos.json
/data/alumnos.json
/.nojekyll

Cambios incluidos:
- Botón "Limpiar resultados" corregido.
- Limpia consulta, semáforo, filtros, materia seleccionada, líneas y resaltados.
- Al consultar con Enter también limpia selecciones previas antes de cargar el nuevo ID.
- El mapa queda en semáforo por ID:
  Verde = aprobada
  Amarillo = pendiente
  Rojo = reprobada
  Gris = cursando

Validación:
1. Abre la página publicada.
2. Espera a que aparezca "Base cargada..."
3. Ingresa un ID, por ejemplo 22627, y presiona Enter o Consultar.
4. Presiona Limpiar resultados y verifica que el mapa regrese limpio.
