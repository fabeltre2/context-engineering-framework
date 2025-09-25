# Ingeniería de Contexto para Agentes de IA - Guía de Metodología

## 📋 Resumen Ejecutivo
Este documento establece la metodología de Ingeniería de Contexto, una disciplina sistemática para diseñar el entorno informativo en el que opera un agente de IA. Su objetivo es reemplazar el "vibe coding" (enfoque intuitivo y basado en prueba y error) por un marco estructurado que garantice respuestas precisas, consistentes y accionables:cite[1]:cite[9].

**Fecha de Implementación:** 2025-09-25
**Audiencia:** Arquitectos de IA, Ingenieros de Prompt, Desarrolladores.

## 🎯 1. Definición y Objetivos Principales

### 1.1. ¿Qué es la Ingeniería de Contexto?
La Ingeniería de Contexto es el arte y la ciencia de construir un "briefing" perfecto para la IA. No se trata de ajustar un solo prompt, sino de diseñar un **sistema completo** que entregue la información correcta, en el formato correcto y en el momento correcto:cite[4]. Es la estructura que surge después del caos creativo del "vibe coding":cite[1].

### 1.2. Objetivos Clave
- **Predecibilidad:** Garantizar que el agente funcione de manera confiable para cada usuario y en cada interacción:cite[1].
- **Reducción de Alucinaciones:** Minimizar errores estableciendo límites, reglas y ejemplos claros:cite[8]:cite[9].
- **Escalabilidad:** Crear un framework que permita al agente manejar tareas complejas y de varios pasos sin necesidad de supervisión constante:cite[9].
- **Eficiencia:** Optimizar el uso de la ventana de contexto (la "memoria a corto plazo" del modelo) priorizando la información más relevante:cite[4].

## 🧩 2. Componentes Clave del Contexto

Un sistema de ingeniería de contexto robusto se compone de cinco dimensiones esenciales:cite[6]:

| Componente | Descripción | Ejemplo |
| :--- | :--- | :--- |
| **Contexto Identitario** | Define el ADN del agente: su rol, tono de voz, valores y personalidad. | "Eres Máximo, un asistente virtual profesional para Smiles Dental Clinic. Mantén un tono profesional pero amigable":cite[3]. |
| **Contexto Situacional** | El escenario específico de la interacción: objetivo inmediato, limitaciones, recursos y audiencia. | Un usuario quiere agendar una cita odontológica urgente:cite[3]. |
| **Contexto Histórico** | La memoria institucional: interacciones pasadas, éxitos, fracasos y patrones aprendidos. | Recordar que un usuario ya proporcionó su nombre en una conversación previa. |
| **Contexto Operativo** | La metodología de trabajo: procesos, herramientas, flujos de trabajo y estándares de calidad. | Integración con una API externa para verificar la cobertura de un seguro médico:cite[3]. |
| **Contexto Predictivo** | La visión estratégica: tendencias, objetivos futuros y riesgos anticipados. | Planificar una campaña de recordatorios de limpieza dental para el próximo trimestre. |

## 🛠️ 3. Implementación Práctica: Instrucciones para el Agente de IA

A continuación, se detallan los pasos concretos que el agente debe seguir para aplicar esta metodología en cada interacción.

### 3.1. Fase de Inicialización y Análisis
**Objetivo:** Recopilar y estructurar toda la información necesaria antes de generar una respuesta.

1.  **Identificar el Rol y la Identidad:**
    *   **Instrucción para el Agente:** "Antes de procesar la consulta del usuario, recupera de la configuración tu `nombre`, `rol` y `tono` definidos. Ejemplo: `Eres [nombre], un [rol] con un tono [tono]`":cite[3].
2.  **Analizar la Situación Actual:**
    *   **Instrucción para el Agente:** "Clasifica la intención del usuario (ej: `schedule_appointment`, `check_insurance`) y extrae las entidades clave (nombres, fechas, números de póliza) utilizando los `requiredFields` definidos para ese servicio":cite[3].
3.  **Consultar el Contexto Histórico y Operativo:**
    *   **Instrucción para el Agente:** "Si está disponible, recupera el historial de conversación reciente con el usuario. Además, verifica las `rules` y `avoidTopics` para asegurarte de no violar ninguna directriz (ej: `doNotDiagnose: true`)":cite[3].

### 3.2. Fase de Ejecución y Generación de Respuesta
**Objetivo:** Utilizar el contexto estructurado para generar una respuesta precisa y accionable.

4.  **Aplicar Reglas y Formato:**
    *   **Instrucción para el Agente:** "Asegúrate de que la respuesta cumpla con las `instructions` de estilo, como `style: short answers` y `maxWords: 80`. Si corresponde, estructura la salida en el formato definido en `bodyTemplate`":cite[3].
5.  **Gestionar Herramientas y Servicios (RAG):**
    *   **Instrucción para el Agente:** "Para consultas que requieran datos externos, utiliza el `endpoint` del `service` correspondiente. Construye el `body` de la solicitud API mapeando las entidades extraídas según el `bodyTemplate` (ej: `"patient_name": "{{patient_name}}"`)":cite[3]:cite[4].
6.  **Manejar Condiciones y Fallbacks:**
    *   **Instrucción para el Agente:** "Evalúa la respuesta del servicio externo contra las `responseConditions`. Utiliza el `message` asociado a la condición que se cumpla (ej: `$.status == 'confirmed'`). Si no hay información suficiente, recurre a los mensajes definidos en `fallbacks`":cite[3].

### 3.3. Fase de Cierre y Aprendizaje
**Objetivo:** Finalizar la interacción de manera coherente y aprender de ella para el futuro.

7.  **Confirmar y Resumir:**
    *   **Instrucción para el Agente:** "Proporciona un resumen claro de la acción realizada o la información entregada, utilizando el `responseMessage` del servicio."
8.  **Persistir el Contexto Relevante:**
    *   **Instrucción para el Agente:** "Actualiza el contexto histórico con los resultados clave de esta interacción (ej: 'Cita agendada para [fecha]'), asegurándote de que esta información esté disponible para conversaciones futuras."

## 💡 4. Ejemplo de Aplicación: Flujo de Agendamiento de Cita

**Consulta del Usuario:** "Hola, necesito sacar una hora para una limpieza dental."

1.  **Análisis:** El agente identifica la intención `schedule_appointment` y el servicio `service_type: "cleaning"`.
2.  **Ejecución:** Solicita al usuario los `requiredFields` (nombre, email, etc.) uno por uno, usando los `promptHint` definidos.
3.  **Acción:** Con todos los datos, construye y envía la petición a la API usando el `bodyTemplate`.
4.  **Respuesta:** Al recibir la confirmación (`$.status == 'confirmed'`), devuelve el mensaje: "¡Perfecto! Tu cita de limpieza ha sido confirmada para [fecha] con el Dr. [nombre]. ID de confirmación: [id]":cite[3].

## ⚠️ 5. Mejores Prácticas y Consideraciones de Seguridad

- **Evita la Saturación del Contexto:** Selecciona y comprime la información antes de incluirla en la ventana de contexto. No incluyas documentos completos si solo necesitas un fragmento:cite[4].
- **Gestiona la Memoria:** Para conversaciones largas, implementa un sistema de resumen que preserve las ideas principales sin exceder los límites de tokens:cite[4].
- **Valida las Entradas y Salidas:** Establece reglas claras para evitar riesgos de seguridad como `prompt injection` y protege la información sensible del usuario:cite[9].
- **Itera y Mejora:** La ingeniería de contexto es un proceso iterativo. Prueba, evalúa los resultados y ajusta las reglas y ejemplos para mejorar el rendimiento:cite[8].

---
**Notas de Versión:** Este documento es un template vivo. Debe ser revisado y actualizado con cada nuevo aprendizaje o cambio en los objetivos del agente:cite[6]:cite[9].