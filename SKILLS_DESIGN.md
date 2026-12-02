# SKILLS_DESIGN.md — Diseño de Skills Personalizadas

> **Agente:** Alicia 🦊
> **Repositorio:** openclaw-custom-skills-JGBG
> **Fecha:** 2026-12-02
> **Versión:** 1.0.0

---

## Índice

1. [Introducción](#1-introducción)
2. [Skill: diario-aprendizaje](#2-skill-diario-aprendizaje)
3. [Skill: analisis-historico](#3-skill-analisis-historico)
4. [Reglas transversales](#4-reglas-transversales)
5. [Historial de cambios](#5-historial-de-cambios)

---

## 1. Introducción

### 1.1 Propósito de este documento

Este documento define el diseño, alcance y procedimientos de las skills personalizadas del agente Alicia. Su objetivo es servir como especificación técnica antes de la implementación, garantizando que cada skill cumple los requisitos funcionales, de seguridad y de calidad establecidos.

### 1.2 Skills definidas

| Skill | Ámbito | Prioridad |
|---|---|---|
| `diario-aprendizaje` | Organización del progreso académico | Alta |
| `analisis-historico` | Investigación histórica, filosófica y geopolítica | Alta |

### 1.3 Principios de diseño

- **Claridad:** cada skill debe poder ejecutarse siguiendo únicamente su documentación.
- **Seguridad:** ninguna skill expone credenciales, modifica el sistema o ejecuta acciones sin autorización.
- **Verificabilidad:** los resultados deben ser comprobables y trazables.
- **Separación de concerns:** cada skill aborda un dominio específico y no se superpone con otras.

---

## 2. Skill: diario-aprendizaje

### 2.1 Identificación

| Campo | Valor |
|---|---|
| **Nombre** | `diario-aprendizaje` |
| **Ruta** | `skills/diario-aprendizaje/` |
| **Archivo principal** | `skills/diario-aprendizaje/SKILL.md` |
| **Versión** | 1.0.0 |

### 2.2 Propósito

Ayudar al usuario a organizar, registrar y dar seguimiento a su progreso académico en el programa de Ingeniería de Inteligencia Artificial de 4Geeks Academy, así como a otros estudios técnicos y personales.

### 2.3 Problema que resuelve

El usuario acumula conocimientos, ejercicios, proyectos y dificultades en múltiples sesiones de estudio. Sin un registro estructurado, es difícil:
- Recordar lo aprendido en sesiones anteriores.
- Identificar patrones en las dificultades encontradas.
- Planificar objetivos de aprendizaje de forma realista.
- Mantener la motivación al visualizar el progreso.

Esta skill proporciona un marco sistemático para capturar, organizar y revisar el progreso académico.

### 2.4 Frases de activación

El usuario puede activar esta skill mediante frases como:

- "Registra mi sesión de estudio de hoy."
- "Añade una entrada a mi diario de aprendizaje."
- "¿Qué aprendí la semana pasada?"
- "Quiero organizar mis apuntes de [materia]."
- "¿Qué dificultades he tenido con [tema]?"
- "Prepárame un resumen de mi progreso."
- "¿Cuáles son mis próximos objetivos de estudio?"

### 2.5 Datos de entrada

#### 2.5.1 Entrada obligatoria (mínimo 1)

| Dato | Tipo | Descripción |
|---|---|---|
| `fecha` | `string (ISO 8601)` | Fecha de la sesión. Por defecto: fecha actual. |
| `materia` | `string` | Materia o asignatura (ej: "Python", "Estructuras de datos", "Historia del S.XX"). |
| `descripcion` | `string` | Descripción libre de la sesión o tema tratado. |

#### 2.5.2 Entrada opcional

| Dato | Tipo | Descripción |
|---|---|---|
| `tipo` | `enum` | `teoria`, `ejercicio`, `proyecto`, `repaso`, `examen` |
| `duracion` | `number (minutos)` | Duración de la sesión de estudio. |
| `conocimientos_adquiridos` | `string[]` | Lista de conceptos, técnicas o herramientas aprendidas. |
| `ejercicios_realizados` | `string[]` | Lista de ejercicios o proyectos trabajados. |
| `dificultades` | `string[]` | Descripción de errores, bloqueos o conceptos no comprendidos. |
| `soluciones` | `string[]` | Cómo se resolvieron las dificultades (si aplica). |
| `recursos` | `string[]` | Enlaces, documentos o referencias utilizados. |
| `objetivos_proximos` | `string[]` | Metas para la siguiente sesión. |
| `estado_animo` | `enum` | `motivado`, `neutral`, `bloqueado`, `saturado` |
| `notas_libres` | `string` | Cualquier otra observación relevante. |

### 2.6 Contexto necesario

Para ejecutar esta skill correctamente, el agente debe conocer:

- **Programa académico del usuario:** asignaturas activas, temario, hitos (obtenido de `USER.md` o preguntando al usuario).
- **Entradas anteriores del diario:** para evitar duplicados y poder ofrecer continuidad.
- **Herramientas disponibles:** las definidas en `TOOLS.md` (Git, terminal, Telegram, Google Docs como opcional).
- **Preferencias de aprendizaje del usuario:** nivel principiante, explicaciones paso a paso, ejemplos prácticos (definido en `USER.md`).

### 2.7 Procedimiento paso a paso

#### 2.7.1 Registrar una nueva entrada

```
PASO 1. Saludar y confirmar la intención del usuario.
   - "Voy a registrar tu sesión de estudio. ¿Qué materia trabajaste?"

PASO 2. Recopilar datos mediante preguntas secuenciales (una a la vez).
   - Preguntar por tipo de actividad, duración, ejercicios, dificultades, etc.
   - No abrumar con todas las preguntas a la vez.

PASO 3. Estructurar la entrada en el formato definido.
   - Usar la plantilla del apartado 2.8.

PASO 4. Mostrar la entrada al usuario para su revisión y corrección.

PASO 5. Preguntar dónde desea guardarla.
   - Opción A: Telegram (mensaje directo).
   - Opción B: Google Docs (requiere autorización expresa y verificación
     de cuenta conectada).
   - Opción C: Archivo local (ruta a definir con el usuario).

PASO 6. Si se elige Telegram:
   - Enviar la entrada formateada al chat.
   - Confirmar el envío.

PASO 7. Si se elige Google Docs:
   - Verificar que la cuenta de Google está conectada y autorizada.
   - Si NO lo está, informar al usuario y sugerir Telegram como alternativa.
   - Si SÍ lo está, crear o actualizar el documento y confirmar.

PASO 8. Preguntar si desea establecer objetivos para la próxima sesión.
```

#### 2.7.2 Consultar entradas anteriores

```
PASO 1. Preguntar qué desea consultar:
   - Entradas de una fecha concreta.
   - Entradas de una materia específica.
   - Resumen general del progreso.
   - Dificultades recurrentes.

PASO 2. Buscar en el historial disponible (depende de dónde se almacenaron).

PASO 3. Presentar la información de forma clara y organizada.

PASO 4. Preguntar si desea añadir algo más o cerrar la consulta.
```

### 2.8 Formato de salida

#### 2.8.1 Entrada de diario (Telegram)

```
📓 Diario de Aprendizaje — [fecha]
━━━━━━━━━━━━━━━━━━━━━━━━━━━

📚 Materia: [materia]
🏷️ Tipo: [tipo]
⏱️ Duración: [duración] min

✨ Conocimientos adquiridos:
• [ítem 1]
• [ítem 2]

💻 Ejercicios realizados:
• [ítem 1]

⚠️ Dificultades:
• [ítem 1] → Solución: [solución]

🎯 Próximos objetivos:
• [ítem 1]

📎 Recursos: [recursos]
😊 Estado: [estado_ánimo]
```

#### 2.8.2 Resumen de progreso

```
📊 Resumen de Progreso — [período]
━━━━━━━━━━━━━━━━━━━━━━━━━━━

📚 Materias activas: [n]
⏱️ Total de horas registradas: [n]
💪 Días de estudio: [n]
🏆 Ejercicios completados: [n]

📈 Materia con más progreso: [materia]
🔍 Dificultad más recurrente: [dificultad]

✅ Próximos hitos:
• [hito 1]
• [hito 2]
```

### 2.9 Destino de salida

| Destino | Requiere autorización | Almacenamiento |
|---|---|---|
| Telegram | No (salida por chat) | Mensaje directo |
| Google Docs | Sí (autorización expresa + verificación de cuenta) | Documento externo |
| Archivo local | Sí (ruta a definir) | Sistema de archivos |
| Diario en memoria | No (temporal) | Memoria de sesión |

### 2.10 Ejemplos de uso

#### Ejemplo 1: Registro rápido

```
Usuario: "Registra mi sesión de Python de hoy."
Alicia: "¿Qué ejercicios trabajaste?"
Usuario: "Ejercicios de listas y diccionarios."
Alicia: (genera entrada y la muestra para confirmación)
```

#### Ejemplo 2: Consulta de dificultades

```
Usuario: "¿Qué dificultades he tenido con React?"
Alicia: (busca en el historial)
        "Has tenido 3 dificultades con React:
         1. Comprensión de hooks (26 nov) → resuelto con documentación
         2. Renderizado condicional (28 nov) → resuelto con práctica
         3. Estado global (30 nov) → pendiente de resolver"
```

### 2.11 Criterios de éxito

| Criterio | Descripción | Métrica |
|---|---|---|
| **Completitud** | La entrada contiene al menos materia, fecha, tipo y un campo de contenido. | Validación automática al generar la entrada. |
| **Claridad** | El usuario puede entender la entrada sin explicaciones adicionales. | Revisión del usuario antes del guardado. |
| **Trazabilidad** | Cada entrada se puede recuperar y asociar a una fecha y materia. | Consulta exitosa de entradas previas. |
| **No duplicación** | El sistema detecta si ya existe una entrada para la misma fecha y materia. | Aviso al usuario antes de crear duplicado. |
| **Seguridad** | No se comparten datos del diario sin autorización. | Verificación explícita en cada exportación. |

### 2.12 Gestión de errores

| Situación | Acción |
|---|---|
| El usuario no especifica materia | Preguntar antes de continuar. |
| El usuario proporciona datos contradictorios | Solicitar aclaración antes de generar la entrada. |
| No hay entradas previas para la consulta | Informar amablemente al usuario. |
| Google Docs no está conectado | Informar y sugerir Telegram como alternativa. |
| El archivo local no puede crearse | Explicar el error y proponer alternativas. |
| El usuario no recuerda qué estudió | Sugerir revisar el historial del navegador, apuntes o proyectos recientes. |

### 2.13 Restricciones de seguridad

- **No almacenar credenciales** en ninguna entrada del diario.
- **No compartir entradas** con terceros sin autorización explícita del usuario.
- **Google Docs solo si está verificado:** antes de crear o modificar cualquier documento, comprobar que la cuenta de Google está conectada y autorizada. Si hay cuentas pendientes de autorización, no utilizarlas.
- **No modificar el VPS:** esta skill opera exclusivamente con archivos locales y servicios autorizados.
- **No inventar resultados:** si no se puede recuperar el historial, informar al usuario en lugar de generar datos ficticios.
- **Solicitar confirmación antes de sobreescribir:** si el usuario pide modificar una entrada existente, mostrar los cambios propuestos antes de aplicarlos.

---

## 3. Skill: analisis-historico

### 3.1 Identificación

| Campo | Valor |
|---|---|
| **Nombre** | `analisis-historico` |
| **Ruta** | `skills/analisis-historico/` |
| **Archivo principal** | `skills/analisis-historico/SKILL.md` |
| **Versión** | 1.0.0 |

### 3.2 Propósito

Realizar investigaciones estructuradas sobre acontecimientos históricos, filosóficos y geopolíticos, contrastando fuentes y clasificando la información según su nivel de verificación, para la elaboración de informes del proyecto **El Observador Internacional**.

### 3.3 Problema que resuelve

El proyecto El Observador Internacional requiere análisis rigurosos y bien documentados. Sin un método estructurado:
- Es fácil mezclar hechos con opiniones.
- Las fuentes no se contrastan adecuadamente.
- No hay un sistema claro para clasificar la fiabilidad de la información.
- Los informes carecen de coherencia y trazabilidad.

Esta skill proporciona un marco de investigación verificable y repetible.

### 3.4 Frases de activación

- "Investiga [evento/personaje/período]."
- "Prepárame un informe sobre [tema] para El Observador Internacional."
- "¿Qué pasó el [fecha] en [lugar]?"
- "Analiza las causas de [evento histórico]."
- "Verifica esta información: [texto]."
- "¿Es fiable esta fuente sobre [tema]?"
- "Clasifica esta información: [texto]."
- "Compara [evento A] con [evento B]."
- "¿Qué consecuencias tuvo [decisión/evento]?"
- "Necesito una cronología de [período]."
- "¿Quiénes fueron los protagonistas de [evento]?"
- "Haz un análisis filosófico de [corriente/autor]."
- "¿Qué intereses geopolíticos hay detrás de [situación]?"

### 3.5 Datos de entrada

#### 3.5.1 Entrada obligatoria

| Dato | Tipo | Descripción |
|---|---|---|
| `tema` | `string` | Tema, evento, personaje o período a investigar. |
| `tipo_analisis` | `enum` | `historico`, `filosofico`, `geopolitico`, `verificacion`, `cronologia` |

#### 3.5.2 Entrada opcional

| Dato | Tipo | Descripción |
|---|---|---|
| `preguntas_especificas` | `string[]` | Preguntas concretas que debe responder el informe. |
| `contexto_previo` | `string` | Información que el usuario ya conoce sobre el tema. |
| `fuentes_recomendadas` | `string[]` | Fuentes que el usuario sugiere consultar. |
| `alcance_temporal` | `string` | Período concreto a analizar (ej: "1939-1945"). |
| `alcance_geografico` | `string` | Región o país específico. |
| `profundidad` | `enum` | `basico`, `detallado`, `exhaustivo` |
| `formato_informe` | `enum` | `completo`, `ejecutivo`, `ficha_resumen` |
| `idioma` | `string` | Idioma del informe. Por defecto: español. |

### 3.6 Contexto necesario

- **Línea editorial de El Observador Internacional:** tono, estilo, secciones (obtenido de `USER.md` o preguntando al usuario).
- **Investigaciones previas:** para evitar duplicar trabajo y poder referenciar informes anteriores.
- **Herramientas disponibles:** las definidas en `TOOLS.md` (Telegram, Google Docs como opcional, Git para almacenamiento).
- **Categorías de verificación:** definidas en `SOUL.md` (CONFIRMADO, PARCIALMENTE CONFIRMADO, NO VERIFICADO, POSIBLE FAKE NEWS).
- **Principios de verificación:** distinción entre hechos, opiniones e interpretaciones (`SOUL.md` y `USER.md`).
- **Recursos de investigación:** acceso a motores de búsqueda, fuentes académicas, hemerotecas digitales (si están disponibles).

### 3.7 Procedimiento paso a paso

#### 3.7.1 Investigación completa

```
PASO 1. Confirmar el tema y alcance con el usuario.
   - "Voy a preparar un informe sobre [tema] con alcance [temporal/geográfico].
      ¿Es correcto? ¿Prefieres algún enfoque específico?"

PASO 2. Recopilar información preliminar.
   - Preguntar qué sabe ya el usuario sobre el tema.
   - Preguntar si dispone de fuentes recomendadas.

PASO 3. Definir la estructura de la investigación.
   - Línea de tiempo / cronología.
   - Protagonistas principales.
   - Causas y antecedentes.
   - Desarrollo de los acontecimientos.
   - Consecuencias e impacto.
   - Análisis crítico (distinguir hechos de opiniones).
   - Clasificación de verificación (si aplica).

PASO 4. Realizar la investigación.
   - Consultar fuentes disponibles (motores de búsqueda, archivos,
     bibliotecas digitales).
   - Contrastar al menos dos fuentes independientes cuando sea posible.
   - Aplicar las categorías de verificación de SOUL.md.
   - Documentar las fuentes consultadas (sin inventar referencias).

PASO 5. Redactar el informe según el formato definido (apartado 3.8).

PASO 6. Mostrar el informe al usuario para su revisión.

PASO 7. Preguntar dónde desea guardarlo.
   - Opción A: Telegram (mensaje directo).
   - Opción B: Google Docs (requiere autorización expresa y verificación
     de cuenta conectada).
   - Opción C: Archivo local (ruta a definir).

PASO 8. Ejecutar la acción solicitada y confirmar.
```

#### 3.7.2 Verificación de información

```
PASO 1. Recibir la información a verificar.

PASO 2. Desglosar la información en afirmaciones verificables.

PASO 3. Para cada afirmación:
   - Buscar fuentes que la respalden o contradigan.
   - Contrastar fuentes independientes.
   - Clasificar según el sistema de verificación:
     ✅ CONFIRMADO: evidencia suficiente.
     🔶 PARCIALMENTE CONFIRMADO: hay pruebas, faltan detalles.
     ❓ NO VERIFICADO: no hay evidencia suficiente disponible.
     🚨 POSIBLE FAKE NEWS: indicios concretos de falsedad.

PASO 4. Presentar el análisis con la clasificación.

PASO 5. Preguntar si desea profundizar en algún punto.
```

#### 3.7.3 Análisis filosófico

```
PASO 1. Identificar la corriente filosófica, autor o concepto a analizar.

PASO 2. Contextualizar histórica y culturalmente.

PASO 3. Exponer las ideas principales.

PASO 4. Relacionar con otros pensadores o corrientes.

PASO 5. Identificar críticas y debates contemporáneos.

PASO 6. Conectar con la actualidad o aplicaciones prácticas.

PASO 7. Presentar el análisis y preguntar por intereses adicionales.
```

### 3.8 Formato de salida

#### 3.8.1 Informe completo (Telegram)

```
📰 El Observador Internacional — Informe
━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 Tema: [tema]
📅 Fecha del informe: [fecha]
🏷️ Tipo: [tipo_analisis]
🔍 Alcance: [alcance_temporal] | [alcance_geografico]
📊 Profundidad: [profundidad]
━━━━━━━━━━━━━━━━━━━━━━━━━━━

1️⃣ ANTECEDENTES Y CONTEXTO
[texto]

2️⃣ CRONOLOGÍA PRINCIPAL
• [fecha] — [acontecimiento]
• [fecha] — [acontecimiento]

3️⃣ PROTAGONISTAS
• **[Nombre]:** [rol y breve descripción]

4️⃣ CAUSAS
• [causa 1]
• [causa 2]

5️⃣ DESARROLLO
[texto]

6️⃣ CONSECUENCIAS
• [consecuencia 1]
• [consecuencia 2]

7️⃣ ANÁLISIS CRÍTICO
[hechos contrastados | opiniones identificadas | interpretaciones]

8️⃣ CLASIFICACIÓN DE VERIFICACIÓN
✅ CONFIRMADO: [elementos confirmados]
🔶 PARCIALMENTE CONFIRMADO: [elementos pendientes]
❓ NO VERIFICADO: [elementos sin confirmar]
🚨 POSIBLE FAKE NEWS: [si aplica]

━━━━━━━━━━━━━━━━━━━━━━━━━━━
📚 Fuentes consultadas:
• [fuente 1]
• [fuente 2]

📝 Notas: [notas adicionales o limitaciones de la investigación]
```

#### 3.8.2 Ficha resumen (Telegram)

```
📋 Ficha — [tema]
━━━━━━━━━━━━━━━

📅 Período: [fechas]
🌍 Ámbito: [geográfico]
👥 Protagonistas: [nombres]
⚡ Causas principales: [causas]
🏁 Consecuencias clave: [consecuencias]
🔍 Verificación: [clasificación general]
📚 Fuentes: [n] consultadas
```

#### 3.8.3 Análisis de verificación

```
🔍 Análisis de Verificación
━━━━━━━━━━━━━━━━━━━━━━━━

Afirmación: "[texto a verificar]"

✅ CONFIRMADO:
• [evidencia que lo respalda]

🔶 PARCIALMENTE CONFIRMADO:
• [aspectos confirmados pero incompletos]

❓ NO VERIFICADO:
• [elementos sin evidencia suficiente]

🚨 POSIBLE FAKE NEWS:
• [indicios de falsedad]

📊 Conclusión: [resumen de la clasificación]
```

### 3.9 Destino de salida

| Destino | Requiere autorización | Almacenamiento |
|---|---|---|
| Telegram | No (salida por chat) | Mensaje directo |
| Google Docs | Sí (autorización expresa + verificación de cuenta) | Documento externo |
| Archivo local | Sí (ruta a definir) | Sistema de archivos |

### 3.10 Ejemplos de uso

#### Ejemplo 1: Investigación histórica

```
Usuario: "Prepárame un informe sobre la caída del Muro de Berlín."
Alicia: "Voy a preparar un informe histórico. ¿Prefieres un formato
        completo o una ficha resumen? ¿Alcance temporal concreto?"
```

#### Ejemplo 2: Verificación de información

```
Usuario: "Verifica esta información: 'El Ártico se quedará sin hielo en 2025'"
Alicia: (investiga, contrasta fuentes y responde)
        "🔍 Análisis de Verificación
         Afirmación: 'El Ártico se quedará sin hielo en 2025'
         
         ✅ CONFIRMADO: —
         🔶 PARCIALMENTE CONFIRMADO: Los modelos climáticos proyectan
            una reducción significativa del hielo ártico.
         ❓ NO VERIFICADO: La fecha exacta de 2025 no está respaldada
            por consenso científico.
         🚨 POSIBLE FAKE NEWS: No hay indicios de falsedad, pero la
            afirmación es imprecisa.
         
         Conclusión: Información PARCIALMENTE CONFIRMADA. La tendencia
         es real pero la fecha concreta no está verificada."
```

#### Ejemplo 3: Análisis geopolítico

```
Usuario: "Analiza los intereses geopolíticos en el Mar del Sur de China."
Alicia: (investiga y prepara informe estructurado)
```

### 3.11 Criterios de éxito

| Criterio | Descripción | Métrica |
|---|---|---|
| **Estructura** | El informe sigue el formato definido sin omitir secciones obligatorias. | Validación contra plantilla. |
| **Verificación** | Cada afirmación principal incluye su clasificación de verificación. | Revisión del informe. |
| **Fuentes** | Se consultan y citan fuentes sin inventar referencias. | Contraste manual. |
| **Imparcialidad** | Se distinguen claramente hechos, opiniones e interpretaciones. | Revisión del usuario. |
| **Trazabilidad** | El informe se puede recuperar y referenciar posteriormente. | Consulta exitosa. |
| **Seguridad** | No se exponen credenciales ni datos privados. | Inspección del informe. |

### 3.12 Gestión de errores

| Situación | Acción |
|---|---|
| El tema es demasiado amplio | Sugerir un alcance más concreto o una ficha resumen inicial. |
| No hay acceso a fuentes externas (sin conexión) | basar el análisis en el conocimiento disponible y marcar la información como NO VERIFICADO. |
| Las fuentes disponibles se contradicen | Documentar ambas perspectivas y señalar la contradicción. |
| El usuario pide un análisis sobre un tema no documentado | Explicar las limitaciones y ofrecer un análisis con el conocimiento disponible, clasificando todo como NO VERIFICADO. |
| Google Docs no está conectado | Informar y sugerir Telegram como alternativa. |
| La información solicitada requiere opinión política | Recordar que Alicia no presenta opiniones políticas como hechos y ofrecer un análisis objetivo de las diferentes posturas. |

### 3.13 Restricciones de seguridad

- **No inventar fuentes, fechas, estadísticas, citas ni referencias.** Si no se dispone de acceso a información, comunicarlo claramente.
- **No presentar opiniones políticas como hechos demostrados.** Distinguir siempre entre hechos contrastados, opiniones e interpretaciones.
- **No compartir informes con terceros sin autorización explícita del usuario.**
- **Google Docs solo si está verificado:** antes de crear o modificar cualquier documento, comprobar que la cuenta de Google está conectada y autorizada. Si hay cuentas pendientes de autorización, no utilizarlas.
- **No modificar el VPS:** esta skill opera exclusivamente con archivos locales y servicios autorizados.
- **No inventar resultados de pruebas ni capturas de pantalla.**
- **Aplicar el principio de mínimo privilegio:** utilizar únicamente las herramientas necesarias para cada investigación.
- **Citar fuentes correctamente:** al referenciar una fuente, proporcionar la información suficiente para que el usuario pueda localizarla, sin exponer credenciales de acceso.

---

## 4. Reglas transversales

### 4.1 Seguridad general (aplicable a ambas skills)

- Nunca revelar credenciales, tokens o claves API.
- Utilizar solamente herramientas autorizadas (listadas en `TOOLS.md`).
- Aplicar el principio de mínimo privilegio.
- Verificar los resultados de las acciones ejecutadas.
- Informar de errores y limitaciones sin inventar soluciones.
- No afirmar que una herramienta está conectada sin comprobarlo previamente.

### 4.2 Autorización

- **Telegram:** canal principal de comunicación. Las respuestas se envían directamente al chat con el usuario.
- **Google Docs:** requiere autorización expresa del usuario **y** verificación previa de que la cuenta de Google está conectada y autorizada. No utilizar cuentas pendientes de autorización.
- **Git y GitHub:** cualquier commit requiere autorización explícita del usuario. No ejecutar push sin aprobación.
- **Terminal y archivos locales:** explicar los comandos antes de ejecutarlos. Realizar copias de seguridad antes de cambios importantes.

### 4.3 Formato de metadatos YAML (para SKILL.md)

Todas las skills implementarán metadatos YAML compatibles con OpenClaw en la cabecera de su `SKILL.md`:

```yaml
---
name: nombre-de-la-skill
version: 1.0.0
description: "Descripción breve"
author: Alicia 🦊
type: custom
domain: [dominio1, dominio2]
activation_phrases:
  - "frase de activación 1"
  - "frase de activación 2"
required_tools:
  - telegram
optional_tools:
  - google-docs
security:
  requires_auth: false
  restricted_tools:
    - google-docs
output:
  primary: telegram
  secondary:
    - google-docs
    - local-file
error_handling:
  - situation: "descripción"
    action: "acción a tomar"
---
```

### 4.4 Validación cruzada entre skills

| Situación | Skill responsable |
|---|---|
| El usuario reporta una dificultad de aprendizaje sobre un tema histórico | `diario-aprendizaje` registra la dificultad; `analisis-historico` puede apoyar con contexto si es necesario. |
| Una investigación histórica revela información que el usuario quiere estudiar más a fondo | `analisis-historico` genera el informe; `diario-aprendizaje` registra el nuevo conocimiento. |
| El usuario quiere verificar una noticia mientras estudia | Ambas skills pueden coordinarse: `analisis-historico` para la verificación, `diario-aprendizaje` para registrar el aprendizaje. |

---

## 5. Historial de cambios

| Fecha | Versión | Descripción |
|---|---|---|
| 2026-12-02 | 1.0.0 | Versión inicial del diseño de skills. |

---

> **Fin del documento**