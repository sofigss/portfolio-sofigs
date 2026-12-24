# ITX Chat: de diseñar un producto web a llevar un chat a web, iOS y Android

Cliente: Inditex
Fecha: Octubre de 2023 – febrero de 2024
Categoría: Herramienta interna, mensajería
Mi rol: Product designer, la única del equipo, desde Redbility
Entregables: Flujos y pantallas de web, iOS y Android, documentación para desarrollo

<aside>

**ITX Chat es la app de mensajería de los empleados y colaboradores de Inditex. Fui la única diseñadora en un equipo técnico de iOS, Android y web, y era la primera vez que diseñaba en nativo.**

</aside>

## Conversaciones de trabajo que se perdían fuera

Inditex tiene un ecosistema interno con muchos productos, y parte de lo que se hablaba con proveedores y otras personas de fuera acababa en servicios de mensajería externos. **ITX Chat se pidió para centralizar esas conversaciones y que no se perdieran**, y también como apoyo para el resto de herramientas internas.

Llegué en octubre de 2023 con el proyecto empezado: estaban el flujo principal de acceso y el envío de algún mensaje. A partir de ahí lo llevé yo.

Venía de producto, pero solo de web y de un único producto. Aquí el mismo chat tenía que funcionar dentro de una herramienta web, en iOS y en Android. Me tocó ponerme las pilas con el diseño nativo y, por primera vez, tratar con stakeholders de primera mano.

### El reto: tres plataformas que no se comportan igual

Un chat parece fácil porque todo el mundo usa uno. Lo difícil estaba en lo que no se ve en una captura:

- **Cada sistema tiene sus gestos.** Lo que en web se resuelve con un clic, en iOS puede interrumpir otro flujo.
- **Los equipos avanzaban a ritmos distintos.** Unos dependían de otros para la parte técnica, y el diseño tenía que contar con esas esperas.
- **Un mensaje puede fallar de muchas formas.** Se queda a medias, no se envía o llega con una imagen que el servidor no devuelve.

## Una conversación puede ser una persona, un grupo o una prenda

ITX Chat tiene salas: conversaciones que nacen de un producto. La funcionalidad venía definida. **Mi trabajo fue convertirla en un flujo que se entendiera a la primera.** Desde la ficha de una camisa se abre una sala sobre esa camisa, que ya trae su nombre y su foto. Quien la crea solo elige con quién hablar.

![Cuatro pasos: la foto de una camisa, la elección de participantes, la confirmación y la sala vacía](../../material/itx-chat/01-de-la-prenda-a-la-sala.jpg)

*De la prenda a la sala: el nombre y la foto ya vienen puestos.*

Crear una sala lleva de una herramienta a otra, y ahí es fácil perderse. Por eso el flujo tiene una pantalla intermedia que explica el primer paso, y desactiva los filtros y el botón de chat nuevo mientras dura. Volver atrás devuelve a la herramienta de origen. Cancelar deja en el chat.

### Nadie recibe un aviso hasta que alguien escribe

Otra regla que venía dada: al crear una sala, los participantes no reciben ninguna notificación. El aviso llega con el primer mensaje. En pantalla había que contar las dos partes, la de quien crea la sala y ve que aún está vacía, y la de quien ha sido añadido y no la encuentra en su lista hasta que alguien escribe.

![La lista de chats de un participante antes y después del primer mensaje de la sala](../../material/itx-chat/02-silencio-hasta-el-primer-mensaje.jpg)

*La lista de un participante, antes y después del primer mensaje.*

La primera vez que se abre la app pasa algo parecido: aparece una pantalla vacía y no la última conversación. Si entrases directamente en un chat, podrías dar por leído un mensaje que no querías abrir todavía.

## La misma tarea, dos respuestas

Busco a María para escribirle, pero ya tengo un chat con ella. ¿Qué pasa al pulsar su nombre?

En **web**, la fila y la casilla son dos zonas distintas. La fila abre la conversación que ya existe y la casilla la añade a un grupo.

En **iOS**, tocar el nombre siempre selecciona. Si saltase a la conversación, cortaría a quien está montando un grupo. Hay que pulsar «Crear», y entonces se abre el chat que ya había.

![La búsqueda de un contacto en web, con casillas, y en iOS, con el contacto ya seleccionado](../../material/itx-chat/03-web-y-ios.jpg)

*Mismo resultado, distinto gesto.*

Con los errores ocurre igual. Un mensaje que no se ha enviado se reintenta en web desde un menú contextual, y en iOS manteniéndolo pulsado. **El estado es el mismo en los dos sitios; cambia la forma de llegar a él.**

![El menú de un mensaje no enviado en web y en iOS, con las opciones de reintentar y eliminar](../../material/itx-chat/04-menus-contextuales.jpg)

*Un mensaje no enviado: las mismas opciones, con el menú de cada sistema.*

Dejé estas diferencias escritas junto a cada pantalla, para que desarrollo supiera qué era intencionado.

## Cuatro equipos técnicos y una persona de diseño

Trataba con el equipo de iOS, el de Android, el de front web, el de back, quien hacía de scrum master y el cliente de Inditex. Unos dependían de otros, así que buena parte de mi trabajo pasaba fuera de Figma: resolver dudas de los equipos técnicos y **negociar soluciones que cupieran en el alcance y en la capacidad que teníamos**.

## Lo que salió mal

No hubo un gran fallo. Hubo muchas disonancias pequeñas entre sistemas, sobre todo en los patrones de navegación y en los menús contextuales. Un cambio que pedían en una plataforma me obligaba a saltar a las otras y revisar si allí también tenía sentido.

Parte de eso era mi propio aprendizaje: estaba conociendo los patrones de cada sistema mientras diseñaba para ellos.

## Una idea para más adelante: escribir en otro idioma

También exploré la traducción dentro de la conversación. Miré cómo lo resolvían varios servicios de mensajería externos, YouTube y Microsoft Translator, y anoté dónde pedían clics de más. De ahí salieron dos propuestas: que el chat tradujera solo lo que recibes, o activar un modo de traducción para leer y también para escribir.

![Una conversación en alemán y la misma con la traducción activada](../../material/itx-chat/05-traduccion.jpg)

*Propuesta: leer en español y contestar en alemán.*

En el archivo quedó marcada como trabajo en curso. Hoy la app ya traduce mensajes, según su ficha de la App Store, aunque eso no significa que saliera de esta propuesta.

## Mi rol

1. **Diseño en solitario.** Continué un proyecto recién empezado: flujos, pantallas y estados de carga, vacío y error en web, iOS y Android.
2. **Traducción entre plataformas.** Qué se mantenía igual y qué debía seguir el patrón de cada sistema.
3. **Documentación para desarrollo.** Cada flujo lleva sus notas: qué lo inicia, qué pasa si falla y cómo se cancela.
4. **Interlocución.** Traté directamente con el cliente y con los equipos técnicos, y busqué soluciones viables para todos.

## Resultados

**ITX Chat es una app real: se publicó el 31 de enero de 2024, unos cuatro meses después de mi llegada, y está en Google Play y en la App Store.** Al terminar, Inditex me felicitó por el trabajo.

Casi tres años después sigue viva. En diciembre de 2026 va por la versión 3.2.1 en iOS y está en 42 idiomas.

Salí en febrero de 2024, así que no llegué a ver cómo la usaban los empleados. Lo que hay hoy es también trabajo de quienes siguieron después.

## Lo que me llevo

Llegué sabiendo diseñar para web y un solo producto. Salí habiendo trabajado en nativo, con patrones que no conocía, y hablando de tú a tú con stakeholders.

[Google Play](https://play.google.com/store/apps/details?id=com.inditex.mobicmcand) · [App Store](https://apps.apple.com/es/app/itx-chat/id6475080412)

**Sofi** · Product Designer

Diseño, desde octubre de 2023: Sofi. Desarrollo: equipos de iOS, Android, front web y back.

Proyecto realizado desde Redbility para Inditex, entre 2023 y 2024.
