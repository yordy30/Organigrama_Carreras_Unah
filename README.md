# Organigramas UNAH

Organigramas interactivos de las **83 carreras de las 10 facultades** de la Universidad Nacional Autónoma de Honduras (UNAH).

Cada estudiante elige su carrera al ingresar y ve solamente su organigrama: asignaturas por período, flechas de requisitos, clases aprobadas y clases disponibles para cursar. Sin registro: la carrera elegida y las marcas de aprobadas se guardan en el propio navegador de cada visitante.

## Cómo usarlo

Abre `index.html` en tu navegador, o visita la versión publicada con GitHub Pages.

1. Elige tu carrera.
2. Toca una asignatura para ver su cadena completa: lo que necesitas antes y lo que desbloquea.
3. Marca tus aprobadas desde la tarjeta de cada asignatura; las disponibles se recalculan solas.

Cada carrera incluye el botón **«Ver plan de estudios original»**, que abre el PDF oficial de la VOAE.

## Datos

Los planes se extrajeron de los PDF oficiales de la Vicerrectoría de Orientación y Asuntos Estudiantiles (VOAE), enlazados desde la [oferta académica de la UNAH](https://www.unah.edu.hn/oferta-academica), y se verificaron contra las tablas impresas (sumas de UV y requisitos). Están en [`planes/`](planes/), un JSON por carrera, con su índice y las anomalías documentadas en [`planes/INDICE.md`](planes/INDICE.md). Las anomalías de los PDF originales (totales que no cuadran, códigos truncados, requisitos textuales) se documentan sin inventar ni corregir datos en silencio.

Pendientes: carreras de centros regionales no adscritas a una facultad y la orientación en Francés de Lenguas Extranjeras, cuyo PDF no se localizó en dominios de la UNAH.

## Correcciones

Si encuentras un dato distinto al plan oficial de tu carrera, abre un *issue* indicando la carrera, el código de la asignatura y la fuente. Las correcciones se hacen contra el PDF oficial VOAE.

Proyecto estudiantil sin afiliación oficial con la UNAH. La versión oficial de cada plan de estudios se encuentra en la Secretaría General de la universidad.

<!-- despliegue -->
