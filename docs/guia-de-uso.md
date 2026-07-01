# Guía de uso — Skill de Preventa Tecnológica Costo-Efectiva

Este documento describe, con propósito didáctico, cómo se utiliza el skill, qué resultados produce y cuáles son sus límites. Está dirigido a responsables comerciales, *account managers*, preventas y líderes técnicos que deseen comprender el valor operativo del skill antes de incorporarlo a su flujo de trabajo.

---

## 1. Naturaleza del skill

Un *Agent Skill* es un paquete modular y autocontenido que dota a un agente de conocimiento procedimental especializado. Este skill en particular no ejecuta código ni consume APIs: su valor reside en un **marco metodológico de razonamiento** y en un **conjunto de artefactos reutilizables**. En consecuencia, funciona igualmente como:

- **Motor de análisis** cuando lo consume un agente compatible, que aplica el método y responde con el formato estandarizado.
- **Manual de referencia** para equipos humanos, que pueden leer las referencias y completar las plantillas manualmente.

---

## 2. Cuándo se activa

El skill está pensado para intervenir en cuatro escenarios de la operación comercial:

1. **Análisis de una oportunidad.** Se describe un lead, oportunidad o RFP y hay que decidir cómo avanzar de forma costo-efectiva.
2. **Decisión de escalamiento.** Hay que resolver si involucrar a un experto técnico —y en qué momento— o si conviene proponer un *discovery* pagado o una fase 0.
3. **Preparación de reuniones.** Se prepara un levantamiento, *discovery* o *scoping* y se necesita una agenda y preguntas pertinentes.
4. **Construcción de artefactos.** Se solicita crear o mejorar un cuestionario, checklist, matriz de riesgo, guía de reunión, plantilla de propuesta o *playbook*.

---

## 3. Flujo de trabajo

Ante una oportunidad, el skill sigue una secuencia de seis pasos:

1. **Identificar el tipo de oportunidad** (outsourcing; software a medida en modalidad tiempo y materiales o llave en mano; reselling, implementación, migración o servicio administrado en cloud; o proyecto mixto) y aplicar sus focos de evaluación.
2. **Identificar la madurez del cliente**, desde exploratorio hasta proceso competitivo formal.
3. **Identificar las incertidumbres** presentes, distinguiéndolas por dimensión.
4. **Estimar el riesgo de cotización** en una escala de cuatro niveles.
5. **Clasificar la oportunidad (A–E)** y **decidir el escalamiento** a experto técnico según una regla explícita.
6. **Definir la estrategia de preventa** y responder con el formato estandarizado.

---

## 4. Ejemplos de invocación

Los siguientes son ejemplos representativos de solicitudes que activan el skill y del tipo de resultado esperado.

### Ejemplo 1 — Análisis y clasificación de una oportunidad

> **Solicitud:** «Un retailer nos pide una plataforma de e-commerce a medida, precio y plazo cerrados, con integración a su ERP y a su pasarela de pagos. No tienen requerimientos documentados. ¿Cómo avanzamos?»

**Resultado esperado.** El skill entrega un análisis de diez secciones. Reconoce una venta **llave en mano** con **integraciones a sistemas core** y **alcance no documentado**, lo que combina condiciones de alto riesgo. Clasifica la oportunidad en **Categoría D** (requiere *discovery* pagado o fase 0), justifica que comprometer precio y plazo cerrados sin requerimientos es inaceptable por el riesgo de margen, recomienda **no cotizar en firme** y proponer una fase 0 remunerada, lista las incertidumbres críticas, propone preguntas de negocio, alcance y técnicas para la próxima reunión, e indica que se requiere un **experto técnico desde el inicio**.

### Ejemplo 2 — Decisión de escalamiento

> **Solicitud:** «El cliente quiere una célula de dos desarrolladores para su backlog ya priorizado en Jira, modalidad tiempo y materiales. ¿Necesito llevar a un arquitecto a la reunión?»

**Resultado esperado.** El skill reconoce una venta de **capacidad (T&M)** con riesgo distribuido, dado que el cliente conserva la priorización y ya posee backlog. Clasifica en **Categoría A o B** y, salvo que aparezcan integraciones o incertidumbres técnicas relevantes, **no recomienda** llevar un arquitecto a la primera reunión; explica que el vendedor puede levantar con cuestionario asistido y precisa los **límites de esa autonomía** (por ejemplo, hasta dónde puede comprometerse sobre stack o seniority sin validación técnica).

### Ejemplo 3 — Preparación de reunión

> **Solicitud:** «Tengo mañana la primera reunión de una oportunidad de migración a GCP. Prepárame la agenda y las preguntas.»

**Resultado esperado.** El skill entrega una **guía de discovery** con agenda por bloques de tiempo y un conjunto seleccionado de preguntas cloud (estado actual, *landing zone*, gobierno, estimación de consumo, FinOps, seguridad, cumplimiento y responsabilidades compartidas), advirtiendo sobre los riesgos típicos de consumo mal estimado y costos ocultos.

### Ejemplo 4 — Creación de artefacto

> **Solicitud:** «Necesito un checklist para saber si ya tengo suficiente información para cotizar un outsourcing.»

**Resultado esperado.** El skill entrega el **checklist de información mínima para cotizar** con la sección común y la sub-sección específica de outsourcing (criticidad, SLAs, volúmenes, transición, dependencias con terceros, perfiles requeridos), señalando que cualquier ítem crítico sin cubrir bloquea la cotización en firme.

---

## 5. Artefactos disponibles

El skill incluye cinco plantillas listas para completar, ubicadas en `templates/`:

| Artefacto | Propósito |
| --- | --- |
| `formulario-calificacion-lead.md` | Calificar y priorizar un lead según valor comercial, madurez, complejidad y riesgo. |
| `matriz-riesgos-preventa.md` | Registrar riesgos, incertidumbres, supuestos, exclusiones y dependencias, con un semáforo de decisión. |
| `guia-discovery.md` | Estructurar una reunión de *discovery* con agenda y preguntas por dimensión. |
| `plantilla-propuesta.md` | Estructurar una propuesta comercial y técnica con supuestos y exclusiones explícitos. |
| `checklist-cotizar.md` | Verificar la información mínima requerida antes de cotizar, con sub-checklists por tipo de venta. |

Cuando se solicita un artefacto no cubierto por estas plantillas —por ejemplo, un árbol de decisión, un *playbook* por tipo de servicio, un script de entrevista o una minuta— el skill lo construye respetando su estilo y sus principios.

---

## 6. Principios y salvaguardas

El skill opera bajo nueve principios rectores, entre los que destacan que **la preventa no es gratis**, que **no todas las oportunidades merecen el mismo esfuerzo**, que **no todo debe escalarse a expertos** pero **no todo puede hacerlo el vendedor solo**, y que **la incertidumbre debe hacerse visible** siempre. Además, incorpora reglas de seguridad comercial que impiden cotizar con incertidumbre crítica abierta, confundir modelos comerciales de distinto riesgo u ocultar supuestos para facilitar la venta.

---

## 7. Límites de aplicación

El skill es un **apoyo metodológico**, no un sustituto del juicio profesional ni de la validación técnica cuando esta es necesaria. Sus recomendaciones dependen de la calidad de la información entregada: si los datos son incompletos, el skill lo declarará y propondrá cómo obtenerlos, pero no puede suplir información que no existe. Las estimaciones de esfuerzo, arquitectura o costo cloud que impliquen compromisos contractuales deben ser validadas por los expertos correspondientes antes de convertirse en una cotización en firme.
