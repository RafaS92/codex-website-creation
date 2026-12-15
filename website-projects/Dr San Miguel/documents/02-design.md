# Dr San Miguel | Diseño final de Stitch

## Stitch Fidelity Source Status

`Stitch Fidelity Source Status: SCREEN_LEVEL_READY`

Las dos vistas definitivas de **Dirección B** cuentan con una captura de página completa y un export HTML por tamaño. El sitio corresponde a una sola página de desplazamiento en `/`, con vistas de escritorio y móvil. Las capturas muestran la composición aprobada. El HTML y el sistema de diseño aportan los detalles de estilo e interacción para el handoff.

## Fuentes y alcance

[Proyecto Dr San Miguel en Stitch](https://stitch.withgoogle.com/projects/7045011969647874690)

| Vista | Pantalla de Stitch | Captura | HTML |
| --- | --- | --- | --- |
| Dirección B · Escritorio | `cfd2b4120b10433ca1ed2811df10cd6d` | [Escritorio, 2560 × 8804 px](stitch/screenshots/desktop.jpg) | [HTML de escritorio](stitch/html/desktop.html) |
| Dirección B · Móvil | `27c656ced16b49d6a1015fc5067ceb33` | [Móvil, 780 × 13484 px](stitch/screenshots/mobile.png) | [HTML móvil](stitch/html/mobile.html) |

Las dimensiones de la tabla corresponden a los archivos de imagen. El lienzo identifica las vistas con anchos de referencia de **1280 px** y **390 px**. La instancia de prototipo `c62fecc30d344576aa597be3df924e1c` comparte el HTML de escritorio. Las dos vistas completas de Dirección B son la referencia de este documento.

El [sistema de diseño de Stitch](stitch/design-system.json) conserva los tokens de color, tipografía y espaciado. La [síntesis de Discovery](01-client-discovery-summary.md) y el [brief aprobado](stitch-brief.md) contienen la información del consultorio, el texto validado para la maqueta y el alcance de la cita. Las diferencias que requieren una decisión están al final de este documento.

## Composición de la página

El diseño final ordena la lectura como **Inicio → Sobre el doctor → Servicios → Contacto → Preguntas frecuentes → pie**. Inicio, Sobre el doctor, Servicios y Contacto son los cuatro enlaces visibles en el encabezado y el pie. Preguntas frecuentes es un bloque de la misma página con `#preguntas`.

| Bloque | Escritorio | Móvil |
| --- | --- | --- |
| Encabezado | Barra blanca fija al desplazarse, con logotipo a la izquierda y navegación centrada. El estado inicial subraya Inicio. | Logotipo a la izquierda y botón «Menú» a la derecha. El menú abre un panel lateral izquierdo con fondo atenuado, botón de cierre y cuatro enlaces. |
| Inicio `#inicio` | Tarjeta de texto azul pálido con nombre, titular, texto introductorio y acción debajo de un divisor. Fotografía de gran tamaño en una columna derecha con esquinas redondeadas. | Primero la tarjeta de texto y su acción de ancho completo, luego la fotografía en un marco horizontal. |
| Sobre el doctor `#sobre-el-doctor` | Encabezado de sección y tarjeta en dos columnas con imagen a la izquierda. Nombre, enfoque y «Trayectoria y enfoque» a la derecha. | La fotografía se coloca arriba de los dos bloques de texto dentro de la misma tarjeta. |
| Servicios `#servicios` | Tres tarjetas iguales para cadera, rodilla y hombro. Segunda fila de dos tarjetas para cirugía articular y robótica. Cada tarjeta tiene imagen superior, etiqueta corta, encabezado y descripción. | Cinco tarjetas en una columna, con el mismo orden y proporciones horizontales para las imágenes. |
| Contacto `#contacto` | Dos tarjetas sobre una superficie azul pálido. La tarjeta `#citas` contiene el encabezado de valoración, datos de contacto, foto y acción. La segunda agrupa ubicación, horario y un recuadro de mapa en la maqueta. | Apila primero Citas y luego Ubicación y horario. La acción de la primera tarjeta ocupa el ancho disponible. |
| Preguntas frecuentes `#preguntas` | Tarjeta blanca ancha, con cinco filas y separadores cian. El export presenta la primera pregunta abierta y las otras cuatro plegadas. | Misma jerarquía en una columna. Deja que las preguntas largas ocupen varias líneas. |
| Pie | Franja azul profundo con identidad, enlaces subrayados y datos de contacto en tres columnas. | Bloques apilados de identidad, navegación y datos de contacto, en ese orden. |

## Sistema visual

- **Instrument Sans** en el código de ambos exports y el sistema de diseño. El titular de portada usa 48/56 px en escritorio y 32/38 px en móvil, con peso 700. Los encabezados de sección usan 36/44 px y 28/34 px con peso 600. El cuerpo usa 16/26 px o 18/28 px. Las etiquetas usan 12–15 px. La captura de escritorio muestra una tipografía de sustitución con serifas. Toma la familia declarada y la captura móvil como referencia tipográfica.
- **Color.** Lienzo blanco `#FFFFFF`, superficies frías `#F1FBFD` y `#EBF5F7`, titular y controles primarios `#054A65`, marca y fondo del pie `#2A627E`, acento cian `#99EEFA`, texto `#141D1F`, texto secundario `#41484D` y bordes `#C0C7CD`. El texto de las acciones rellenas se muestra en blanco.
- **Retícula.** Contenedor centrado de hasta 1280 px en el export de escritorio, con 32 px de margen interno, secciones con 64 px de relleno vertical y separaciones de 24–32 px entre tarjetas. El export móvil de referencia usa 16 px de margen interno y 32–40 px de relleno vertical. Lleva ambas estructuras a una página fluida entre tamaños.
- **Componentes.** Tarjetas con borde fino, esquinas de 4–8 px y sombra discreta. Refuerza los cambios de sección con superficies azul pálido y divisores finos. Conserva la jerarquía de enlace, botón relleno y botón delineado de las capturas.

## Imágenes y accesibilidad

- El [logotipo original](assets/IMG_4038.jpg) y la [foto con ROSA](assets/IMG_4040.jpg) están disponibles como archivos locales. La maqueta móvil muestra al médico en quirófano en Inicio, la foto con ROSA en Sobre el doctor y una pieza de marca en el pie. El texto alternativo del export móvil atribuye la portada a la foto con ROSA, por lo que se debe ajustar cuando se fijen las imágenes de cada bloque.
- La captura de escritorio contiene marcadores grises en los espacios de imagen. Usa esa captura para las proporciones y la vista móvil para el contenido visual de los marcos. Las tarjetas de servicio y citas de la vista móvil incluyen imágenes clínicas ilustrativas con referencias remotas en ambos exports. Antes de la implementación, identifica los archivos finales de esos marcos y confirma el uso del retrato de quirófano y la pieza del pie.
- Mantén un foco visible, áreas táctiles de al menos 44 × 44 px y un solo encabezado principal. El panel móvil abre y cierra con sus controles y se cierra al elegir un enlace en el export. El handoff debe incorporar estado accesible, cierre con Escape y devolución del foco, y debe verificar que el encabezado fijo deje visibles los destinos de ancla. Respeta la preferencia de movimiento reducido.

## Diferencias respecto al brief aprobado

| Tema | Dirección B en Stitch | Punto para el handoff |
| --- | --- | --- |
| Estructura y tipografía | Sobre el doctor aparece antes de Servicios en ambas vistas. Las preguntas tienen un bloque propio en la misma página. El sistema visible en móvil usa Instrument Sans. | Documentar estos cambios visuales del diseño final en una página única. |
| Acción principal | «Ver servicios» es la acción de portada. `#citas` existe en ambas vistas, pero el export carece de «Agendar cita» y de enlaces a las anclas de cada articulación. | El brief aprobado prioriza «Agendar cita» → `#citas` y define los accesos a Cadera, Rodilla y Hombro. Resolver la jerarquía y los enlaces antes de implementar. |
| Contacto | Enlaces activos a WhatsApp y Google Maps, teléfono visible y un horario en la maqueta. El mapa dibujado muestra controles de zoom sin lógica en el HTML exportado. | La sede, el horario, el número y el canal de citas están pendientes de confirmación en Discovery. El brief plantea una acción telefónica deshabilitada mientras se validan los datos. Confirmar cualquier ampliación para WhatsApp y Maps. |
| Copy e imágenes | La maqueta amplía el titular, la biografía y las descripciones clínicas. También cambia la foto de portada y añade imágenes de servicio y de citas. | Mantener el texto ya aprobado como referencia de contenido y confirmar con el consultorio los detalles clínicos, credenciales, afirmaciones y fotografías incorporadas. |
| Preguntas frecuentes | El export usa un acordeón con la primera pregunta abierta. Conserva las cinco preguntas y las respuestas pendientes. | El brief describe una lista estática. Confirmar qué interacción debe implementar el handoff. |
