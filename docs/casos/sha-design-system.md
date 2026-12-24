# SHA Design System: de librería de Figma a sistema que la IA sabe usar

Cliente: SHA Wellness
Fecha: Marzo de 2024 – actualidad
Categoría: Hospitality & Wellness
Mi rol: Senior Product Designer en Elastic Heads, responsable única del sistema de diseño
Entregables: Librería de Figma, arquitectura de tokens, documentación, auditoría, automatización con IA, modelo de gobierno

<aside>

**La web de SHA ha cambiado de rumbo varias veces y su sistema de diseño ha aguantado cada giro. Lo llevo yo sola desde marzo de 2024: hoy son 73 componentes y 452 variantes, y me apoyo en la IA para medirlo, limpiarlo y mantenerlo.**

</aside>

## Una clínica de referencia con una librería que no explicaba cómo usarse

Desde 2008, SHA Wellness ha atendido a más de 100.000 pacientes en sus clínicas de España y México. Su web vende programas de salud, estancias y tratamientos en dos destinos, y cada página nueva sale de la misma librería de Figma: SHA | Design System.

La heredé en marzo de 2024 y desde entonces la gobierno yo. Venía de Inditex, con mucho conocimiento reciente sobre sistemas, y me encontré una librería anticuada. Ya había tokens primitivos y semánticos, pero estaban poco optimizados, la nomenclatura no ayudaba y faltaban reglas claras.

Con esa base ordenada, el desorden se fue acumulando en otro sitio, dentro de los componentes: colores puestos a mano, textos sin estilo, capas llamadas «Frame 12». **Y ninguno llevaba una descripción dentro de Figma, que es lo primero que lee quien lo usa y también la IA.**

> **Ninguno de los 68 componentes tenía descripción, y unas 1.380 capas conservaban el nombre que Figma pone por defecto.**
>
> Auditoría del 19 de octubre de 2026

[IMAGEN 1: el mismo componente antes y después, con el panel de capas abierto. «Frame 12» frente a nombres con sentido]

### El reto: cambiar el sistema sin romper lo que ya estaba diseñado

Los cambios estructurales en la librería rompían instancias en los archivos que la usaban, y yo perdía tiempo arreglándolas. La auditoría señaló la causa más probable: Figma conserva los cambios de cada instancia emparejando las capas por nombre y posición. Si las capas no tienen nombre propio, al reestructurar un componente se pueden perder textos, colores e iconos.

Tres usos dependían de resolverlo:

- **Diseño**, que necesita actualizar un componente sin repasar después cada pantalla.
- **Desarrollo**, que trabaja con tallas y necesita que cada estilo se llame igual en desktop y en móvil.
- **La IA**, que solo puede montar una pantalla coherente si el sistema explica para qué sirve cada pieza.

Había una condición más: soy la única persona que lleva el sistema, y lo compagino con el diseño de la web. Revisar a mano cientos de variantes no era realista.

### Los cimientos: ordenar y documentar

Lo primero fue ordenar los tokens y proponer una estructura de documentación que no existía. Cada componente se explica por fragmentos, con las partes que lo forman y su comportamiento responsive.

También cambié la forma de construir algunas piezas. En la modal, el contenido se cambia intercambiando instancias, así que un mismo componente sirve para muchos casos. **Lo planteé mucho antes de que Figma tuviera slots.**

![Una sola modal: el hueco rosa se cambia por cualquier contenido](../../material/sha-design-system/05-modal.jpg)

*Una sola modal: el hueco rosa se cambia por cualquier contenido.*

### La solución: medir primero, limpiar después

En octubre de 2026 di el siguiente paso con una auditoría de solo lectura. Con scripts sobre el archivo de Figma recorrí 25 páginas de componentes, 253 variables y 52 estilos de texto, y ordené los hallazgos por riesgo: primero lo que no podía romper nada y al final los nombres de las capas.

Entre el 21 y el 29 de octubre cerré ese plan:

- **Espaciado:** 2.149 huecos y márgenes internos pasaron a depender del token semántico sin cambiar ni un valor. Después até otros 384 y ajusté 28 de ellos al token más cercano.
- **Color y texto:** los valores puestos a mano se sustituyeron por tokens y estilos de la librería.
- **Documentación:** todos los componentes y los tokens semánticos recibieron una descripción que explica para qué sirven.
- **Obsoletos:** los 11 componentes retirados que aún se podían insertar dejaron de publicarse.

**La limpieza llevó diez días, del 19 al 29 de octubre.**

![Un mismo token de fondo, en modo claro e inverso](../../material/sha-design-system/02-token.jpg)

*Un mismo token de fondo, en modo claro e inverso.*

## Automatización con IA: cómo una persona mantiene un sistema de 452 variantes

Trabajo con Claude conectado a Figma mediante MCP. La IA lee el archivo, mide y ejecuta los cambios repetitivos. Las decisiones de sistema y la publicación son mías.

| Tarea | Qué hace la IA | Qué decido yo |
| --- | --- | --- |
| Auditoría | Recorre la librería y cuenta cada valor suelto | Qué es un error y qué es una excepción |
| Limpieza | Enlaza tokens y estilos, y comprueba que el valor no cambia | La arquitectura de tokens y los casos dudosos |
| Documentación | Redacta una línea por componente y token | El criterio de uso y el texto final |
| Cambios estructurales | Busca dónde se usa cada pieza antes de tocarla | Si se cambia, se crea una v2 o se retira |
| Control semanal | Compara Figma con la referencia que consulta la IA | Qué diferencias se sincronizan |

### Lo que he construido

1. **Una referencia del sistema que la IA puede leer.** Es una versión del DS fuera de Figma, con tokens, reglas de uso y 52 componentes en código con vista previa.
2. **Una skill propia para SHA.** Contiene mis reglas: solo tokens semánticos, tipografías permitidas y contraste. Si falta un componente, la IA lo marca como propuesta nueva y no lo cuela como parte del sistema.
3. **Un control automático cada lunes a las 8:52.** Lleva activo desde el 26 de octubre, solo lee y avisa si Figma y la referencia dejan de coincidir.

![Componentes y tokens de SHA en la versión del sistema que lee la IA](../../material/sha-design-system/06-ia.jpg)

*Componentes y tokens de SHA en la versión del sistema que lee la IA.*

### La prueba: del brief a Figma en 1 h 35 min

El 23 de octubre puse el sistema a prueba con Sleep Reset, una landing ficticia para un retiro de siete noches en SHA México.

1. **08:26.** Brief cerrado.
2. **08:33.** Empieza el wireframe y, después, la versión con el sistema de diseño.
3. **09:21.** Empieza el montaje en Figma, en desktop y móvil, con instancias de la librería.
4. **Hacia las 10:00.** Documento de handoff de 13 secciones, con checklist de QA.

Un trabajo así nos llevaba entre uno y dos días, según nuestra estimación. **Incluso con el cálculo más prudente, fue unas cinco veces más rápido.** Es una sola prueba, con el brief ya definido, y quedaron fuera la versión de tablet y los estados de envío del formulario.

La landing también sirvió para examinar el sistema: destapó seis fallos que no se veían mirando solo la librería y tres componentes que faltaban.

![Sleep Reset: wireframe, versión con el sistema y Figma, el 23 de octubre](../../material/sha-design-system/03-sleep-reset.jpg)

*Sleep Reset: wireframe, versión con el sistema y Figma, el 23 de octubre.*

### Enfoque: la IA ejecuta, el criterio es mío

Dar permiso de escritura a una IA sobre una librería en producción exige límites claros. Estas son las reglas con las que trabajo:

- **Primero se lee y después se escribe.** Ningún cambio masivo empieza sin una medición previa.
- **El valor no se mueve sin avisar.** Si al enlazar un token cambia el resultado, el cambio se revierte o pasa a una lista que reviso yo.
- **Lo estructural va en una v2.** La versión anterior se retira cuando las pantallas ya han migrado.
- **Figma manda.** La referencia para la IA se actualiza desde Figma, nunca al revés.

En diciembre retiré cuatro estilos de título. Antes de borrarlos, la IA revisó las 41 páginas de la librería, encontró ocho usos ocultos y los corrigió. Después volvió a enlazar 189 textos en 18 páginas del archivo de la web. **Es un cambio que toca toda la web y se hizo con cada uso localizado.**

### Lo que salió mal

Una vez cambié el texto del CTA en el componente principal y publiqué. **Se actualizaron todos los CTA de todos los archivos.** En Figma, el texto de un componente llega a cada instancia que no lo haya cambiado a mano, así que un ajuste de segundos acabó en todas las pantallas.

En ese momento no me convenía volver a una versión anterior, así que tocó corregirlos a mano. Fue tedioso, y mientras tanto desarrollo me preguntaba: «Pero ¿por qué aquí pone Book now?».

También he publicado cambios que rompieron instancias ya colocadas, y es lo que peor he llevado de este trabajo. De ahí me quedo con una idea: publicar una librería es tocar a la vez todas las pantallas que la usan. Por eso ahora quiero saber dónde está cada pieza antes de cambiarla.

## Evolución: un sistema a la altura de los pivotajes

En casi tres años la marca ha cambiado de tono más de una vez, y cada cambio ha pasado por la librería: tipografía, colores de fondo y componentes nuevos.

- **El giro científico.** SHA pasó a una imagen mucho más clínica y fría, y el sistema tuvo que acompañarla en tipografía y fondos.
- **La vuelta al lujo cálido.** Ahora la marca regresa a un tono más cercano a la hotelería de lujo. En octubre el sistema trabajaba solo con Graphik; en diciembre los titulares en Glossy ya eran estilos de la librería, en desktop y móvil, junto a fondos en travertino, verde y oliva.
- **Un cambio de criterio en los titulares.** Pasaron de mayúsculas a frase normal y, después, a Title Case en inglés. El último ajuste se aplicó a 104 titulares del archivo de la web.
- **Componentes que hacían falta.** Muchas landings necesitaban piezas que la librería aún no tenía. Las citas de prensa que solicitó SHA y las reseñas de Tripadvisor y Google, por ejemplo, entraron como componentes con sus variantes para poder reutilizarlas en otras páginas.
- **Un catálogo nuevo.** Los programas de salud de 2027, con vistas para España y México, se diseñan con la misma librería.

![La web de SHA en 2023, 2025 y 2026](../../material/sha-design-system/01-etapas.jpg)

*La web de SHA en 2023, 2025 y 2026.*

**Desde la auditoría de octubre, el sistema ha sumado componentes y ha reducido sus estilos de texto de 52 a 36.**

## Mi rol

<aside>

**Un sistema que admite cambios de rumbo sin obligar a rediseñar la web desde cero.**

</aside>

1. **Arquitectura del sistema.** Heredé una librería anticuada y le di nomenclatura, reglas de uso y una forma propia de documentar.
2. **Gobierno en solitario.** Lo llevo desde marzo de 2024: decido qué entra, qué se retira y cuándo se publica.
3. **Automatización con IA.** Diseñé el flujo completo: auditoría, limpieza, skill y control semanal.
4. **Puente con desarrollo.** Mantengo la nomenclatura por tallas y preparo los handoffs.

## Resultados

**Con el sistema de diseño, las nuevas landings de SHA se lanzan tres veces más rápido.**

La librería ha crecido de 68 a 73 componentes desde la auditoría, y aun así tiene muchos menos valores sueltos.

| Indicador | 19 oct 2026 | 24 dic 2026 |
| --- | --- | --- |
| Componentes con descripción | 0 de 68 | 73 de 73 |
| Rellenos de color sin token | 237 | 19 |
| Textos sin un estilo único | unos 670 | 4 |
| Huecos sin token | unos 860 | 1 |
| Capas con nombre por defecto | unas 1.380 | 100 |
| Estilos de texto ligados a variable | 0 de 52 | 36 de 36 |
| Componentes obsoletos publicados | 11 | 0 |

**Hoy, más del 99 % de los colores aplicados en los componentes depende de un token.** Los 19 rellenos que quedan son vectores de dos módulos añadidos después de octubre.

*Medición con scripts de solo lectura sobre la librería de Figma. Los recuentos de la tabla incluyen capas de instancias anidadas, así que muestran la tendencia más que una cifra exacta. El 99 % se calcula solo sobre las capas propias de cada componente.*

## Dónde está hoy

SHA | Design System es la base de los diseños de la nueva web de SHA y sigue cambiando con ella. Ahora estoy simplificando los títulos para que convivan mejor con los titulares en Glossy.

Queda trabajo: 100 capas por nombrar y dos módulos recientes por repasar. La diferencia es que ahora sé cuáles son y puedo volver a medirlo cuando quiera.

![Cinco páginas de SHA con los mismos componentes de la librería destacados](../../material/sha-design-system/04-landings.jpg)

*Cinco páginas de SHA con los mismos componentes de la librería destacados.*

## ¿Hablamos?

Si tu sistema de diseño tiene que crecer sin frenar al equipo, hablemos.

**Sofi** · Senior Product Designer

Diseño y gobierno del sistema: Sofi. Desarrollo: Raúl Fernández.

Proyecto realizado en Elastic Heads para SHA Wellness, desde 2024.
