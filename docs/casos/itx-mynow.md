# ITX MyNow: de un dashboard a un asistente que sabe cuándo interrumpirte

Cliente: Inditex
Fecha: Septiembre de 2023 – febrero de 2024
Categoría: Herramienta interna, asistente
Mi rol: Product designer, a cargo de la conceptualización, desde Redbility
Entregables: Análisis de notificaciones, conceptos, primera versión (MVP), exploración visual

<aside>

**MyNow nació como un dashboard para quienes trabajan con las herramientas internas de Inditex. Al conceptualizarlo, la pregunta pasó a ser otra: qué merece interrumpir a alguien, y cuándo.**

</aside>

## Si todo es urgente, nada lo es

Diseñar una colección, comprar tejido, planificar envíos. En Inditex, cada parte del trabajo tiene su herramienta, y en todas pasan cosas de las que alguien tiene que enterarse: un proveedor que no confirma una fecha, un presupuesto que se desvía, una muestra que acaba de llegar.

MyNow iba a reunir todo eso. La idea original era un dashboard, y lo primero fue preguntarse qué era realmente: ¿un panel, un buscador, un asistente, un sitio para las alertas?

Al analizar las notificaciones que necesitaba cada equipo aparecieron tres problemas:

- **Todo era prioritario.** Sin niveles, un bloqueo en aduanas pesaba lo mismo que un comentario nuevo.
- **El usuario se saturaba.** Sumar más avisos lo empeoraba.
- **Había tipos muy distintos mezclados.** Tareas, desvíos, cambios de estado y sugerencias pedían respuestas diferentes.

Las necesidades llegaban de los equipos y de los usuarios. La product owner las priorizaba según el alcance y la capacidad del equipo de entrega, y me hacía preguntas de definición muy interesantes, de las que obligan a concretar.

## Cuatro formas de entender MyNow

Antes de diseñar pantallas definitivas planteé cuatro conceptos, del más sencillo al más ambicioso, y apunté qué ganaba y qué perdía con cada uno.

![Cuatro conceptos: un dashboard con buscador, un buscador a pantalla completa, una ventana con tareas y alertas, y un aviso del asistente sobre la herramienta](../../material/itx-mynow/01-cuatro-conceptos.jpg)

*Los cuatro conceptos, con datos de maqueta.*

| Concepto | A favor | En contra |
| --- | --- | --- |
| 1. Dashboard con buscador | Todo en un sitio y fácil de abordar | No escala, puede saturar y hay que ir a buscarlo |
| 2. Notificaciones y buscador por separado | Muy simple de usar | Dos piezas aisladas, sin ayuda en contexto |
| 3. Ventana con alertas y buscador | Centraliza y da un producto sólido | Más complejo de construir |
| 4. Asistente que te orienta mientras trabajas | Avisa según el contexto y lo crítico que sea | También más complejo, y necesita aprender del uso |

El primero obligaba a entrar en MyNow para saber qué pasaba. En el cuarto era MyNow quien te encontraba a ti, dentro de la herramienta que ya tenías abierta. **Eso lo hacía más útil y también más peligroso: un asistente que interrumpe mal molesta más que un dashboard que nadie abre.**

## La regla: decidir qué merece interrumpirte

Para que el asistente funcionara hacía falta un criterio. Hice una matriz que cruza el tipo de notificación con su prioridad, y de ahí sale cuándo aparece y cómo.

![Tres niveles de prioridad, baja, media y alta, con ejemplos de cómo un mismo problema va subiendo de nivel](../../material/itx-mynow/02-cuando-interrumpir.jpg)

*Un mismo problema sube de nivel a medida que se acerca. Versión resumida de la matriz original.*

- **Alta.** Aparece en cuanto entra, estés donde estés, y se queda. Si no la atiendes, te lo recuerda.
- **Media.** Solo aparece si estás en el lugar al que afecta, y se oculta a los pocos segundos.
- **Baja.** No interrumpe. Está ahí si preguntas o si llegas a ese contexto.

Lo más útil de la matriz fue ver que **la prioridad cambia con el tiempo**. Que un proveedor tarde dos días en confirmar una fecha puede esperar. Si sigue sin confirmar, la planificación está en riesgo. Cuando ya se ha retrasado, hay que saberlo al momento.

Quedaba un caso incómodo: ¿y si nunca entras en el sitio donde estaba el aviso? Algo de riesgo medio podía acabar siendo grave sin que nadie lo viera. Por eso planteé también un lugar donde encontrarlo todo.

## Preguntar en vez de buscar

La otra mitad de MyNow era el buscador. La idea era admitir preguntas largas, en lenguaje natural. Al bajar a los casos de cada equipo, la cosa cambió:

- **En producto terminado** buscaban con un término y un dato: una camisa, un pedido, un proveedor. Las preguntas complejas eran deseables, pero nadie había buscado nunca así.
- **En diseño** sí aparecían búsquedas compuestas, como los desarrollos con lunares negros.

Así que el buscador tenía que entender una frase sin exigirla. Los resultados se ordenan por afinidad: primero lo que coincide y después lo relacionado.

![Resultados de la búsqueda «dame los pantalones que están en proceso»: seis pantalones y varios enlaces](../../material/itx-mynow/05-busqueda.jpg)

*«Dame los pantalones que están en proceso»: primero las prendas, después los enlaces.*

## La primera versión: sencilla a propósito

La primera versión la decidimos en equipo, con la ayuda de la product owner, que era buenísima. **Buscábamos algo sencillo de implementar y de probar.** Se quedó entre el concepto 3 y el 4: el asistente vive en la cabecera de la herramienta y, al abrirlo, reúne la búsqueda y las tareas.

![La primera versión de MyNow: el asistente saluda y resume lo pendiente; después, un campo para preguntar y columnas con las tareas](../../material/itx-mynow/03-primera-version.jpg)

*La primera versión, con datos de maqueta.*

Para llegar ahí hubo que recortar. En el archivo, los recorridos de los avisos altos, medios y bajos quedaron para después del MVP. Primero había que comprobar lo básico: ver una tarea, ir a donde se resuelve y marcarla como hecha.

## Lo que no funcionaba

Un alto cargo de Inditex revisó la propuesta y señaló tres cosas:

- **No parecía un buscador.** El texto de ayuda no daba a entender que ahí se podía escribir.
- **Faltaba el día tranquilo.** Sin tareas ni avisos, la pantalla se quedaba casi vacía.
- **Le faltaba efecto wow.** Letra pequeña, mucho blanco y elementos que parecían colgando.

El efecto wow fue ganando importancia hasta ser clave en el tramo final. Y de esa revisión salió también una pregunta mejor: **qué necesita la persona en cada momento**. La primera vez que entras en el día, probablemente quieres ver qué ha pasado. A media mañana, lo normal es que vengas a buscar algo. Planteé dos caminos: una sola vista para todo, o una que diera protagonismo a los avisos o a la búsqueda según el momento.

![Dos exploraciones: una con las notificaciones en vertical y otra con tarjetas en horizontal](../../material/itx-mynow/04-exploracion-visual.jpg)

*Dos formas de dar más presencia a los avisos.*

También exploré cómo debía sentirse el asistente: una luz azul que acompaña mientras escribes, se convierte en una cinta al buscar y se aparta para dejar sitio a la respuesta. Un diseñador senior del equipo hizo otra exploración en paralelo.

![Tres pasos: una luz azul junto al buscador, una cinta azul durante la búsqueda y los resultados](../../material/itx-mynow/06-avatar.jpg)

*Una propuesta de avatar: esperar, buscar y responder.*

## Mi rol

1. **Conceptualización.** Los cuatro conceptos y la matriz de notificaciones son míos. Yo era mid en ese momento, y mi jefe me ayudó a empezar a plantearlos.
2. **Criterio de interrupción.** Tipos, prioridades y reglas para decidir cuándo y cómo avisa MyNow.
3. **Búsqueda.** Casos por equipo, tipos de búsqueda y estructura de los resultados.
4. **Exploración visual.** Varias propuestas para la vista principal y el comportamiento del asistente.

## Dónde quedó

Me fui del proyecto sin saber del todo qué conceptualización ganaba. Sí sé hacia dónde querían ir: el color azul y un «avatar» de IA.

La primera versión sí siguió adelante. No tengo datos de uso, así que no puedo decir cuánto ayudó.

## Lo que me llevo

Aprendí a conceptualizar: a ponerme en la piel de usuarios con necesidades muy distintas y a revisar muchas referencias antes de decidir.

Hoy me dejaría fluir mucho más en la experimentación visual de las propuestas.

**Sofi** · Product Designer

Conceptualización: Sofi. Exploración visual: Sofi, con una propuesta de un diseñador senior del equipo.

Proyecto realizado desde Redbility para Inditex.
