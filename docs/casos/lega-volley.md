# Lega Volley Femminile: de una web que abría con noticias a una que gira en torno al partido

Cliente: Lega Volley Femminile
Fecha: Junio – octubre de 2026 (en producción desde el 1 de diciembre de 2026)
Categoría: Deporte
Mi rol: Senior Product Designer en Elastic Heads
Entregables: Benchmark, arquitectura de información, wireframes, dirección visual, adaptación del sistema de diseño, pantallas para móvil y escritorio

<aside>

**La liga italiana de voleibol femenino necesitaba una web a la altura de su competición. Guié el trabajo en Figma y diseñé la web junto a una compañera junior, desde el primer benchmark hasta la revisión previa al lanzamiento.**

</aside>

## Una gran liga con los partidos escondidos

La Lega Volley Femminile organiza la Serie A1 y la Serie A2 de voleibol femenino en Italia. Solo la A1 reúne a 14 equipos, y cada jornada deja horarios, resultados por sets, estadísticas y cambios en la tabla.

A finales de junio de 2026 revisamos la web que tenían. La información existía, y en cantidad. Lo que costaba era encontrarla: la home abría con noticias y **no enseñaba ni el próximo partido ni el último resultado**. El calendario vivía en una sección aparte, y cada encuentro empezaba por un número de referencia antes que por los equipos.

![El calendario en móvil: la web anterior y la propuesta de julio de 2026](../../material/lega-volley/01-calendario-antes-y-despues.jpg)

*El mismo calendario en la web anterior y en la propuesta de julio.*

### El reto: servir a quien lo sabe todo y a quien llega de nuevas

La web tenía que funcionar para públicos con poco en común:

- **La afición de siempre**, que quiere su resultado cuanto antes y no perdona un dato mal puesto.
- **Las chicas que juegan en un club**, de entre 14 y 18 años, que siguen a las jugadoras sobre todo en redes y vídeo.
- **Las familias y quien aún no entiende el voleibol**, que necesitan que la competición se explique sola.

Yo estaba más cerca del tercer grupo. Tuve que aprender cómo funciona una liga antes de poder ordenarla.

## Aprender de otras ligas antes de dibujar

Empezamos por mirar cómo lo resuelven otros: la NBA y la WNBA, la UEFA, Fox Sports o Volleyball World. Analicé menú, calendario, clasificación, ficha de partido y pie de página, y busqué lo que se repetía.

Casi todas ponen un marcador arriba, enseñan el calendario por semanas y van **de lo general a lo específico**: primero un resumen y, si quieres más, la sección completa. No hacía falta inventar un patrón nuevo para algo que la gente ya sabe usar.

El 9 de julio presentamos al cliente la propuesta de arquitectura, con menos secciones y los partidos por delante. También planteamos qué debía pasar cuando no hay competición. En pretemporada, un marcador vacío estorba, así que ese espacio podía volverse más editorial.

### Tres caminos para la misma pantalla

Durante julio exploramos tres direcciones visuales sobre las mismas pantallas y con los mismos datos. Así la conversación con el cliente iba de personalidad y no de funciones.

![El calendario en las tres direcciones: American Sports, Editorial Mono y Matchday](../../material/lega-volley/02-tres-direcciones.jpg)

*American Sports, Editorial Mono y Matchday, con el mismo contenido.*

Ganó **American Sports**, la más enérgica: morado profundo, titulares condensados en cursiva y mucha presencia de las jugadoras. Tenía un riesgo claro, que tanta fuerza se comiera los datos.

La marca conservó su logotipo y su rosa. Lo que cambió fue el papel del rosa: antes llenaba parte de la cabecera y ahora señala lo importante, como la sección activa o una etiqueta. El resto del color deja sitio a las fotos.

## Mucho dato, por capas

Esta es la parte de la que más orgullosa estoy. Una liga genera muchísimos números, y todos le importan a alguien. La pregunta en cada pantalla era cuáles enseñar primero.

La clasificación es el ejemplo más claro. **En la home tiene 3 columnas: posición, equipo y puntos. En su página tiene 19**, con victorias, sets, cocientes y los cinco últimos resultados. Quien solo quiere saber cómo va su equipo no tiene que pasar por la tabla grande.

![La clasificación en lvf.sport: tres columnas en la home y diecinueve en su página](../../material/lega-volley/04-de-3-a-19-columnas.jpg)

*La misma clasificación en la home y en su página. Captura del 26 de diciembre de 2026.*

El partido sigue la misma idea. El marcador, los sets y el lugar se quedan siempre arriba. Debajo, unas pestañas separan el resumen, la plantilla, las estadísticas, las alineaciones, el punto a punto y las fotos.

![Cuatro pestañas de la ficha de partido en móvil: resumen, plantilla, punto a punto y fotos](../../material/lega-volley/05-un-partido-por-capas.jpg)

*Un partido, cuatro lecturas. La cabecera no cambia.*

En el punto a punto, cada acción se coloca en el lado del equipo que la gana y lleva una etiqueta corta: ACE, ATK, BLK. Se puede seguir un set entero en vertical, con el pulgar.

### Las estadísticas: primero lo general

La liga quería enseñar muchísimos datos a la vez. Junto con el interlocutor técnico del proyecto, propusimos otra cosa: **una visión general para todo el mundo y el detalle solo para quien lo pida**.

Hoy la página abre con los totales de la competición. Las tablas de equipos y jugadoras enseñan cinco filas, y un botón carga las demás.

### Del wireframe a producción

Diseñamos primero para móvil. Los wireframes fijaron el orden de la información antes de hablar de color, y ese orden se mantiene en la web publicada.

![La ficha de partido en wireframe, en Figma y en la web publicada](../../material/lega-volley/03-del-wireframe-a-produccion.jpg)

*La ficha de partido: wireframe, diseño en Figma y web en producción.*

Para el sistema de diseño partimos de Untitled UI y lo adaptamos a la liga, en vez de dibujar cada botón desde cero. El tiempo se fue a lo que ningún kit trae hecho: tarjetas de partido, marcadores por sets y tablas de voleibol.

## Lo que se complicó: diseñar sin todos los datos

El plan contaba con que diseño y desarrollo trabajaran casi en paralelo. El diseño avanzó a su ritmo, pero a desarrollo le faltaban permisos de las API y contenidos que dependían de otros proveedores. Eso dejó muy poco margen para que el cliente y nosotros revisáramos la web ya construida.

Ajustamos pantallas, como las fichas de jugadora y de club, a los datos que de verdad llegaban.

## Mi rol

Fui la senior product designer del proyecto. La lead llevaba la coordinación con el cliente, y yo guiaba la parte técnica en Figma y producía las pantallas mano a mano con una compañera junior. Otros diseñadores ayudaron en momentos puntuales, por ejemplo en la home.

Yo marcaba prioridades y daba feedback. Ella llevaba a menudo la construcción, aunque también diseñábamos juntas, y su opinión contaba igual que la mía.

1. **Investigación y arquitectura.** Benchmark de ligas, patrones y propuesta de estructura, presentada al cliente.
2. **Dirección visual.** De la exploración de los tres caminos a la dirección que llegó a producción.
3. **Diseño de la web completa.** Móvil y escritorio, con el peso en las pantallas de datos: calendario, partido, clasificación, estadísticas, equipos y jugadoras.
4. **Cierre.** Unificación de componentes, revisión previa al lanzamiento y ajustes pedidos por la liga.

## Resultados

**La web está en producción desde el 1 de diciembre de 2026, con la temporada en marcha.** Los comentarios que nos llegan de la liga son buenos.

La web nueva arrancó en paralelo a la anterior, y la liga recoge opiniones de la afición para las siguientes entregas. Lo cuenta en [su anuncio del lanzamiento](https://lvf.sport/online-il-nuovo-sito-di-lega-volley-femminile-nasce-lvf-sport/).

Todavía no tengo métricas de uso. Lleva menos de un mes publicada, y prefiero esperar a tener datos antes que adornar el caso.

## Lo que me llevo

Entré sin saber cómo se organiza una liga y salí leyendo clasificaciones. También con más oficio en algo que me gusta: coger un montón de datos y decidir qué se ve primero.

[lvf.sport](https://lvf.sport/)

**Sofi** · Senior Product Designer

Diseño y desarrollo: equipo de Elastic Heads.

Proyecto realizado en Elastic Heads para Lega Volley Femminile, en 2026.
