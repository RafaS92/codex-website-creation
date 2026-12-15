# Direction C | Fotografía a gran escala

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

Vincula la atención del médico con su entorno clínico mediante una imagen de portada amplia y cambios de ritmo entre secciones.

### Layout and Composition

En Inicio, comienza con el bloque de nombre, titular y acciones alineado con el contenido y coloca debajo la foto como franja visual amplia, con suficiente altura para conservar al médico y el equipo. En las secciones que siguen, alterna secciones de ancho completo y bloques de texto más estrechos. Usa franjas horizontales consecutivas para los enlaces de articulaciones. En móvil, presenta la foto con un formato cercano al original y reduce el espacio entre franjas.

### Typography

Usa Bricolage Grotesque para titulares y Atkinson Hyperlegible Next para texto y acciones. Mantén un contraste de escala pronunciado entre los títulos de sección y los textos de apoyo.

### Color Application

Mantén el blanco como superficie principal. Usa franjas blanco frío para marcar cambios de sección, bordes azul claro como acento y azul profundo para encabezados y acciones principales. En el pie aplica azul profundo con texto blanco y enlaces subrayados.

### Imagery and Graphics

Da amplitud a la foto de portada conservando sus colores y la visibilidad del equipo y el médico. Si el ancho del contenedor excede el de la foto, integra márgenes laterales de blanco frío para evitar un recorte excesivo. Conserva despejada la imagen y aplica la marca en el encabezado y pie.

### Spacing and Components

Usa secciones espaciadas, botones de bordes redondos y franjas de enlace con divisores horizontales. En Contacto, alinea cada pregunta y su respuesta de maqueta en una fila con dos columnas en escritorio y en un solo flujo en móvil.

### Navigation and Footer

Usa una barra superior blanca con logotipo, navegación espaciada y CTA. Usa una línea inferior para destacar los enlaces de sección en sus estados de interacción. Usa un pie de ancho completo con las columnas alineadas a la misma retícula del contenido.

### Motion and Interaction

Aplica una aparición breve y suave a la foto de portada y cambios de color en los controles. Mantén el contenido visible desde el inicio cuando se solicite reducción de movimiento.

## Complete Page Generation Requirements

Genera dos diseños de página completa para la misma ruta `/`. Usa 1440 px para escritorio y 390 px para móvil. Cada diseño muestra el desplazamiento vertical completo desde el encabezado hasta el pie y contiene Inicio, Servicios, Sobre el doctor y Contacto en ese orden. Representa el menú móvil abierto y cerrado como estados del mismo encabezado. Identifica cada diseño por tamaño.

## Responsive and Accessibility Requirements

Aplica los requisitos del brief en ambas versiones. Comprueba también el ajuste a 320 px en móvil. Verifica contraste, foco visible, navegación por teclado, orden de lectura, tamaño de los controles, reducción de movimiento y visibilidad del médico y del equipo ROSA.

## Final Stitch Self-Check

- Comprueba el recorrido de la página de principio a fin en ambos tamaños y el orden de las cuatro secciones.
- Compara cada texto, acción, destino, estado, activo y rótulo pendiente con el brief compartido.
- Sigue el recorrido desde «Agendar cita» hasta el bloque de citas. Comprueba los enlaces a las articulaciones y el acceso directo al ancla de cirugía robótica.
- Revisa el menú móvil, la visibilidad del encabezado de destino al seguir un enlace interno y la consistencia de componentes entre secciones.
