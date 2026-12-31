# Avatar digital

Aplicación web que crea vídeos cortos (24 segundos como máximo) de un avatar que habla. La parte pesada se hace en fal.ai y se paga por vídeo.

## Dónde está cada cosa

- `avatar-fal.html`: aplicación principal. Entrevista → borrador con IA → guion validado; vídeo base + voz → vídeo con los labios ajustados por LatentSync.
- `ensayo-foto.html`: primer prototipo. Anima una foto en el navegador, sin IA ni coste.
- `README.md`: uso, funcionamiento y estado. Léelo antes de cambiar la aplicación.
- `docs/especificaciones.md`: alcance de la versión 1, costes, plan por sesiones y decisiones pendientes. Léelo antes de añadir funciones.

## Cómo está hecho

- Cada aplicación es un solo archivo HTML, sin librerías de JavaScript ni compilación. No añadas dependencias, herramientas de compilación ni un servidor sin acordarlo antes.
- Los límites, el precio y el modelo están al principio del `<script>` de `avatar-fal.html`: `MAX`, `MAXV`, `PRICE`, `MODEL` y `LLM` (la IA que redacta).
- No se puede grabar la voz ni crear el vídeo sin un guion validado por una persona. Mantén esa condición.
- Si cambia el precio en fal.ai, actualiza el texto fijo `PRICE` en `avatar-fal.html`.
- La interfaz y la documentación están en español.

## Cómo probarlo

- Abre el archivo HTML en Chrome. No hay que instalar nada ni hay pruebas automáticas.
- Cada vídeo creado con fal.ai cuesta dinero. No lances ninguno sin permiso expreso; para comprobar cambios, simula las respuestas de fal.ai.

## Clave de fal.ai

- No escribas la clave en ningún archivo que git siga. Su único sitio es `clave-local.js`, que `.gitignore` excluye.
- No muestres el contenido de `clave-local.js` ni copies la clave en respuestas, registros o commits.
- Si la clave se sube por error, bórrala en el panel de fal.ai y crea otra: quitarla del archivo no basta, porque queda en el historial.
- Antes de abrir la aplicación a otras personas, la clave tiene que pasar a un servidor.

## Privacidad

- Usa solo caras y voces propias o con permiso.
- Todo lo que se sube a fal.ai y todo vídeo que se crea caduca a las 24 horas (`DAY`). No quites esas cabeceras.
- Las peticiones que llevan texto (respuestas o guion) se envían con `X-Fal-Store-IO: 0`, para que no queden 90 días en el historial de fal.ai.
- No pongas `X-Fal-Store-IO: 0` en la petición del vídeo: fal.ai guardaría el resultado solo una hora y, si se corta la conexión, se perdería un vídeo ya pagado. Esa petición solo lleva enlaces que caducan.
- Si añades un modelo o un proveedor, comprueba qué datos guarda y cuánto tiempo, y actualiza las notas de la aplicación.
- No subas grabaciones de personas al repositorio. `.gitignore` excluye los formatos habituales de vídeo y audio, pero no las fotos.

## Al terminar un cambio

- Actualiza la sección «Estado» de `README.md` si se ha completado algo.
- Anota en `docs/especificaciones.md` las decisiones que se tomen sobre el producto.
