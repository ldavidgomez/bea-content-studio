# Bea Magic Trips — Requisitos de producción audiovisual asistida por IA

**Versión:** 0.1 · **Fecha:** 2 de diciembre de 2026  
**Estado:** consolidación para revisión.  
**Alcance del documento:** requisitos y criterios de aceptación; no prescribe arquitectura, modelos ni tecnologías de implementación.

## 1. Objetivo y alcance

Reducir el esfuerzo de producción de publicaciones para TikTok e Instagram. La hipótesis editorial es publicar tres contenidos diarios: uno tradicional con Bea hablando a cámara y dos automatizados sin necesidad de grabar a la presentadora. La frecuencia es un objetivo operativo, no una garantía de crecimiento de seguidores.

La prioridad es obtener una PoC utilizable rápidamente y ampliar capacidades según resultados reales. La producción manual existente queda independiente y sin cambios. La IA local será el medio principal de producción; Codex y Claude podrán utilizarse puntualmente para tareas complejas, acotadas, como preparar instrucciones audiovisuales detalladas. No se presupone que los modelos locales tengan suficiente criterio creativo.

**Clasificación:** P0 = alcance funcional inicial; P1 = evolución; EXP = experimento no bloqueante. La secuencia concreta de entregas P0 queda pendiente de planificación para evitar que una PoC demasiado amplia retrase la primera prueba.

## 2. Entradas y operación

| ID | Requisito | Prioridad |
|---|---|---|
| RF-01 | Partir de un guion proporcionado y previamente aprobado. Respetar su contenido, orden e instrucciones explícitas; no modificar información editorial sin autorización. | P0 |
| RF-02 | Recibir imágenes, vídeos, gráficos y, opcionalmente, MP3 y locución proporcionados por el usuario. | P0 |
| RF-03 | Permitir asignar explícitamente archivos a escenas o slides. | P0 |
| RF-04 | Seleccionar recursos automáticamente cuando no exista asignación explícita, mediante análisis de contenido; evolucionar hacia un modelo mixto. | P1 |
| RF-05 | Operar inicialmente mediante CLI, con preparación de entradas por el usuario. | P0 |
| RF-06 | Probar búsquedas acotadas de recursos genéricos en bancos de imágenes/vídeos, verificando derechos de uso y pertinencia; no depender de ellas. | EXP |
| RF-07 | Automatizar la preparación de recursos o proporcionar una interfaz gráfica/conversacional para Bea. | P1 |

El guion podrá indicar formato, duración, hook, planos o slides, textos exactos, narración, CTA, recursos y restricciones. Si el guion es ambiguo o faltan recursos imprescindibles, el sistema deberá informar del problema en lugar de inventar contenido. Esta última formulación concreta es un criterio propuesto para revisión.

## 3. Autonomía creativa

- **Opción A — Ejecutor:** el modelo local ejecuta instrucciones detalladas de montaje, transiciones, ritmo, composición y textos. Es la alternativa preferida cuando el criterio creativo local no resulte suficiente.
- **Opción B — Editor:** experimentar con el modelo local decidiendo aspectos audiovisuales sin alterar el contenido editorial. Mantener esta modalidad si demuestra calidad y fiabilidad suficientes; en caso contrario, utilizar A.
- Codex o Claude podrán ayudar puntualmente a elaborar instrucciones audiovisuales detalladas, sin convertirlos en una dependencia extensa de la producción diaria.
- La elección podrá variar por formato. No se contempla que la IA reescriba libremente el guion aprobado.

## 4. Formatos y entregables

| ID | Formato | Prioridad |
|---|---|---|
| RF-08 | Clips cortos sin cara ni locución: POV, lifestyle, humor, trends, fotografías y vídeos con textos y música opcional. | P0 |
| RF-09 | Carruseles informativos y comparativos, incluyendo portada, slides de contenido y CTA cuando estén indicados. | P0 |
| RF-10 | Montajes de imágenes y fragmentos de vídeo. | P0 |
| RF-11 | Voz en off con B-roll y sincronización audiovisual. | P1 |
| RF-12 | Infografías y mapas animados; ampliar variedad de composiciones. | P1 / deseable |
| RF-13 | Vídeo MP4 vertical 1080 × 1920 (9:16) reutilizable para TikTok y Reels. | P0 |
| RF-14 | Carrusel de imágenes independientes PNG o JPG, 1080 × 1350 (4:5), reutilizable para ambas plataformas. Validar la experiencia real en TikTok. | P0 |

No se exige generar versiones independientes para cada red si un formato común cumple los requisitos. Quedan fuera de la PoC la generación de descripciones, hashtags, metadatos de publicación, gestión del calendario y publicación automática. Los hooks, títulos visuales, portadas y CTA incluidos en el guion sí forman parte del contenido. La publicación será manual.

### Casos de referencia

Fuente: `Ejemplo_Videos.md`, aportado durante la toma de requisitos. Son escenarios deseables, no siete entregas obligatorias para la primera iteración.

| Caso | Formato | Duración / extensión |
|---|---|---|
| De organizar viajes para tu familia a ser agente | POV / lifestyle | 10 s |
| Organizar un viaje por tu cuenta vs. con un agente | Trend / humor | 7–10 s |
| Qué necesito saber de ti para organizar tu viaje | Voz en off + B-roll | 25–30 s |
| Cuatro objetos que pueden prohibirte llevar en un crucero | Carrusel informativo | 6 slides |
| Medidas del equipaje de mano en ocho aerolíneas | Carrusel comparativo | 5 slides |
| Solo iba a mirar un crucero | Trend sin cara | 7–10 s |
| Trabajar desde casa organizando viajes | POV sin cara | 8–10 s |

El carrusel de equipaje incluye dos infografías aprobadas que deben reproducirse sin texto adicional. Los datos turísticos del guion son entradas editoriales, no hechos verificados por este documento.

## 5. Edición audiovisual

| ID | Capacidad | Prioridad |
|---|---|---|
| RF-15 | Recortar fragmentos de vídeo mediante inicio y fin; no limitarse a reproducir el archivo completo como fondo. | P0 |
| RF-16 | Reencuadrar vídeo horizontal a vertical y ajustar imágenes sin deformarlas. | P0 |
| RF-17 | Zoom, desplazamiento y ajuste de velocidad de reproducción. | P0 |
| RF-18 | Detectar cambios de escena y seleccionar fragmentos relevantes automáticamente. | P1 |
| RF-19 | Detectar y descartar fragmentos de baja calidad. | P1 |
| RF-20 | Eliminar fondos y animar fotografías mediante generación de IA. | EXP |

Preservar originales y fidelidad visual de destinos, monumentos, instalaciones y mapas. No inventar capturas, atracciones ni información. Generación de imágenes y clips nuevos fuera del alcance inicial.

## 6. Textos y elementos gráficos

P0:

- Insertar textos en momentos concretos o slides concretas; permitir varios elementos simultáneos con estilos independientes.
- Control de posición, alineación, tamaño, tipografía, colores, fondos, bordes y sombras.
- Animaciones de entrada y salida; ajuste del texto al espacio disponible.
- Hooks, etiquetas, CTA, palabras resaltadas, iconos, flechas y formas geométricas.
- Legibilidad móvil, márgenes de seguridad de ambas plataformas, ausencia de cortes y desbordamientos.
- Respetar literalmente los textos indicados; distinguir narración de texto en pantalla; no añadir texto a recursos aprobados cuando se indique su uso directo.

P1: animación palabra por palabra, subtítulos automáticos desde audio, sincronización con locución y posicionamiento inteligente que evite ocultar información visual relevante.

## 7. Transiciones y efectos

P0: corte directo, fundidos de entrada/salida y cruzados, deslizamientos, transición de zoom, superposición de imágenes sobre vídeo, composición de varias imágenes, pantalla dividida y ajuste de duración e intensidad. Permitir combinar efectos dentro de una escena.

P1: transiciones sincronizadas con música y efectos cinematográficos avanzados. EXP: seguimiento de objetos.

Evitar efectos excesivos; mantener legibilidad durante las transiciones y variedad sin perder coherencia.

## 8. Identidad visual

- Mantener la identidad vigente de Bea Magic Trips: azul marino, fucsia y blanco, tipografía legible y elementos corporativos aprobados.
- Empezar con pocas plantillas reutilizables; evolucionar hacia plantillas flexibles con variedad en composición, animación y transiciones.
- Respetar los recursos gráficos aprobados, sin alterarlos innecesariamente ni recrear logotipos mediante IA.
- Aplicar los criterios corporativos de marca cuando correspondan: banda blanca redondeada, icono Instagram rosa, `@beamagictrips` en azul marino, separador rosa, icono web rosa y `bea-offers.vercel.app` en azul marino. No duplicar el pie si ya está integrado en una imagen que debe permanecer intacta.
- Las especificaciones exactas de tipografía, dimensiones y márgenes por plantilla quedan pendientes de concreción.

## 9. Audio y privacidad

| ID | Requisito | Prioridad |
|---|---|---|
| RF-21 | Exportar sin música para incorporarla manualmente en TikTok o Instagram. | P0 |
| RF-22 | Incorporar MP3 proporcionado, ajustar volumen y aplicar fundidos. | P0 |
| RF-23 | Usar locución original proporcionada cuando sea necesario. | Disponible / P1 para integración sincronizada |
| RF-24 | Evaluar voz sintética local genérica únicamente si resulta natural y adecuada para publicación. | EXP |
| RF-25 | Evaluar clonación local de la voz de Bea con su consentimiento y suficiente naturalidad. | EXP, altamente deseable |

No se buscará ni generará música automáticamente en el alcance inicial. El usuario podrá añadir audios de tendencia desde la plataforma; la sincronización avanzada con música es deseable, no obligatoria.

**RNF-PRIV-01 — Restricción no negociable:** las muestras originales de voz de Bea nunca saldrán del entorno local. Entrenamiento, adaptación e inferencia de clonación serán locales. Los perfiles, embeddings, modelos personalizados y demás representaciones derivadas de su voz deberán permanecer localmente. No podrán enviarse a Codex, Claude, servicios externos, Google Drive, repositorios ni carpetas sincronizadas. No incluir material de voz sensible en registros que se exporten. Los resultados finales aprobados para publicación se distinguen de las muestras y perfiles privados; queda pendiente acordar expresamente el tratamiento de locuciones clonadas antes de exportarlas o publicarlas.

## 10. Revisión y correcciones

| ID | Requisito | Prioridad |
|---|---|---|
| RF-26 | Previsualizar y revisar el resultado antes de aprobarlo. | P0 |
| RF-27 | Corregir mediante lenguaje natural elementos concretos: tamaño/posición de textos, imágenes, colores, volumen, transición, duración u orden de escenas. | P0 incremental |
| RF-28 | Preservar elementos no afectados por la corrección. | P0 |
| RF-29 | Regenerar completamente una publicación y recuperar versiones anteriores dentro de la política de conservación. | P0 |
| RF-30 | Correcciones subjetivas como «más dinámico» o «más profesional». | EXP |

La edición manual avanzada queda fuera del alcance inicial. La aprobación estética y editorial es humana. La generación de una versión no equivale a aprobación.

## 11. Validación automática y errores

| ID | Validación | Prioridad |
|---|---|---|
| VAL-01 | Existencia y correcta referencia de todos los archivos utilizados. | P0 |
| VAL-02 | Formato, dimensiones y duración conformes a la salida y al guion. | P0 |
| VAL-03 | Presencia de todos los textos obligatorios. | P0 |
| VAL-04 | Ausencia de cortes/desbordamientos de texto y respeto de márgenes de seguridad. | P0 |
| VAL-05 | Ausencia de escenas vacías involuntarias. | P0 |
| VAL-06 | Presencia de música cuando se solicite. | P0 |
| VAL-07 | Preservación de recursos originales. | P0 |
| VAL-08 | Detección de solapamientos visuales no deseados. | P1 |
| VAL-09 | Correspondencia semántica entre recursos y guion. | P1 |
| VAL-10 | Evaluación estética automatizada. | EXP |

Errores técnicos: bloquear entrega como resultado válido e intentar corrección automática. Advertencias: permitir revisión informando del problema. Calidad estética: decisión humana. La declaración de éxito del LLM no constituye evidencia de validación. La PoC deberá distinguir comprobaciones ejecutadas, fallidas y no realizadas.

## 12. Criterios de éxito y requisitos no funcionales

| ID | Indicador | Objetivo acordado |
|---|---|---|
| RNF-01 | Preparación manual por publicación | ≤ 5 minutos |
| RNF-02 | Generación automática por publicación | ≤ 30 minutos |
| RNF-03 | Revisión y correcciones por publicación | ≤ 5 minutos |
| RNF-04 | Intervención humana total | ≤ 10 minutos |
| RNF-05 | Calidad visual | Suficiente para publicación real, según revisión humana |
| RNF-06 | Fidelidad al guion e identidad corporativa | Obligatoria |
| RNF-07 | Producción | Principalmente local; generación sin dependencia obligatoria de APIs externas de IA |
| RNF-08 | Operación | Dos publicaciones automatizadas diarias como objetivo |
| RNF-09 | Originales | Inmutables durante procesamiento |

Entorno disponible: MacBook Pro M2 Pro con 32 GB de memoria unificada, NAS en red local permanentemente encendido y Google Drive de 2 TB. La PoC debe poder evaluarse con este entorno. Los tiempos se medirán en pruebas reales; no son resultados ya demostrados. No se exige que todos los formatos se produzcan en una única iteración inicial.

## 13. Almacenamiento y organización

### 13.1 Responsabilidades

| Ubicación | Responsabilidad |
|---|---|
| Google Drive | Entrada de trabajos, biblioteca reutilizable, resultados para revisión y contenido aprobado. Espacio separado del trabajo manual de Bea. |
| NAS | Histórico técnico, versiones, ejecuciones, correcciones, validaciones y aprendizaje. Recursos privados de voz en ubicación independiente, sin sincronización externa. |
| Mac | Procesamiento, temporales, modelos locales y código de trabajo. |
| Git | Código, plantillas, reglas, configuración no sensible y validadores; no recursos audiovisuales ni material privado. |

### 13.2 Organización lógica acordada en Drive

```text
Bea Magic Trips AI/
├── resources/
│   ├── images/
│   ├── videos/
│   ├── music/
│   └── brand/
├── pending/
├── review/
└── approved/
```

Cada trabajo pendiente tendrá su propia carpeta identificable, por ejemplo:

```text
pending/2026-12-04-premier-access/
├── guion.md
└── assets/
    ├── imagen1.png
    ├── video.mp4
    └── musica.mp3
```

Modelo mixto: recursos específicos por publicación y biblioteca central para recursos reutilizables. Evitar duplicaciones innecesarias, mantener una fuente de verdad por recurso y registrar la versión utilizada. Procesar con copias locales, no directamente sobre archivos remotos. La generación debe poder continuar localmente cuando las entradas estén disponibles en el Mac. Separar permanentes de temporales y permitir cambiar la ubicación de almacenamiento sin modificar el motor.

### 13.3 Histórico técnico

Cada publicación debe poder relacionarse con su guion, recursos, ejecuciones, versiones, instrucciones, correcciones, validaciones y resultado aprobado. Como organización lógica propuesta, no ruta física definitiva:

```text
NAS/BeaMagicTripsAI/
├── publications/<publication-id>/
│   ├── execution-history/
│   ├── versions/
│   └── analysis/
├── learning/
└── logs/
```

Las muestras, perfiles y modelos de voz deberán guardarse en un área privada separada del árbol sincronizable. Pendientes: rutas físicas, identificadores, mecanismo de paso entre estados, sincronización, recuperación ante fallos y política de copias de seguridad; se resolverán en diseño, respetando la privacidad.

### 13.4 Conservación aprobada

| Contenido | Conservación |
|---|---|
| Guiones y recursos originales | Permanente |
| Publicaciones aprobadas | Permanente |
| Instrucciones, registros y validaciones | Permanente |
| Historial de correcciones | Permanente |
| Vídeos y carruseles descartados | 30 días |
| Fotogramas y archivos intermedios | Hasta finalizar el trabajo |
| Información derivada para aprendizaje | Permanente, dentro de las restricciones de privacidad |

La recuperación de versiones descartadas se garantiza únicamente durante su periodo de conservación; las instrucciones y el historial permanecen. La limpieza no debe afectar originales ni resultados aprobados. La conservación de material privado debe respetar el consentimiento y las restricciones acordadas.

## 14. Trazabilidad y aprendizaje

P0: registrar por ejecución el guion y recursos utilizados, instrucciones audiovisuales, modelo, tiempos de generación, validaciones, resultado, historial de correcciones, versiones, aprobación/rechazo, motivo de rechazo y tiempo de intervención humana. Consumo de tokens, memoria y recursos: deseable cuando sea medible.

P1: análisis de estadísticas agregadas, identificación de patrones, evaluación de modelos por tarea y aprendizaje a partir de correcciones. El proceso de mejora será:

1. Registrar ejecuciones, resultados y correcciones.
2. Identificar errores recurrentes, preferencias generales y necesidades específicas de una publicación.
3. Proponer cambios en instrucciones, plantillas, reglas, validaciones o selección de modelos.
4. Evaluar los cambios con ejemplos conocidos y comparar contra resultados anteriores.
5. Consolidar únicamente mejoras validadas; no convertir automáticamente cada corrección en regla permanente.

El aprendizaje inicial consiste en conservar evidencia suficiente; no se exige entrenamiento, fine-tuning ni aprendizaje autónomo en la PoC. No enviar información privada de voz a servicios externos en ninguna fase del aprendizaje.

## 15. Plan de alcance, sin arquitectura

**PoC:** guion y recursos aportados, asignación explícita, ejecución local mediante CLI, clips sin voz y carruseles, formatos comunes TikTok/Instagram, edición audiovisual y textual básica, efectos acordados, plantillas de marca, audio opcional, previsualización, correcciones concretas, validaciones y registro mínimo. Entrada y salida organizadas en Drive, histórico técnico en NAS y procesamiento en Mac; el grado de automatización de transferencias se concretará sin retrasar la primera prueba.

**Evolución:** selección automática de recursos y fragmentos, voz en off sincronizada, subtítulos, plantillas flexibles, efectos avanzados, interfaz para Bea, automatización de preparación, estadísticas y mejora continua; metadatos y publicación podrán reconsiderarse más adelante.

**Experimentos no bloqueantes:** autonomía creativa B, búsqueda de recursos genéricos, voz sintética natural, clonación de voz exclusivamente local, análisis estético, correcciones subjetivas, eliminación de fondos y generación/animación de recursos visuales.

**Fuera del alcance inicial:** generación autónoma de guiones editoriales, búsqueda obligatoria de imágenes o vídeo, música generada o buscada automáticamente, generación íntegra de vídeo por IA, edición manual avanzada, gestión de redes y publicación automática.

## 16. Pendientes antes de arquitectura e implementación

- Aprobar esta consolidación y seleccionar el primer caso de prueba y el subconjunto mínimo P0 para una entrega rápida.
- Concretar convenciones del guion audiovisual, criterios visuales de las primeras plantillas y medición de tiempos.
- Verificar formato 4:5 de carruseles y zonas seguras con publicaciones reales en ambas plataformas.
- Evaluar A frente a B con los mismos guiones y recursos, sin asumir la capacidad creativa del modelo local.
- Concretar rutas físicas, versiones, transferencias y recuperación; establecer tratamiento de locuciones clonadas de salida antes de esa capacidad.
- Definir límites de reintentos y qué evidencias acreditan cada validación.

Los detalles pendientes no invalidan los requisitos aprobados. No se han seleccionado arquitectura, tecnologías adicionales ni modelos definitivos en este documento.
