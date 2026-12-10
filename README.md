# Utilidades — herramientas locales

Aplicación web en español con convertidor de archivos, calculadora y calendario con tareas. Se ejecuta en el navegador; no necesita backend ni compilación.

## Funciones

- **Imágenes:** convierte PNG, JPG/JPEG y WebP; permite ajustar la calidad en formatos con pérdida.
- **CSV → JSON:** usa la primera fila como encabezados y conserva los valores como texto.
- **JSON → CSV:** convierte arreglos de objetos y escapa comillas, comas y saltos de línea.
- **Formato JSON:** valida y ordena un JSON con sangría.
- **Audio/video:** extrae la pista de audio de MP4, MOV, M4V o WebM, y convierte audio compatible a **MP3 estéreo de 192 kb/s** o **WAV estéreo sin comprimir**. No convierte video a otros formatos de video. El navegador debe poder reproducir el archivo; la conversión ocurre en tiempo real y los WAV largos pueden ocupar bastante espacio.
- **Calculadora:** suma, resta, multiplicación, división, porcentajes y paréntesis; también admite teclado.
- **Calendario y tareas:** tareas por día, hora opcional, completar/eliminar y respaldo JSON para exportar o importar.

## Privacidad y almacenamiento

Los archivos seleccionados se leen y procesan en el navegador; no se transmiten a un servidor. La conversión de audio usa el decodificador multimedia del navegador y la copia local de `lamejs` incluida para codificar MP3. Las tareas se guardan en el `localStorage` del navegador y origen donde se abre la aplicación: no se sincronizan entre dispositivos y se pierden si se borran los datos del navegador o se cambia de navegador u origen. Exporta un respaldo si necesitas conservarlas.

GitHub Pages sirve los archivos estáticos de la interfaz. No recibe los archivos multimedia ni el contenido de las tareas.

## Ejecutar localmente

No hace falta instalar ni compilar nada. Desde esta carpeta puedes iniciar un servidor estático:

```sh
python3 -m http.server 8000
```

Después visita `http://localhost:8000` en un navegador moderno.

## Compatibilidad y límites

La compatibilidad de los formatos de entrada depende de los códecs disponibles en el navegador y del dispositivo. La extracción y codificación de audio se realizan aproximadamente a velocidad de reproducción. Los WAV usan audio PCM estéreo sin comprimir y pueden ser grandes; para archivos largos conviene MP3. Las conversiones de imágenes dependen de los formatos que admita el navegador; JPG aplana la transparencia sobre fondo blanco. Los CSV usan coma como delimitador.

## Avisos de terceros

El codificador MP3 `lamejs` 1.2.1 está incluido en `vendor/lamejs/` y se carga desde el propio proyecto, sin descargarlo al usar la aplicación. Se distribuye bajo LGPL-3.0; se incluyen el texto completo `COPYING.LESSER` y el aviso `LICENSE`. Código y proyecto upstream: [zhuker/lamejs](https://github.com/zhuker/lamejs). El proyecto LAME solicita reconocer su uso y enlazar a [lame.sourceforge.net](https://lame.sourceforge.net/).
