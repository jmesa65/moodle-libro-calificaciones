# De Moodle al libro de calificaciones

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25662433.svg)](https://doi.org/10.5281/zenodo.25662433)

Aplicación web local (un único archivo HTML + JavaScript) que traslada las calificaciones por criterio de evaluación desde una **hoja de cálculo exportada de Moodle (1)** a las pestañas «CE» de tu **libro de calificaciones (2)**, y genera una **nueva hoja de cálculo actualizada (3)** (`.xlsx` u `.ods`). El **archivo original no se modifica**.

## Protección de datos (leer antes de usar)

Los nombres del alumnado y sus calificaciones son **datos personales protegidos**.

- La aplicación procesa los archivos **únicamente en el navegador**: no los envía a ningún servidor.
- Si no existe una copia local de `xlsx.full.min.js`, el navegador descarga solo esa biblioteca desde la CDN de SheetJS; los datos del alumnado no salen del equipo.
- **No subas hojas de cálculo con datos reales a este repositorio**, a foros, al correo ni a servicios en la nube sin autorización.
- Para pruebas, ejemplos o informes de errores, usa solo datos **ficticios o anonimizados**.

## Las tres hojas de cálculo

1. **Hoja exportada de Moodle** (`.xlsx`, `.ods` o `.csv`):
   - Columnas `Nombre` y `Apellido(s)`.
   - Una columna por criterio. La cabecera debe **contener el número del criterio** (1.1, 1.2, 9.3, 10.2, 13.5 …), en cualquier posición de la cabecera. Ejemplo: `Tarea:9.3. Elaborar…` o `Cuestionario: 1.ª EVA. 8.1 Novela…`.
   - Si el código es una serie como `ACM4.2.5.5.`, se toman las dos últimas cifras (`5.5`).
   - Los guiones (-) se convierten en 0.
2. **Libro de calificaciones** (`.xlsx` u `.ods`):
   - Al menos una pestaña cuyo nombre empiece por **«CE»** («CE 1», «CE 2»…).
   - En la columna A, bajo cada cabecera de criterio, el nombre y los apellidos del alumnado, **escritos igual que en Moodle**. Sirven «Nombre Apellidos» y «Apellidos, Nombre»; se ignoran el orden, las tildes, las mayúsculas y la puntuación. Las abreviaturas (`Fco`, `M.`) y las erratas leves se emparejan por aproximación y el informe lo avisa.
   - Cada criterio ocupa un **bloque de 1 a 5 columnas** (combinadas si son varias) cuya cabecera termina en su número (`1.1`, `CE 5.2.`, `C. 10.2.`…). El ancho del bloque se detecta automáticamente.
3. **Libro de calificaciones actualizado** (`.xlsx` u `.ods`):
   - La aplicación genera, por defecto, una hoja de cálculo «libro de calificaciones actualizado».
   - La nota se escribe, por defecto, en el primer hueco libre del bloque. Con la opción «Hueco de nota» puedes seleccionar una columna concreta (de 1 al ancho del bloque, con un máximo de 5); en ese caso, si la celda ya tenía una nota, se sobrescribe y el informe lo avisa.
   - Si el bloque es de **una sola columna**, la nota se escribe siempre en ella y, si ya había datos, se sobrescriben (el informe indica cuántas notas).

## Uso

**Opción A. En línea (GitHub Pages)**
1. Abre la dirección: https://jmesa65.github.io/moodle-libro-calificaciones/
2. Carga la hoja exportada de Moodle y el libro de calificaciones.
3. Elige la pestaña CE, el hueco de nota (0 = automático, o uno concreto), el nombre del archivo de salida y el formato de salida (.ods o .xlsx).
4. Pulsa «Volcar las notas…» y revisa el informe.

**Opción B. Sin conexión a internet**
1. Descarga `index.html` y `xlsx.full.min.js` en la misma carpeta.
2. Abre `index.html` en el navegador y sigue los pasos 2 a 4 anteriores.

## Informe de avisos

- Alumnado que está en el libro, pero no en la hoja de Moodle (probable diferencia de escritura).
- Nombres emparejados por aproximación (por abreviaturas o erratas) y posibles coincidencias que conviene corregir a mano.
- Número de alumnos de Moodle que no pertenecen al libro (se ignoran; útil si exportas todos los grupos a la vez).
- Criterios sin bloque en la pestaña elegida, bloques completos y recuento de notas sobrescritas por criterio.

## Limitaciones

- Los bloques de varias columnas deben estar **combinados**; si no, se interpretan como una sola columna. Una combinación de más de 5 columnas se trata como de 5.
- El número del criterio admite una o dos cifras para la competencia y una para el criterio (`1.1`, `10.2`, `13.5`).
- El emparejamiento aproximado de nombres es prudente: si los nombres de pila difieren (p. ej., «María» y «Nadia»), no se empareja y solo se sugiere la posible coincidencia.
- En el archivo nuevo pueden perderse estilos, sobre todo en `.ods`. Revisa siempre el resultado antes de sustituir el original.

## Licencia

Software libre bajo licencia [GNU AGPL v3](https://www.gnu.org/licenses/agpl-3.0.html), sin garantía.
Incluye o enlaza [SheetJS Community Edition](https://sheetjs.com) (Apache License 2.0).
Autoría: Joaquín Mesa, 2026. Elaborado con IA, nivel 4 del MIAE (Juan José de Haro): el autor ha dirigido, revisado y probado el código. Consulte https://jjdeharo.github.io/miae/v2.1/es/#nivel-4
