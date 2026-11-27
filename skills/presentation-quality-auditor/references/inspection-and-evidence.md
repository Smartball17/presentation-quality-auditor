# Inspección y evidencia

## Registro mínimo de entrada

Registrar nombre/versión del archivo, formato, número de páginas/slides, orden, representaciones disponibles y criterios obligatorios del encargo. Cuando haya varias versiones, pedir cuál es la vigente si afecta al dictamen. No unir hallazgos de versiones distintas como si describieran el mismo entregable.

Numerar por posición visible o página del documento, desde 1. Para PPTX, seguir el orden de la lista de slides, no asumir que el nombre `slide12.xml` es la diapositiva visible 12. Registrar diapositivas ocultas separadamente. Si el PDF omite ocultas o agrupa páginas, mantener la correspondencia comprobable; no inventarla. Usar título/región como localizador humano y un ID de objeto solo si se inspeccionó realmente.

## Cuatro niveles que no se sustituyen

**Texto extraído:** permite leer contenido, títulos y cifras; no demuestra tamaño percibido, lectura visual, márgenes ni clipping. Su orden puede diferir del orden de lectura.

**Render o captura:** permite ver la representación mostrada; no demuestra semántica de objetos, editabilidad ni fidelidad con otro motor. Registrar si procede del usuario, de PowerPoint u otra aplicación; no inventar el motor a partir de una imagen.

**Objetos/estructura:** permite identificar texto, formas, imágenes, tablas, gráficos y atributos que las herramientas efectivamente expongan. No demuestra que el archivo abre bien o que los objetos son operables en la aplicación destino.

**Aplicación destino:** solo declarar apertura, ausencia de avisos o edición cuando esas operaciones se hayan observado. La presencia de un objeto nativo no equivale a probar su edición interactiva. Una captura de la apertura no prueba todos los demás elementos.

## PPTX

Preferir lectura del archivo/ZIP/XML y metadatos con herramientas existentes cuando sea necesaria, sin escribir el original. No reserializar el PPTX ni ejecutar contenido. Resolver herencias de tema/master/layout solo hasta donde el inspector permita; un atributo ausente no significa que falte una fuente o color.

No inferir que una slide está aplanada porque contiene imágenes: logos y fotografías son normalmente imágenes, y grupos/SmartArt/gráficos requieren interpretación. Si el usuario exige editar texto concreto y se observa que ese texto solo existe en un raster, registrar el incumplimiento estructural observable, con el localizador. Sin estructura accesible, declarar editabilidad no comprobada.

Si una caja geométrica cruza el lienzo, comprobar el efecto visible y la intención antes de llamarlo recorte: fondos sangrados, máscaras y decoraciones pueden salir deliberadamente. No confundir crop intencional de una foto con pérdida accidental de texto.

Distinguir familia declarada, familia heredada, fuentes disponibles en este entorno y fuente usada por el render. Que una fuente no esté instalada localmente no demuestra que falte en el ordenador del destinatario. Un desajuste en un motor alternativo es un riesgo de render, no un defecto confirmado en PowerPoint.

No imponer 16:9 ni convertir pt, px o unidades del archivo sin contexto. Registrar unidades expuestas; usar herramientas para conversiones que sean realmente necesarias. Controles técnicos que la herramienta no exponga se quedan como no comprobados.

## PDF y capturas

Un PDF puede conservar texto seleccionable y vectores sin revelar editabilidad PPTX. Si es raster, OCR permite una lectura aproximada, no recuperar objetos nativos. No evaluar notas, masters, capas ocultas ni datos subyacentes de un gráfico que no están en el PDF.

Revisar páginas renderizadas con el lector disponible; para documentos paginados, inspeccionar lotes pequeños según los límites de la herramienta. No basar una auditoría visual completa en el texto extraído o en una sola miniatura de todas las páginas. Para detalles ilegibles, usar la Skill de imagen pertinente sin ampliar ni segmentar indiscriminadamente.

Una coma, signo negativo o etiqueta ambiguos por OCR requieren confirmación visual. No calcular una contradicción grave con un número de reconocimiento incierto. Con solo capturas parciales, limitar alcance a la región y página realmente aportadas.

## Contrastar fuentes y datos

Si hay datos originales autorizados, contrastar serie, unidad y mensaje con ellos. En su ausencia, revisar lo visible y su coherencia interna, no validar exactitud externa. Distinguir «dato sin fuente aportada» de «dato incorrecto». La necesidad de fuente depende del uso: una hipótesis declarada o ejercicio sintético no debe tratarse como dato de mercado probado.

Si PPTX y PDF discrepan, registrar el desacuerdo y versiones/motores; no elegir silenciosamente cuál es correcto. El encargo determina qué representación será enviada o proyectada. Si esto es material y no consta, pedir esa decisión.
