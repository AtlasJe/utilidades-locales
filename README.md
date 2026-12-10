# Utilidades — herramientas locales

Aplicación web en español con convertidor de archivos, calculadora científica y calendario con tareas. Se ejecuta en el navegador; no necesita backend ni compilación.

## Funciones

- **Imágenes:** convierte PNG, JPG/JPEG y WebP; permite ajustar la calidad en formatos con pérdida.
- **CSV → JSON:** usa la primera fila como encabezados y conserva los valores como texto.
- **JSON → CSV:** convierte arreglos de objetos y escapa comillas, comas y saltos de línea.
- **Formato JSON:** valida y ordena un JSON con sangría.
- **Audio/video:** extrae el audio de MP4, MOV, M4V o WebM y convierte archivos de audio compatibles a MP3 estéreo de 192 kb/s o WAV estéreo sin comprimir. Intenta primero decodificar sin reproducir y procesar en memoria; cuando el navegador no admite esa vía o el archivo es largo, conserva el modo compatible en tiempo real. No convierte video a otros formatos de video.
- **Calculadora:** operaciones básicas y porcentajes, además de modo científico con trigonometría e inversas, raíces, logaritmos, potencias, factorial, π/e y selector DEG/RAD.
- **Calendario y tareas:** tareas por día, hora opcional, completar/eliminar y respaldo JSON para exportar o importar.

## Privacidad y almacenamiento

Los archivos se leen y procesan en el navegador; no se transmiten a un servidor. El decodificador de audio del navegador se usa localmente y la copia del codificador `lamejs` está incluida en el proyecto. Las tareas se guardan en el `localStorage` del navegador y origen donde se abre la aplicación: no se sincronizan entre dispositivos y se pierden si se borran los datos del navegador o se cambia de navegador u origen. Exporta un respaldo si necesitas conservarlas.

GitHub Pages sirve los archivos estáticos de la interfaz. No recibe los archivos multimedia ni el contenido de las tareas.

## Ejecutar localmente

No hace falta instalar ni compilar nada. Desde esta carpeta puedes iniciar un servidor estático:

```sh
python3 -m http.server 8000
```

Después visita `http://localhost:8000` en un navegador moderno.

## Compatibilidad y límites

La compatibilidad depende de los códecs disponibles en el navegador y el dispositivo. La conversión rápida de audio requiere que el decodificador del navegador acepte el contenedor y el códec; si no, la aplicación intenta el modo compatible en tiempo real. En archivos largos también puede preferir esa vía para limitar el uso de memoria. Los WAV son PCM estéreo sin comprimir y pueden ocupar bastante espacio; para audio largo conviene MP3. Las conversiones de imágenes dependen de los formatos que admita el navegador; JPG aplana la transparencia sobre fondo blanco. Los CSV usan coma como delimitador.

## Avisos de terceros

El codificador MP3 `lamejs` 1.2.1 está incluido en `vendor/lamejs/` y se carga desde el propio proyecto, sin descargarlo al usar la aplicación. Se distribuye bajo LGPL-3.0; se incluyen el texto completo `COPYING.LESSER` y el aviso `LICENSE`. Código y proyecto upstream: [zhuker/lamejs](https://github.com/zhuker/lamejs). El proyecto LAME solicita reconocer su uso y enlazar a [lame.sourceforge.net](https://lame.sourceforge.net/).
