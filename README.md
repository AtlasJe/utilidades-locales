# Utilidades — herramientas locales

Una pequeña aplicación web en español con un convertidor de archivos, calculadora y calendario con tareas. Está construida con HTML, CSS y JavaScript sin dependencias ni servicios externos.

## Funciones

- **Imágenes:** convertir PNG, JPG/JPEG y WebP; ajustar la calidad en formatos con pérdida.
- **CSV → JSON:** interpreta la primera fila como encabezados y conserva los valores como texto.
- **JSON → CSV:** convierte arreglos de objetos y conserva encabezados con comillas, comas o saltos de línea.
- **Formato JSON:** validar y ordenar (con sangría) un JSON.
- **Calculadora:** suma, resta, multiplicación, división, porcentajes y paréntesis; también admite teclado.
- **Calendario y tareas:** tareas por día, horas opcionales, completar/eliminar, y respaldo JSON para exportar/importar.

## Privacidad y almacenamiento

Los archivos se leen y procesan dentro del navegador; no se envían a un servidor. Las tareas se guardan en el `localStorage` del navegador y origen donde se abre la aplicación. No hay sincronización entre dispositivos. Si se borran los datos del navegador o se cambia de navegador/origen, las tareas no estarán disponibles; exporta un respaldo si necesitas conservarlas.

GitHub Pages solo sirve los archivos estáticos de la interfaz. No recibe los archivos seleccionados ni el contenido de las tareas.

## Ejecutar localmente

Puedes abrir `index.html` directamente en un navegador moderno. No se necesita instalar ni compilar nada. También puedes servir la carpeta con un servidor estático, por ejemplo:

```sh
python3 -m http.server 8000
```

Después visita `http://localhost:8000`.

## Compatibilidad

La conversión de imágenes depende de los formatos que admita el navegador. La conversión a JPG aplana las zonas transparentes sobre fondo blanco. Los CSV usan coma como delimitador; las filas con campos entrecomillados y comillas escapadas están contempladas.
