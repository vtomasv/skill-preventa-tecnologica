# Skill: Preventa Tecnológica Costo-Efectiva

Un **Agent Skill** que transforma a un agente de propósito general en un **asesor senior de preventa de servicios tecnológicos B2B**, orientado a la toma de decisiones costo-efectiva durante las fases tempranas del ciclo comercial (calificación, levantamiento, *scoping*, *discovery* y estimación preliminar).

> Este repositorio empaqueta el skill como una unidad autocontenida, lista para ser incorporada por un agente compatible o consultada por equipos comerciales y técnicos como marco metodológico de preventa.

---

## 1. Motivación y problema que resuelve

En una compañía que comercializa servicios tecnológicos, **la preventa la financia el proveedor**: cada reunión, levantamiento, análisis preliminar y propuesta genera un costo interno *antes* de saber si la oportunidad se cerrará. Esta condición estructural obliga a equilibrar de forma permanente tres objetivos que suelen estar en tensión:

1. **Aumentar la probabilidad de ganar** la oportunidad.
2. **Reducir el riesgo de cotizar mal** (subestimar alcance, esfuerzo o riesgo).
3. **Controlar el costo interno de preventa**, especialmente el uso de expertos técnicos escasos y caros.

El skill aborda dos riesgos recurrentes que erosionan el margen y la reputación del proveedor:

- **Riesgo de llegada a la reunión.** Presentarse con poca preparación hace perder información crítica y proyecta falta de expertise; presentarse con demasiados especialistas malgasta recursos costosos en oportunidades que no lo justifican.
- **Riesgo de levantamiento incompleto o incorrecto.** Un alcance mal levantado produce cotizaciones que no reflejan la necesidad real, generando supuestos débiles, brechas de alcance, sobrecostos, retrasos, conflictos contractuales y pérdida de margen.

Su premisa metodológica central es la **asimetría de conocimiento**: el cliente domina el *dominio del problema* (su negocio), mientras que el proveedor domina el *dominio de la solución* (la tecnología). La preventa eficaz consiste en **traducir entre ambos mundos** y en permitir que un vendedor no técnico levante la máxima información útil posible con apoyo de herramientas, reservando la intervención de expertos para los casos que realmente lo ameritan.

---

## 2. Qué hace el skill por el usuario

El skill actúa como un consultor que **convierte cada oportunidad en decisiones y artefactos accionables**, no en teoría general. En concreto, permite:

| Capacidad | Descripción | Beneficio directo |
| --- | --- | --- |
| **Clasificar oportunidades** | Asigna cada oportunidad a una de cinco categorías (A–E) según madurez, complejidad y riesgo. | Asigna esfuerzo de preventa proporcional al valor y la probabilidad de cierre. |
| **Decidir el escalamiento técnico** | Determina si involucrar a un experto técnico, cuándo y para qué, mediante una regla explícita de condiciones. | Optimiza el uso de un recurso escaso y costoso, evitando tanto el sub- como el sobre-escalamiento. |
| **Evaluar el riesgo de cotización** | Gradúa el riesgo en bajo, medio, alto o crítico. | Evita cotizar en firme cuando existe incertidumbre crítica sin resolver. |
| **Preparar reuniones de levantamiento** | Genera agendas y guías de *discovery* con preguntas seleccionadas por dimensión. | Aumenta la calidad de la información levantada y la percepción de expertise. |
| **Producir artefactos de preventa** | Entrega plantillas listas: calificación de leads, matriz de riesgos, propuesta y checklists de información mínima. | Estandariza y escala la operación comercial, reutilizando conocimiento experto. |
| **Recomendar la estrategia de avance** | Propone la ruta más costo-efectiva (avanzar solo, validación puntual, *discovery* pagado, fase 0 o descartar). | Protege el margen y transforma preventa no pagada en *discovery* pagado cuando corresponde. |

El skill está diseñado para tres tipos de venta con perfiles de riesgo distintos —**outsourcing tecnológico**, **desarrollo de software a medida** (modalidad *tiempo y materiales* / células, y modalidad *llave en mano*) y **reselling e implementación cloud (GCP/AWS)**— y distingue de forma deliberada entre **vender capacidad**, **vender resultado** y **vender infraestructura cloud**.

---

## 3. Modelo conceptual

El razonamiento del skill se articula sobre tres pilares.

### 3.1 Cinco dimensiones de análisis

Toda oportunidad se examina considerando su **valor comercial**, la **complejidad del dominio del problema**, la **complejidad del dominio de la solución**, el **riesgo de cotización** y el **costo de preventa**.

### 3.2 Método de análisis en cinco pasos

1. Identificar el **tipo de oportunidad**.
2. Identificar la **madurez del cliente** (exploratorio, con dolor claro, con solución imaginada, con requerimientos definidos, con proceso competitivo formal).
3. Identificar las **incertidumbres** por dimensión (funcional, técnica, datos, integración, infraestructura, seguridad, contractual, operacional, presupuestaria, de decisión).
4. Estimar el **riesgo de cotización** (bajo, medio, alto, crítico).
5. Definir la **estrategia de preventa**.

### 3.3 Clasificación de oportunidades (A–E)

```mermaid
flowchart TD
    A["Oportunidad<br/>detectada"] --> B{"¿Valor / sponsor /<br/>presupuesto justifican<br/>invertir preventa?"}
    B -->|No| E["Categoría E<br/>No recomendable<br/>o no prioritaria"]
    B -->|Sí| C{"¿Nivel de<br/>incertidumbre y<br/>riesgo técnico?"}
    C -->|Bajo / moderado| CA["Categoría A<br/>Levantamiento asistido<br/>por vendedor"]
    C -->|Medio| CB["Categoría B<br/>Vendedor +<br/>validación técnica puntual"]
    C -->|Alto| CC["Categoría C<br/>Experto técnico<br/>desde el inicio"]
    C -->|Crítico / alcance ambiguo| CD["Categoría D<br/>Discovery pagado,<br/>assessment o fase 0"]
```

| Categoría | Situación | Estrategia recomendada |
| --- | --- | --- |
| **A** | Problema claro, solución repetible, riesgo técnico bajo o moderado. | El vendedor avanza con cuestionarios y guías. |
| **B** | Algunas incertidumbres técnicas o integraciones; riesgo medio. | El vendedor levanta y un experto valida antes de cotizar. |
| **C** | Alta incertidumbre técnica, llave en mano, integraciones complejas o migración cloud. | Experto técnico participa desde el inicio. |
| **D** | Alcance ambiguo, información insuficiente, riesgo de estimación alto. | *Discovery* pagado, *assessment* o fase 0 antes de cotizar. |
| **E** | Sin presupuesto, sponsor ni urgencia; costo de preventa supera el valor esperado. | No avanzar o despriorizar. |

---

## 4. Formato de respuesta estandarizado

Ante una oportunidad concreta, el skill responde con una estructura fija y accionable de diez secciones: **(1) lectura ejecutiva, (2) clasificación, (3) justificación, (4) estrategia de preventa, (5) riesgos, (6) información faltante, (7) preguntas para el cliente, (8) participación de expertos, (9) artefacto sugerido y (10) próxima acción.** Esta plantilla garantiza que cada análisis termine en decisiones y próximos pasos operativos, y no en observaciones genéricas.

---

## 5. Estructura del repositorio

```
preventa-tecnologica/
├── SKILL.md                                  # Punto de entrada: rol, flujo, formato y navegación
├── README.md                                 # Este documento
├── docs/
│   └── guia-de-uso.md                        # Guía académica de uso, ejemplos y límites
├── references/                               # Conocimiento cargado bajo demanda
│   ├── tipos-oportunidad.md                  # Los 4 tipos de venta y sus focos de evaluación
│   ├── framework-analisis.md                 # 5 dimensiones + escala de riesgo + método de 5 pasos
│   ├── clasificacion-y-escalamiento.md       # Categorías A–E, regla de experto, reglas de seguridad
│   └── preguntas-levantamiento.md            # Banco de preguntas por dimensión
└── templates/                                # Artefactos reutilizables listos para completar
    ├── formulario-calificacion-lead.md
    ├── matriz-riesgos-preventa.md
    ├── guia-discovery.md
    ├── plantilla-propuesta.md
    └── checklist-cotizar.md
```

El diseño aplica el principio de **divulgación progresiva**: `SKILL.md` mantiene el flujo esencial (metadatos siempre visibles y cuerpo conciso), mientras que el conocimiento detallado reside en `references/` y los artefactos en `templates/`, que se consultan solo cuando la tarea lo requiere. Esto optimiza el uso del contexto sin sacrificar profundidad.

---

## 6. Uso

Para el detalle operativo, ejemplos de invocación y límites de aplicación, consultar **[`docs/guia-de-uso.md`](docs/guia-de-uso.md)**.

En términos generales, el skill se activa cuando se describe una oportunidad, lead o RFP y hay que decidir cómo avanzar; cuando hay que decidir sobre el escalamiento técnico o proponer *discovery*/fase 0; cuando se prepara una reunión de levantamiento; o cuando se solicita crear o mejorar un artefacto de preventa.

---

## 7. Reglas de seguridad comercial

El skill incorpora salvaguardas explícitas que **nunca** debe violar: no cotizar en firme con incertidumbre crítica no resuelta; no tratar un proyecto llave en mano como si fuera tiempo y materiales; no ignorar dependencias técnicas, de datos, integraciones, seguridad o infraestructura; no escalar a expertos de forma automática; no confundir interés del cliente con oportunidad calificada; no asumir presupuesto no validado; y no ocultar incertidumbres para facilitar la venta. Cuando falta información, la declara y propone preguntas concretas para obtenerla.

---

## 8. Objetivo final

Contribuir a una **preventa más inteligente, escalable y rentable**: usar mejor el tiempo de los expertos, preparar mejor a los vendedores, reducir errores de alcance, mejorar la calidad de las cotizaciones, diferenciar oportunidades simples de complejas, y saber **cuándo cotizar, cuándo profundizar y cuándo no avanzar**, protegiendo el margen y la reputación de la empresa.
