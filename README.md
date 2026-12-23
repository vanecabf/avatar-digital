# Avatar digital · Pesadilla IA

Aplicación web para crear vídeos cortos (24 segundos como máximo) en los que un avatar habla con un audio nuevo. No necesita tarjeta gráfica: la parte pesada se hace en [fal.ai](https://fal.ai).

## Qué hay aquí

| Archivo | Qué es | Coste |
|---|---|---|
| `avatar-fal.html` | **Aplicación principal.** Entrevista → guion del tip; vídeo base + voz → vídeo con los labios ajustados por LatentSync | 0,20 $ por vídeo |
| `ensayo-foto.html` | Primer prototipo: anima una foto en el navegador, sin IA ni conexión | 0 $ |
| `docs/especificaciones.md` | Idea, especificaciones, costes y plan por sesiones | |

## Cómo probarlo

1. Descarga el repositorio y abre `avatar-fal.html` con Chrome. No hay que instalar nada.
2. Crea una clave en <https://fal.ai/dashboard/keys> con el permiso «API» y asegúrate de tener saldo.
3. Responde a las preguntas de «El tip» y pulsa «Crear guion». Cambia lo que no suene a ti.
4. Elige un vídeo de 24 a 40 segundos mirando a cámara, o grábalo ahí mismo.
5. Graba o elige la voz. Se usan los primeros 24 segundos.
6. Pega la clave y pulsa «Crear vídeo por 0,20 $».

Guarda el vídeo el mismo día: se pide a fal.ai que lo borre al cabo de un día.

## La clave de fal.ai

- **No la escribas en ningún archivo del repositorio.** Quien la tenga puede gastar el saldo.
- La aplicación la pide en pantalla y no la guarda.
- Para no pegarla cada vez, crea junto a `avatar-fal.html` un archivo `clave-local.js` con esta línea y tu clave entre las comillas: `window.FAL_KEY = "";`. Está en `.gitignore`, así que git no lo sube. La página lo lee al abrirse y rellena el campo; si no existe, se pega a mano como antes.
- Si se sube por error, bórrala en el panel de fal.ai y crea otra. Quitarla del archivo no basta, porque queda en el historial.
- Antes de abrir la aplicación a otras personas, la clave tiene que pasar a un servidor.

## Cómo funciona `avatar-fal.html`

Es un solo archivo, sin librerías ni compilación.

1. La voz se convierte en el navegador a WAV mono y se corta a 24 segundos.
2. Vídeo y audio se suben al almacenamiento de fal.ai.
3. Se encarga el trabajo a [`fal-ai/latentsync`](https://fal.ai/models/fal-ai/latentsync/api) y se consulta su estado hasta que termina.
4. Si se corta la conexión, retoma el mismo encargo sin pagar otro.

La entrevista («El tip») une las respuestas en un guion con plantillas, dentro del navegador y sin coste. `montar()` contiene los tres órdenes posibles y `LETRAS`, la velocidad de lectura con la que se estima la duración. «Copiar petición para una IA» prepara el texto para pegarlo en cualquier asistente. Las respuestas se guardan en el `localStorage` del navegador.

Los límites y el precio mostrado están al principio del `<script>`: `MAX`, `MAXV`, `PRICE` y `MODEL`. El precio es un texto fijo; si cambia en fal.ai, hay que actualizarlo.

## Estado

- [x] Prototipo con foto
- [x] Aplicación conectada a fal.ai, probada con respuestas simuladas
- [x] Primera prueba real con una cuenta de fal.ai
- [x] Entrevista para crear el guion del tip
- [ ] Decidir si la calidad de LatentSync convence
- [ ] Voz clonada: escribir el texto y recibir el vídeo
- [ ] Servidor, acceso de usuarios y límites
- [ ] Subtítulos y guiones con IA

Usad solo caras y voces propias o con permiso. El `.gitignore` evita subir grabaciones.
