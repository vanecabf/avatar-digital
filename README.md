# Avatar digital · Pesadilla IA

Aplicación web para crear vídeos cortos (24 segundos como máximo) en los que un avatar habla con un audio nuevo. No necesita tarjeta gráfica: la parte pesada se hace en [fal.ai](https://fal.ai).

## Qué hay aquí

| Archivo | Qué es | Coste |
|---|---|---|
| `avatar-fal.html` | **Aplicación principal.** Entrevista → borrador con IA → guion validado; imagen + voz → vídeo animado por HeyGen Avatar 6 Turbo, o vídeo base + voz → vídeo con los labios ajustados por LatentSync | Desde una imagen, 0,05 $ por segundo (1,20 $ los 24 s). Desde un vídeo, 0,20 $ |
| `ensayo-foto.html` | Primer prototipo: anima una foto en el navegador, sin IA ni conexión | 0 $ |
| `docs/especificaciones.md` | Idea, especificaciones, costes y plan por sesiones | |

## Cómo probarlo

1. Descarga el repositorio y abre `avatar-fal.html` con Chrome. No hay que instalar nada.
2. Crea una clave en <https://fal.ai/dashboard/keys> con el permiso «API» y asegúrate de tener saldo.
3. Pega la clave en «Crear» si no la cargas de `clave-local.js`.
4. Responde a las preguntas de «El tip» y pulsa «Redactar borrador con IA».
5. Revisa el borrador, cambia lo que no suene a ti y, si pasa de 24 segundos, pulsa «Acortar con IA». Después pulsa «Validar guion». Hasta entonces no se puede grabar la voz ni crear el vídeo.
6. En «Imagen o vídeo de partida», elige de qué partes:
   - **Una imagen:** sube una foto o pega un pantallazo con Ctrl + V. Debe salir una sola persona, de frente y con la cara entera. Si sale algo más, pulsa «Recortar» y arrastra sobre la persona.
   - **Un vídeo:** elige uno de 24 a 40 segundos mirando a cámara, o grábalo ahí mismo. Los que grabes se guardan y podrás elegirlos otro día en «Vídeos ya grabados».
7. Graba o elige la voz. Se usan los primeros 24 segundos. Las que grabes quedan en «Voces ya grabadas», cada una con su guion.
8. Pulsa «Crear vídeo». El botón muestra el precio antes de pagar.

Al terminar, la aplicación añade abajo a la derecha el aviso «Vídeo y audio generado con IA». Tarda lo que dura el vídeo: no cambies de pestaña mientras tanto.

**Para probar el aviso sin gastar saldo:** en «Crear», pulsa «Añadir el aviso a un vídeo» y elige uno que ya tengas. No hace falta la clave y no se envía nada.

Guarda el vídeo el mismo día: se pide a fal.ai que lo borre al cabo de un día. La descarga muestra los MB que lleva; con una conexión lenta puede tardar varios minutos.

## La clave de fal.ai

- **No la escribas en ningún archivo del repositorio.** Quien la tenga puede gastar el saldo.
- La aplicación la pide en pantalla y no la guarda.
- Para no pegarla cada vez, crea junto a `avatar-fal.html` un archivo `clave-local.js` con esta línea y tu clave entre las comillas: `window.FAL_KEY = "";`. Está en `.gitignore`, así que git no lo sube. La página lo lee al abrirse y rellena el campo; si no existe, se pega a mano como antes.
- Si se sube por error, bórrala en el panel de fal.ai y crea otra. Quitarla del archivo no basta, porque queda en el historial.
- Antes de abrir la aplicación a otras personas, la clave tiene que pasar a un servidor.

## Cómo funciona `avatar-fal.html`

Es un solo archivo, sin librerías ni compilación.

1. La voz se convierte en el navegador a WAV mono y se corta a 24 segundos.
2. La imagen o el vídeo, y el audio, se suben al almacenamiento de fal.ai. La imagen se convierte antes a JPG, ya recortada y con 2.048 píxeles de lado como máximo: la parte descartada no se envía.
3. Se encarga el trabajo a [`heygen/avatar-6/turbo/image-to-video`](https://fal.ai/models/heygen/avatar-6/turbo/image-to-video/api) (imagen, a 1080p) o a [`fal-ai/latentsync`](https://fal.ai/models/fal-ai/latentsync/api) (vídeo) y se consulta su estado hasta que termina.
4. Si se corta la conexión, retoma el mismo encargo sin pagar otro.

«Redactar borrador con IA» envía las respuestas a [`openrouter/router`](https://fal.ai/models/openrouter/router/api) de fal.ai, con el modelo `LLM` y las instrucciones de `SISTEMA`. Si el texto pasa de 24 segundos, pide hasta dos veces que lo acorte. Si aun así no cabe, o si lo alargas tú, aparece «Acortar con IA», que recorta el texto que haya en pantalla de la misma forma. El coste real que devuelve fal.ai se suma al gasto de la sesión.

«Unir respuestas sin IA» hace lo mismo con plantillas, gratis y sin conexión (`montar()`). `LETRAS` es la velocidad de lectura con la que se estima la duración.

Cualquier cambio en el guion anula la validación y descarta la voz grabada, para que el audio coincida siempre con el texto aprobado. Las respuestas se guardan en el `localStorage` del navegador.

### Aviso de IA

El texto de `AVISO` se graba dentro de la imagen, así que se conserva al descargar o compartir el vídeo. Lo hace el navegador, gratis: `rotular()` reproduce el vídeo una vez, pinta el texto en cada fotograma y graba el resultado con su sonido. Si la pestaña queda oculta, se para y ofrece repetirlo; mientras tanto se puede guardar el original, sin aviso. El archivo es MP4 (H.264) si el navegador lo permite, y WebM si no.

### Qué guarda fal.ai

| Dato | Cuánto tiempo | Cómo se pide |
| --- | --- | --- |
| Imagen, vídeo base, voz y vídeo creado | 24 horas | Cabeceras con `DAY` |
| Respuestas y guion enviados a la IA | No se guardan en el historial | `X-Fal-Store-IO: 0` |
| Ficha del encargo del vídeo, con enlaces que ya no abren | 90 días | Valor de fal.ai por defecto |

Comprobado el 31 de diciembre de 2026: la imagen, la voz y el vídeo de una prueba real ya no se podían abrir pasadas 24 horas. Esto solo cubre fal.ai: falta comprobar cuánto guarda HeyGen.

### Grabaciones guardadas

Lo que se graba en la aplicación se guarda en el navegador (IndexedDB, base `avatar-grabaciones`). No se sube al repositorio ni a ningún servidor.

- Solo aparecen en el mismo navegador y ordenador. Se pierden si se borran los datos del navegador: «Descargar» guarda una copia como archivo.
- Los archivos que se eligen del ordenador no se guardan, porque ya están ahí.
- Cada voz guarda el guion validado con el que se grabó. Al usarla, ese guion vuelve ya validado y sustituye al que haya en pantalla; «Recuperar el anterior» lo deshace.

Los límites y el precio mostrado están al principio del `<script>`: `MAX`, `MAXV`, `PRICE` y `MODEL` (desde un vídeo), `IMG_PRICE`, por segundo, e `IMG_MODEL` (desde una imagen), `LLM` y `AVISO`. Los precios son fijos en el código; si cambian en fal.ai, hay que actualizarlos.

## Estado

- [x] Prototipo con foto
- [x] Aplicación conectada a fal.ai, probada con respuestas simuladas
- [x] Primera prueba real con una cuenta de fal.ai
- [x] Entrevista, borrador con IA y validación del guion
- [x] Primer borrador real con IA
- [x] Varios beneficios por tip y recorte automático del guion, probados con la IA real (el botón «Acortar con IA», con respuestas simuladas)
- [x] Vídeos y voces grabados que se pueden reutilizar en otra sesión
- [x] Partir de una foto o un pantallazo con HeyGen Avatar 6 Turbo, probado con respuestas simuladas
- [x] Aviso «Vídeo y audio generado con IA» dentro del vídeo, también para vídeos ya creados
- [x] Primera prueba real desde una imagen
- [x] Borrado a las 24 horas en fal.ai, comprobado con esa prueba
- [ ] Texto fuera del historial de fal.ai y progreso de la descarga: hechos, falta la prueba real
- [x] Decidido: se puede partir de una imagen o de un vídeo
- [ ] Voz clonada: escribir el texto y recibir el vídeo
- [ ] Servidor, acceso de usuarios y límites
- [ ] Subtítulos

Usad solo caras y voces propias o con permiso. El `.gitignore` evita subir grabaciones.
