# Avatar digital: idea, especificaciones y plan

Dec 22, 2026 · @Vane

## La idea

Una aplicación web que convierte un guion y una voz en un vídeo corto de un avatar que habla. La usaremos nosotros y también otras personas, sin tarjeta gráfica y sin suscripción: la parte pesada se hace en fal.ai y se paga por vídeo creado.

Los vídeos son **cortos, con voz y de 24 segundos como máximo**.

## El contenido: tips con una historia detrás

Cada vídeo cuenta un tip cotidiano que sirve en casa, en el trabajo o en los dos sitios. Para que suene humano, la aplicación empieza con una entrevista:

1. ¿Cuál es el tip?
2. ¿Te ha pasado alguna vez esto?
3. ¿Qué beneficios tiene: tiempo, errores, estrés, dinero, orden u otro? Se puede elegir más de uno. ¿En qué lo notas?
4. Una anécdota propia o vista en otra persona, sin decir quién es.
5. ¿Dónde sirve?

Con las respuestas, una IA redacta un primer borrador. Una persona lo revisa, lo corrige y lo valida; hasta entonces no se puede grabar la voz ni crear el vídeo. La IA solo puede usar los datos de las respuestas, sin inventar nada. La anécdota es obligatoria.

Si el guion pasa de 24 segundos, no se puede validar: la persona lo recorta a mano o pide a la IA que lo acorte, y puede recuperar el texto anterior.

Cada borrador cuesta normalmente menos de un céntimo: usa Claude Haiku 5.5, a [0,10 $ por millón de tokens de entrada y 0,50 $ de salida](https://openrouter.ai/anthropic/claude-haiku-5.5), a través de fal.ai. También se puede crear el guion sin IA, gratis.

## El caso en números

Cada vídeo de 24 segundos cuesta unos **0,21 $** si partimos de un vídeo nuestro, o **1,36 $** si partimos de una foto. Los dos precios incluyen la voz clonada.

| Vídeos al mes | Desde un vídeo nuestro (LatentSync) | Desde una foto (Kling) |
| --- | --- | --- |
| 1 | 0,21 $ | 1,36 $ |
| 10 | 2,09 $ | 13,58 $ |
| 50 | 10,45 $ | 67,89 $ |
| 200 | 41,80 $ | 271,56 $ |

- **Desde una imagen con HeyGen Avatar 6 Turbo:** 1,20 $ por vídeo de 24 segundos con la voz grabada, seis veces más que desde un vídeo (0,20 $). Se paga por segundo: uno de 12 segundos cuesta 0,60 $.
- **Frente a una suscripción:** el plan Creator de HeyGen cuesta [29 $ al mes](https://www.heygen.com/pricing), se use o no. Con LatentSync gastamos menos hasta unos 138 vídeos al mes; con Kling, solo hasta unos 21.
- **Repeticiones:** cada intento se paga. Si hay que generar un vídeo dos veces, su coste se dobla.
- **Servidor:** el plan gratuito de Cloudflare Workers admite [100.000 peticiones al día](https://developers.cloudflare.com/workers/platform/pricing/), suficiente para empezar sin sumar coste.
- **Impuestos y cambio de moneda:** no están incluidos.

## Especificaciones de la versión 1

**Tiene que hacer**

- Redactar con IA el guion del tip a partir de una entrevista.
- Exigir que una persona valide el guion antes de crear el vídeo.
- Partir de un vídeo corto de la persona o de una foto de frente.
- Si se parte de una imagen, admitir una foto o un pantallazo y poder recortar a la persona.
- Usar una voz grabada en el momento o un archivo de audio.
- Guardar los vídeos y las voces que se graban, para reutilizarlos en otra sesión. Cada voz va unida al guion validado con el que se grabó.
- Llevar siempre, abajo a la derecha y de forma discreta, el aviso «Vídeo y audio generado con IA». También se puede añadir, gratis, a un vídeo ya creado.
- Exportar el vídeo en cuadrado, vertical u horizontal.
- Funcionar en el navegador, sin instalar nada y en cualquier ordenador.
- Ofrecer un ensayo gratis en el dispositivo y un vídeo realista con fal.ai.
- Mostrar el coste antes de crear cada vídeo.

**No hace todavía**

- Leer un guion con nuestra voz clonada.
- Movimiento realista de toda la cara: hoy se deforma la foto, no se genera vídeo con IA.
- Encontrar los ojos y la boca automáticamente.

**Límites que nos ponemos**

- Duración: 24 segundos como máximo por vídeo. Coste: unos 0,21 $ por vídeo desde un vídeo, 1,20 $ desde una imagen, y nada si no se usa.
- La clave de fal.ai se guarda en un servidor, nunca en la página: [quien abra la página podría verla](https://fal.ai/docs/documentation/model-apis/inference/proxy-setup) y gastar nuestro saldo.
- Cada usuario tiene un máximo de vídeos, para que nadie agote el saldo.
- Las grabaciones guardadas se quedan en el navegador de cada persona, que puede descargarlas o borrarlas.
- Avisamos de que las respuestas se envían a fal.ai al redactar con IA, y la cara y la voz al crear el vídeo realista. El ensayo gratis no envía nada.
- fal.ai borra a las 24 horas la imagen, las grabaciones y el vídeo, y no guarda en su historial las respuestas ni el guion. Decidido el 31 de diciembre de 2026.
- Solo se usan caras y voces propias o con permiso.

## Opciones en fal.ai y lo que cuestan

Decidido el 30 de diciembre de 2026: la aplicación permite partir de una imagen, con HeyGen Avatar 6 Turbo, o de un vídeo, con LatentSync.

fal.ai no es un modelo: es un servicio que alquila muchos modelos, y el precio depende de cuál se elija. Lo más barato es grabar una vez un vídeo corto de la persona y cambiarle solo los labios en cada mensaje nuevo.

| Modelo | Parte de | Precio en fal.ai | Vídeo de 24 s |
| --- | --- | --- | --- |
| [LatentSync](https://fal.ai/models/fal-ai/latentsync) | Un vídeo de la persona y un audio | 0,20 $ por vídeo de hasta 40 s | 0,20 $ |
| [HeyGen Avatar 6 Turbo](https://fal.ai/models/heygen/avatar-6/turbo/image-to-video), 1080p | Una foto y un audio | 0,05 $ por segundo | 1,20 $ |
| [Kling AI Avatar v2 Standard](https://fal.ai/models/fal-ai/kling-video/ai-avatar/v2/standard) | Una foto y un audio | 0,0562 $ por segundo | 1,35 $ |
| [VEED Fabric 1.0](https://fal.ai/models/veed/fabric-1.0), 480p | Una foto y un audio | 0,08 $ por segundo | 1,92 $ |
| [Chatterbox Multilingual](https://fal.ai/models/fal-ai/chatterbox/text-to-speech/multilingual) (voz clonada en español) | Un texto y una muestra de voz | 0,025 $ por 1.000 caracteres | 0,01 $ |

Son precios de lista en dólares, consultados en diciembre de 2026. El de la voz supone unos 360 caracteres para 24 segundos. Chatterbox admite [300 caracteres por petición](https://fal.ai/models/fal-ai/chatterbox/text-to-speech/multilingual/api), así que un guion de 24 segundos puede necesitar dos.

Falta comprobar la calidad con nuestra cara y nuestra voz.

## Plan por sesiones

| Sesión | Qué añadimos | Qué podremos ejecutar al acabar |
| --- | --- | --- |
| 1 (hecha) | Foto, voz grabada, labios y exportación, sin coste | Un ensayo del avatar en el navegador |
| 2 | Conexión con fal.ai, coste a la vista y guion con IA a partir de una entrevista | Un vídeo realista con nuestra voz grabada |
| 3 | Voz clonada | Escribir un texto y recibir el vídeo |
| 4 | Acceso de usuarios, límites y aviso de privacidad | Una versión que pueden probar otras personas |
| 5 | Subtítulos | De una idea a un vídeo en una pantalla |

## Lo que falta por decidir

1. ¿Para qué se usará en el día a día? Por ejemplo, vídeos para redes, mensajes a clientes o formación.
2. ¿Quién paga los vídeos de los demás: nosotros con un límite, o cada usuario?
