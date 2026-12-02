# Bea Content Studio — Roadmap

## 1. Objetivo

Desarrollar incrementalmente un sistema de producción automatizada
de contenido audiovisual para Bea Magic Trips.

El objetivo es generar dos publicaciones diarias para TikTok e
Instagram, reduciendo significativamente la intervención humana
y utilizando principalmente modelos de IA locales.

Se priorizará la obtención de resultados publicables sobre la
complejidad técnica y la cantidad de funcionalidades.

El documento REQUIREMENTS.md constituye la fuente de verdad
de los requisitos del proyecto.

## 2. Principios de ejecución

- Desarrollo incremental.
- Validar resultados antes de ampliar el alcance.
- Priorizar la calidad audiovisual y el ahorro de tiempo.
- Utilizar IA local como mecanismo principal.
- Permitir apoyo puntual de Codex o Claude para tareas complejas
  y acotadas.
- Evitar complejidad prematura.
- Registrar resultados, errores y correcciones desde las primeras
  ejecuciones.
- No incorporar capacidades experimentales como dependencias
  obligatorias de la PoC.
- Mantener las restricciones de privacidad establecidas en
  REQUIREMENTS.md.

## 3. Roadmap general

| Hito | Objetivo | Entregable | Estado |
|------|----------|------------|--------|
| M0 | Consolidación de requisitos | Repositorio y documentación | Completado |
| M1 | Generación de vídeos cortos | MP4 publicable | Pendiente |
| M2 | Generación de carruseles | Imágenes 4:5 publicables | Pendiente |
| M3 | Correcciones mediante lenguaje natural | Correcciones y versionado | Pendiente |
| M4 | Integración del flujo de trabajo | Google Drive y NAS | Pendiente |
| M5 | Evaluación y mejora continua | Aprendizaje basado en ejecuciones | Pendiente |

## 4. M0 — Consolidación de requisitos

### Objetivo

Establecer las bases del proyecto antes de tomar decisiones
tecnológicas o arquitectónicas.

### Entregables

- Repositorio Git privado.
- REQUIREMENTS.md.
- ROADMAP.md.
- Guiones de ejemplo.
- Política de almacenamiento.
- Restricciones de privacidad.
- Criterios de éxito.

### Estado

Completado.

## 5. M1 — Generación de vídeos cortos

### Objetivo

Validar que el sistema puede generar vídeos cortos publicables
utilizando IA local, guiones detallados y recursos audiovisuales
proporcionados previamente.

### Alcance

- Guion audiovisual detallado.
- Asignación explícita de recursos a escenas.
- Clips cortos de aproximadamente 7–10 segundos.
- Combinación de imágenes y fragmentos de vídeo.
- Recorte de vídeos.
- Reencuadre sin deformación.
- Zoom y desplazamiento.
- Textos animados.
- Hooks, etiquetas y CTA.
- Transiciones básicas.
- Música opcional mediante MP3 proporcionado.
- Control de volumen y fundidos.
- Identidad corporativa.
- Márgenes de seguridad.
- Exportación MP4 vertical.
- Resolución 1080 × 1920.
- Validaciones técnicas básicas.
- Registro de ejecución.

### Fuera de alcance

- Generación automática de guiones editoriales.
- Búsqueda automática de recursos.
- Selección multimodal automática de recursos.
- Generación de imágenes mediante IA.
- Generación de clips mediante IA.
- Generación y clonación de voz.
- Correcciones avanzadas mediante lenguaje natural.
- Interfaz gráfica.
- Integración con Google Drive y NAS.
- Publicación automática.
- Aprendizaje automático.

### Casos de prueba

#### M1.1 — Solo iba a mirar un crucero…

Validar:

- Uso de imágenes.
- Secuencia de escenas.
- Textos superpuestos.
- Transiciones.
- CTA final.
- Música opcional.

#### M1.2 — Trabajar desde casa organizando viajes

Validar:

- Uso de fragmentos de vídeo.
- Etiqueta fija POV.
- Textos sincronizados.
- Composición visual.
- CTA final.

#### M1.3 — Organizar un viaje por tu cuenta vs. con un agente

Validar:

- Contraste visual entre escenas.
- Ritmo audiovisual.
- Transiciones.
- Composición.
- Formato Trend / Humor.

### Criterios de aceptación

- Los tres casos de prueba producen vídeos publicables.
- Resolución y formato correctos.
- Fidelidad al guion.
- Presencia de todos los textos obligatorios.
- Identidad corporativa respetada.
- Recursos originales no modificados.
- Ausencia de errores técnicos.
- Procesamiento principal mediante IA local.
- Preparación manual ≤ 5 minutos por publicación.
- Generación automática ≤ 30 minutos por publicación.
- Revisión y correcciones ≤ 5 minutos por publicación.
- Intervención humana total ≤ 10 minutos por publicación.

### Condición de avance

No iniciar M2 hasta demostrar que M1 produce resultados
visualmente aceptables y un ahorro real de trabajo.

## 6. M2 — Generación de carruseles

### Objetivo

Ampliar la producción automatizada a publicaciones de imágenes
independientes compatibles con TikTok e Instagram.

### Alcance

- Carruseles informativos.
- Carruseles comparativos.
- Checklists.
- Portadas.
- Slides de contenido.
- Slides de cierre y CTA.
- Composición de imágenes y textos.
- Identidad corporativa.
- Reutilización de infografías aprobadas.
- Exportación de imágenes independientes.
- Orden correcto de las imágenes.
- Formato 4:5.
- Resolución 1080 × 1350.

### Casos de prueba

- 4 objetos que pueden prohibirte llevar en un crucero.
- Medidas del equipaje de mano en 8 aerolíneas.

### Criterios de aceptación

- Carruseles publicables en ambas plataformas.
- Textos legibles y sin desbordamientos.
- Respeto de las instrucciones de cada slide.
- Preservación de los recursos gráficos aprobados.
- Cumplimiento de los tiempos de producción acordados.

## 7. M3 — Correcciones y versionado

### Objetivo

Reducir el esfuerzo necesario para corregir y aprobar una
publicación generada.

### Alcance

- Correcciones concretas mediante lenguaje natural.
- Sustitución de recursos.
- Ajustes de textos.
- Ajustes de posición y tamaño.
- Cambios de color.
- Cambios de duración.
- Cambios de transiciones.
- Ajustes de volumen.
- Reordenación de escenas.
- Regeneración parcial cuando sea viable.
- Regeneración completa.
- Preservación de elementos no modificados.
- Historial de correcciones.
- Recuperación de versiones anteriores.
- Ampliación de las validaciones automáticas.

### Criterios de aceptación

- Aplicar correcciones sin reconstruir manualmente la publicación.
- Mantener las versiones anteriores.
- No introducir cambios ajenos a la corrección solicitada.
- Mantener la revisión y las correcciones dentro del tiempo
  máximo acordado.

## 8. M4 — Integración del flujo de trabajo

### Objetivo

Integrar la generación audiovisual con las ubicaciones de
almacenamiento acordadas.

### Google Drive

Espacio independiente del flujo editorial manual de Bea.

Responsabilidades:

- Biblioteca de recursos reutilizables.
- Entrada de trabajos pendientes.
- Guiones y recursos específicos.
- Resultados pendientes de revisión.
- Resultados aprobados.

Estructura lógica:

    Bea Magic Trips AI/
    ├── resources/
    │   ├── images/
    │   ├── videos/
    │   ├── music/
    │   └── brand/
    ├── pending/
    ├── review/
    └── approved/

### NAS

Responsabilidades:

- Historial de ejecuciones.
- Versiones.
- Validaciones.
- Correcciones.
- Información para aprendizaje.
- Registros técnicos.

### Mac

Responsabilidades:

- Procesamiento local.
- Modelos de IA.
- Archivos temporales.
- Código del proyecto.

### Git

Responsabilidades:

- Código fuente.
- Documentación.
- Plantillas.
- Instrucciones.
- Reglas.
- Validadores.
- Tests.
- Decisiones arquitectónicas.

### Restricciones

- No modificar la organización actual de Bea en Google Drive.
- No modificar los recursos originales.
- Evitar duplicaciones innecesarias.
- Mantener una fuente de verdad para cada archivo.
- No almacenar recursos audiovisuales de producción en Git.
- Mantener los recursos privados de voz exclusivamente en local.
- Excluir los recursos privados de cualquier sincronización externa.

### Política de conservación

- Guiones y recursos originales: permanente.
- Publicaciones aprobadas: permanente.
- Instrucciones, registros y validaciones: permanente.
- Historial de correcciones: permanente.
- Resultados descartados: 30 días.
- Archivos intermedios: hasta finalizar el trabajo.
- Información derivada para aprendizaje: permanente.

## 9. M5 — Evaluación y mejora continua

### Objetivo

Aprender de las ejecuciones, errores, resultados y correcciones
para mejorar progresivamente la producción.

La recogida de información comienza en M1. M5 se centra en
explotar esa información de manera sistemática.

### Información registrada

- Guion original.
- Recursos utilizados.
- Instrucciones de edición.
- Modelo utilizado.
- Tiempo de generación.
- Tiempo de intervención humana.
- Resultados de las validaciones.
- Correcciones solicitadas.
- Correcciones aplicadas.
- Resultado aprobado o rechazado.
- Motivos de rechazo.
- Versiones generadas.
- Consumo de tokens, cuando esté disponible.
- Consumo de recursos, cuando esté disponible.

### Capacidades

- Identificación de errores recurrentes.
- Identificación de preferencias visuales.
- Mejora de instrucciones.
- Mejora de plantillas.
- Incorporación de nuevas validaciones.
- Evaluación comparativa de modelos.
- Reutilización de soluciones previamente aprobadas.
- Medición del ahorro de tiempo.

### Principios de aprendizaje

- No convertir automáticamente cada corrección en una regla.
- Distinguir preferencias generales de necesidades particulares.
- Considerar frecuencia, impacto y contexto de los errores.
- Evaluar las mejoras antes de incorporarlas.
- Evitar regresiones en publicaciones previamente validadas.

## 10. Experimentos independientes

Los experimentos no forman parte del camino crítico de la PoC.

| ID | Experimento | Estado |
|----|-------------|--------|
| EXP-01 | Capacidad creativa del LLM local como editor | Pendiente |
| EXP-02 | Selección multimodal de recursos | Pendiente |
| EXP-03 | Generación local de voz natural | Pendiente |
| EXP-04 | Clonación de voz exclusivamente local | Pendiente |
| EXP-05 | Búsqueda automática de recursos visuales | Pendiente |
| EXP-06 | Animación generativa de fotografías | Pendiente |

### EXP-01 — Autonomía creativa

Evaluar si el modelo local puede tomar decisiones adecuadas
sobre ritmo, transiciones, efectos y composición audiovisual.

Si los resultados son insuficientes, mantener el modelo local
como ejecutor de instrucciones detalladas.

### EXP-02 — Análisis multimodal

Evaluar la capacidad de los modelos locales para:

- Comprender imágenes.
- Analizar fotogramas de vídeos.
- Identificar recursos relevantes.
- Seleccionar recursos según el guion.
- Identificar posibles problemas de calidad.

### EXP-03 — Generación de voz natural

Evaluar modelos locales de síntesis de voz.

La naturalidad y la calidad percibida serán criterios
fundamentales de aceptación.

### EXP-04 — Clonación de voz local

Evaluar la generación de locuciones utilizando la voz de Bea,
con su consentimiento.

Restricciones no negociables:

- Muestras de voz exclusivamente locales.
- Entrenamiento y adaptación exclusivamente locales.
- Inferencia exclusivamente local.
- Perfiles, embeddings y modelos personalizados locales.
- Prohibido enviar muestras o representaciones derivadas
  a servicios externos.

### EXP-05 — Búsqueda de recursos

Evaluar la búsqueda de imágenes y vídeos mediante fuentes
externas autorizadas.

Considerar:

- Relevancia.
- Autenticidad.
- Calidad.
- Licencias de uso.
- Tiempo necesario de supervisión.

### EXP-06 — Animación generativa

Evaluar modelos locales capaces de animar fotografías o
generar pequeños clips audiovisuales.

Considerar:

- Calidad visual.
- Fidelidad a los recursos originales.
- Consumo de memoria.
- Tiempo de generación.
- Utilidad para publicaciones reales.

## 11. Capacidades futuras

Fuera del alcance de la primera PoC:

- Interfaz gráfica para Bea.
- Automatización de la preparación de recursos.
- Selección automática de recursos.
- Voz en off y B-Roll.
- Subtítulos automáticos.
- Sincronización avanzada con la locución.
- Sincronización musical avanzada.
- Generación de descripciones y hashtags.
- Gestión del calendario editorial.
- Evaluación estética mediante IA.

Estas capacidades serán priorizadas según los resultados
obtenidos durante las primeras entregas.

## 12. Indicadores de éxito globales

| Indicador | Objetivo |
|-----------|----------|
| Publicaciones automatizadas | 2 diarias |
| Preparación manual | ≤ 5 minutos |
| Generación automática | ≤ 30 minutos |
| Revisión y correcciones | ≤ 5 minutos |
| Intervención humana total | ≤ 10 minutos |
| Calidad audiovisual | Publicable |
| Fidelidad al guion | Obligatoria |
| Identidad corporativa | Obligatoria |
| Procesamiento principal | Local |
| Publicación en redes | Manual |

## 13. Gestión del roadmap

- REQUIREMENTS.md define los requisitos del proyecto.
- ROADMAP.md define el orden de ejecución.
- Las decisiones arquitectónicas se documentarán por separado.
- Cada hito debe evaluarse antes de iniciar el siguiente.
- Los experimentos pueden ejecutarse independientemente.
- El alcance podrá ajustarse según la evidencia obtenida.
- Cualquier cambio relevante deberá quedar documentado.

## 14. Próximo paso

Evaluar las alternativas de arquitectura para M1.

No seleccionar una arquitectura definitiva sin comparar:

- Tiempo de implementación.
- Calidad audiovisual.
- Fiabilidad.
- Reproducibilidad.
- Consumo de recursos.
- Facilidad de corrección.
- Capacidad de evolución.
- Complejidad técnica.

La arquitectura deberá responder a los requisitos y al roadmap,
no condicionar prematuramente su alcance.
