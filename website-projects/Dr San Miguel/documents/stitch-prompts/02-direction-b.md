# Direction B | Retícula de especialidades

## How to Run This Prompt

Pega este documento completo en una conversación o rama propia dentro del proyecto Dr San Miguel en Google Stitch. Adjunta el logotipo original y la foto de portada indicados en el brief. Esta generación corresponde a un solo diseño completo.

## Shared Master Brief

# Dr San Miguel | Brief maestro para Google Stitch

## Proyecto, público y objetivos

Diseña el sitio de **San Miguel | Ortopedia · Cirugía Robótica** y del **Dr. Fernando San Miguel** en español de México. Atiende a personas de San Luis Potosí y alrededores que buscan una valoración por molestias, lesiones o limitación de movimiento en cadera, rodilla u hombro. Considera también a quienes exploran opciones de cirugía articular. La atención de segundas opiniones queda pendiente de confirmar con el consultorio.

Da prioridad a la valoración ortopédica y a **«Agendar cita»**. Usa **«Ver servicios»** como acción secundaria de Inicio. Explica la oferta por articulación y da visibilidad a la cirugía robótica. Utiliza lenguaje directo, frases breves y una presentación profesional y cercana.

## Content and Structure Lock

Conserva exactamente el texto de maqueta, el orden de las secciones, las prioridades, las acciones y sus estados, y los activos indicados. Limita cada exploración al sistema visual. Cualquier cambio de contenido, alcance o función requiere una indicación explícita del usuario. Diseña una sola página en la ruta raíz (`/`) con desplazamiento vertical, un encabezado y un pie. Muestra la página completa en escritorio y móvil.

## Navegación y componentes comunes

Usa el mismo orden en la navegación y el pie. **Inicio** lleva a `#inicio`, **Servicios** a `#servicios`, **Sobre el doctor** a `#sobre-el-doctor` y **Contacto** a `#contacto`. El encabezado incluye el logotipo con enlace a `#inicio` y el CTA principal **«Agendar cita»**. Todas las acciones **«Agendar cita»** llevan a `#citas`, dentro de Contacto. En móvil usa un menú **«Menú»** con el mismo orden y deja el CTA a la vista junto al acceso al menú o en una segunda línea del encabezado. Usa la marca y los tres rótulos de contacto pendientes en el pie, con el mismo orden que en Contacto.

## Texto y orden de las secciones

Las comillas delimitan el texto visible. Los nombres de sección, las indicaciones de composición y las anclas son instrucciones. Respeta el texto suministrado, las preguntas textuales del cuestionario y el texto propuesto para la maqueta en las secciones siguientes. Cada sección conserva su posición dentro del flujo de lectura.

### Inicio `#inicio`

1. **Presentación.** Nombre «Dr. Fernando San Miguel». Título exacto «Ortopedia y cirugía articular de cadera, rodilla y hombro en San Luis Potosí.» Foto `IMG_4040.jpg`. Acciones «Agendar cita» y «Ver servicios», en ese orden. «Ver servicios» lleva a `#servicios`.

### Servicios `#servicios`

1. **Introducción.** Título «Atención ortopédica para cadera, rodilla y hombro». A continuación, grupo «Cadera · Rodilla · Hombro» con los enlaces «Cadera», «Rodilla» y «Hombro» a `#cadera`, `#rodilla` y `#hombro`, respectivamente.
2. **Cadera** (`#cadera`). Título «Valoración de cadera». Texto de maqueta «Consulta por dolor, lesiones o dificultad para mover la cadera.»
3. **Rodilla** (`#rodilla`). Título «Valoración de rodilla». Texto de maqueta «Consulta por dolor, lesiones o dificultad para mover la rodilla.»
4. **Hombro** (`#hombro`). Título «Valoración de hombro». Texto de maqueta «Consulta por dolor, lesiones o dificultad para mover el hombro.»
5. **Oferta quirúrgica.** Título «Cirugía articular». Texto «Artroscopia y prótesis» como denominación de servicio. Reserva el detalle de los procedimientos para la información validada por el consultorio.
6. **Cirugía robótica** (`#cirugia-robotica`). Título «Cirugía robótica». Texto de maqueta «La cirugía robótica forma parte de la práctica de San Miguel.» Reserva el detalle de los procedimientos y de la disponibilidad para la validación del consultorio.
7. **Citas.** Título «Agenda una valoración ortopédica». Acción «Agendar cita».

### Sobre el doctor `#sobre-el-doctor`

1. **Presentación.** Título «Dr. Fernando San Miguel». Texto de maqueta «Atención ortopédica de cadera, rodilla y hombro en San Luis Potosí».
2. **Trayectoria y enfoque.** Título «Trayectoria y enfoque». Texto de maqueta «La práctica se enfoca en la valoración ortopédica y la cirugía articular.» Reserva la biografía, las credenciales y el retrato original para la revisión del consultorio. La frase suministrada «Alta especialidad en cirugía articular» queda reservada hasta confirmar su vigencia.
3. **Citas.** Título «Agenda una valoración ortopédica». Acción «Agendar cita».

### Contacto `#contacto`

1. **Citas** (`#citas`). Título «Agenda una valoración ortopédica». Estado de maqueta «Teléfono de citas por confirmar» y acción «Llamar al consultorio» deshabilitada. Evita asignar un número o destino mientras el consultorio valida el teléfono y la llamada como canal de citas.
2. **Ubicación y horario.** Título «Ubicación y horario». Rótulos «Ubicación por confirmar» y «Horario por confirmar» en ese orden.
3. **Preguntas frecuentes.** Título «Preguntas frecuentes». Presenta las cinco preguntas en una lista estática, cada una acompañada de «Respuesta por confirmar con el consultorio.» como indicación de maqueta. Usa estas preguntas textuales y su orden:

   1. ¿Cómo puedo agendar una cita y dónde está el consultorio?
   2. ¿Qué debo llevar a mi primera consulta?
   3. ¿Qué problemas de cadera, rodilla y hombro atiende el doctor?
   4. ¿En qué casos se considera la cirugía robótica?
   5. ¿Cuál es el costo de la consulta y qué seguros aceptan?

## Funciones y límites de contenido

Las interacciones son navegación por anclas, menú móvil y acción telefónica en el estado indicado. Mantén este alcance en escritorio y móvil. Excluye formularios, WhatsApp, calendarios integrados, mapas embebidos y widgets de redes sociales. Reserva datos de contacto, tarifas, seguros, credenciales y afirmaciones clínicas para la validación del consultorio. Excluye testimonios, certificaciones y cifras sin respaldo, promesas de resultados, comparaciones clínicas y textos legales inventados.

## Activos e identidad visual

- Usa el logotipo original `IMG_4038.jpg` o su copia idéntica `san-miguel-logo.jpg`. Conserva sus proporciones, colores y fondo azul. Texto alternativo «San Miguel | Ortopedia · Cirugía Robótica» cuando el logotipo lleve el nombre accesible del enlace a Inicio.
- Usa `IMG_4040.jpg` como foto de portada. Conserva visibles y reconocibles al médico a la derecha y al equipo ROSA en todos los tamaños. Texto alternativo «Dr. Fernando San Miguel junto al equipo ROSA». Usa los archivos adjuntos como fuente. Si alguno falta, conserva su espacio y nombre de archivo en la maqueta para incorporarlo después.
- Usa `IMG_4039.jpg`, `IMG_4037.PNG` e `IMG_4036.PNG` solo como referencias de color, relación entre fotografía y marca, e inventario visual. Mantén la sección Sobre el doctor con los bloques de texto previstos mientras se consigue el retrato original.
- Mantén blanco `#FFFFFF` como fondo principal, azul profundo `#2A627E` para encabezados y botones principales, azul claro `#99EEFA` como acento y blanco frío `#F3FDFF` para superficies suaves. Emplea tipografías sans serif legibles. Reserva los tratamientos gráficos para variaciones dentro de esta paleta y protege el contraste del texto.

## Accesibilidad y diseño adaptable

Muestra el recorrido completo, del encabezado al pie, en una versión de escritorio y otra de móvil. Conserva el orden de lectura y deja visible el encabezado de destino al seguir cada enlace interno. Usa una jerarquía semántica de encabezados, foco visible, acciones fáciles de tocar y textos alternativos significativos. Mantén el contraste en texto, controles y estados de interacción. Usa señales visibles para distinguir enlaces, selección y disponibilidad. Diseña el menú móvil con nombre y estado accesibles, apertura y cierre operables por teclado y retorno de foco al cerrarse sin elegir destino. Al activar un enlace del menú, ciérralo y lleva al usuario a la sección elegida. Ajusta el contenido a anchos estrechos sin recortes de texto ni desplazamiento horizontal. Respeta la reducción de movimiento.

## Content and Structure Lock

Aplica íntegramente el brief compartido a la página y sus versiones de escritorio y móvil. La variación de este prompt se limita a las decisiones visuales de la sección siguiente.

## Visual Direction

### Design Intent

Haz fácil recorrer las especialidades con una retícula regular y secciones que se puedan escanear de un vistazo.

### Layout and Composition

Usa una retícula modular con dos paneles coordinados para texto y foto en la portada. Presenta los tres enlaces de articulaciones en módulos del mismo tamaño y aplica el mismo sistema de paneles al contenido de Servicios, la trayectoria y los bloques de Contacto. En escritorio, los paneles adyacentes pueden compartir una fila si se mantiene el orden de lectura. En móvil, usa una columna y conserva tamaño táctil y separación entre enlaces.

### Typography

Usa Barlow Semi Condensed para titulares y Source Sans 3 para contenido, botones y navegación. Da a los tres enlaces de articulación el mismo peso y usa una escala moderada para mantener comparables los módulos.

### Color Application

Mantén el lienzo blanco y usa blanco frío dentro de paneles seleccionados. Aplica contornos suaves en azul profundo y acentos de azul claro en los estados de enlace. Mantén el CTA principal en azul profundo.

### Imagery and Graphics

Coloca la misma foto de portada dentro de un panel con esquinas suavemente redondeadas. Ajusta el encuadre dentro del panel para que se reconozcan el doctor y ROSA. Usa bordes y fondos de panel para organizar el contenido.

### Spacing and Components

Usa intervalos regulares, radios medios y paneles con bordes visibles. Mantén los enlaces de servicio como módulos completos con etiquetas explícitas. Presenta las preguntas frecuentes como una lista estática dentro de un panel compartido.

### Navigation and Footer

Enmarca el encabezado y el pie con el mismo sistema de bordes y esquinas de la retícula. Resalta los enlaces de sección en sus estados de interacción con un fondo blanco frío y subrayado. Mantén un acceso compacto al menú móvil y el CTA a la vista.

### Motion and Interaction

Usa transiciones breves de fondo y borde en enlaces y botones. Permite que el menú móvil se despliegue con una transición corta y elimínala si se solicita reducción de movimiento.

## Complete Page Generation Requirements

Genera dos diseños de página completa para la misma ruta `/`. Usa 1440 px para escritorio y 390 px para móvil. Cada diseño muestra el desplazamiento vertical completo desde el encabezado hasta el pie y contiene Inicio, Servicios, Sobre el doctor y Contacto en ese orden. Representa el menú móvil abierto y cerrado como estados del mismo encabezado. Identifica cada diseño por tamaño.

## Responsive and Accessibility Requirements

Aplica los requisitos del brief en ambas versiones. Comprueba también el ajuste a 320 px en móvil. Verifica contraste, foco visible, navegación por teclado, orden de lectura, tamaño de los controles, reducción de movimiento y visibilidad del médico y del equipo ROSA.

## Final Stitch Self-Check

- Comprueba el recorrido de la página de principio a fin en ambos tamaños y el orden de las cuatro secciones.
- Compara cada texto, acción, destino, estado, activo y rótulo pendiente con el brief compartido.
- Sigue el recorrido desde «Agendar cita» hasta el bloque de citas. Comprueba los enlaces a las articulaciones y el acceso directo al ancla de cirugía robótica.
- Revisa el menú móvil, la visibilidad del encabezado de destino al seguir un enlace interno y la consistencia de componentes entre secciones.
