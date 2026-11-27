# Hallazgos y contrato del informe

## Tres ejes independientes

**Severidad:** bloqueante, mayor o menor. Describe impacto en el uso indicado, no certeza ni gusto. Bloqueante: defecto confirmado que impide usar el material o cambia materialmente la decisión pretendida; por ejemplo, revelar una credencial confirmada en una entrega pública. Mayor: perjudica sustancialmente comprensión, coherencia o fiabilidad; puede estar localizado. Menor: mejora localizada sin alterar la lectura esencial. No bloquear todo el deck por un elemento prescindible si puede excluirse de forma explícita antes de su uso.

**Evidencia:** confirmado en el archivo/representación inspeccionados, riesgo inferido, recomendación editorial o no comprobado. En el primer caso indicar el medio concreto: texto, render, estructura o aplicación destino. Una recomendación no adquiere certeza objetiva por ser importante. Un riesgo potencialmente grave puede exigir comprobación, pero no se presenta como defecto confirmado.

**Cobertura:** qué archivo/versión, slides, capas y checks se revisaron. No usar «revisado» como sinónimo de «sin problemas» ni de «correcto». Contar solo comprobaciones realizadas; separar texto, visual, estructura y aplicación. No calcular un porcentaje único de calidad mezclando capas.

## Ficha de hallazgo

Escribir cada incidencia con campos breves:

- **ID y ubicación:** F001; diapositiva/página y título/región u objeto realmente observado.
- **Categoría y severidad:** narrativa, visual, marca, datos o técnico; impacto contextual.
- **Evidencia:** estado, representación, observación concreta y regla/localizador aplicable.
- **Consecuencia:** qué puede entender mal o no poder hacer el destinatario.
- **Corrección propuesta:** acción ejecutable; no inventar el dato o la regla que falta.
- **Comprobación pendiente:** solo si queda una incertidumbre relevante para cerrar el hallazgo.

Si una misma causa afecta varias slides, usar una ficha y enumerar ubicaciones; describir excepciones. Si no se conoce la causa, no agrupar por una causa inventada: agrupar el síntoma observado y etiquetarlo.

## Reglas de dictamen

**No listo:** existe un bloqueante confirmado o un problema mayor que compromete el objetivo esencial. Indicar qué corrección/comprobación debe hacerse antes del envío. Si la revisión es parcial, mantener esa advertencia: un defecto confirmado puede justificar no listo sin haber revisado todo.

**Evidencia insuficiente:** no hay ya un defecto confirmado suficiente para el dictamen anterior y falta una comprobación crítica exigida por el encargo. Ejemplo: se pide aprobar un PPTX totalmente editable, pero solo se aporta un PDF. Se puede emitir una revisión visual parcial; no aprobar la exigencia de editabilidad.

**Listo con reservas:** el uso indicado sigue siendo viable, pero hay problemas no bloqueantes o verificaciones no críticas pendientes. Nombrar las reservas y cómo cerrarlas; no esconder un bloqueante bajo esta etiqueta.

**Listo según el alcance revisado:** se completaron los checks comprometidos y no se observaron incidencias que requieran corrección para ese uso. No equivale a certificación universal ni a validar hechos externos fuera del encargo. Una evaluación sobre una muestra se refiere solo a esa muestra, nunca a todo el deck.

Resolver en ese orden. No usar números de severidad como algoritmo universal de aprobación. No exigir una cuota de críticas ni penalizar automáticamente por no haber guidelines o fuente de datos externa si no eran requisitos.

## Estructura de `presentation-quality-audit.md`

1. **Dictamen contextual.** Resultado en una frase, motivo principal y uso al que se refiere. Señalar cobertura parcial en la misma frase cuando corresponda.
2. **Alcance y evidencia disponible.** Nombre/versión, formato, propósito/supuesto, representaciones, manual/datos usados, slides cubiertas/excluidas y comprobaciones no realizadas. Expresar cuentas separadas por capa, sin porcentajes calculados mentalmente.
3. **Correcciones prioritarias.** Referir los IDs de los hallazgos que deben resolverse primero. No copiar todas las fichas ni añadir una hoja de ruta extensa.
4. **Hallazgos por diapositiva o causa compartida.** Usar las fichas anteriores, en prioridad y con localizadores.
5. **Índice de cobertura.** Para cada slide del alcance, indicar categorías revisadas y hallazgos/pendientes; se pueden agrupar rangos consecutivos solo si comparten exactamente el estado. «Sin incidencias observadas en los checks realizados» no significa aprobado en capas omitidas. No llenar cada slide con elogios o consejos de relleno.
6. **Fortalezas que conviene conservar.** Solo aspectos concretos realmente observados que evitarían empeorar la presentación al corregirla.
7. **Pendientes y siguiente acción mínima.** Distinguir corregir, confirmar con propietario, aportar una fuente o comprobar en destino. No crear tareas, enviar, editar ni publicar por defecto.

Si el usuario pide solo una revisión acotada, abreviar a dictamen, hallazgos y alcance sin omitir incertidumbres materiales. Si pide recomendaciones redactadas, dar propuestas localizadas sin modificar el archivo y conservar cifras/contenido que no se hayan confirmado.

## Ejemplo de ficha, no resultado de un test

**F001 — D6, tabla de precios / nota inferior. Datos; mayor.** Confirmado en el PDF aportado: cabecera «EUR» y nota «Amounts in USD». No hay fuente de conversión adjunta. La misma tabla ofrece unidades incompatibles sin aclaración y puede alterar la interpretación del importe. Propuesta: confirmar con el propietario la moneda válida y unificar cabecera/nota; no convertir importes ni escoger una moneda por intuición. Verificación pendiente: moneda de origen.

**F002 — D8, párrafo final. Técnico/visual; riesgo inferido.** Se observa una línea cortada en el render local; no se comprobó la apertura en PowerPoint y el entorno sustituyó una fuente. Propuesta: comprobar la versión destino con la fuente prevista antes de tocar el original. No presentarlo como recorte confirmado de PowerPoint.
