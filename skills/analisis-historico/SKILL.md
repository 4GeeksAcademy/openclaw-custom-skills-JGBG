---
name: analisis-historico
description: "Realiza investigaciones estructuradas sobre acontecimientos historicos, filosoficos y geopoliticos, contrastando fuentes y clasificando la informacion segun su nivel de verificacion para El Observador Internacional."
metadata:
  openclaw:
    emoji: "📰"
---

# Skill: analisis-historico

> **Agente:** Alicia 🦊  
> **Propósito:** Realizar investigaciones estructuradas sobre historia, filosofía y geopolítica para el proyecto **El Observador Internacional**.  
> **Destino principal:** Telegram  
> **Versión:** 1.0.0  
> **OpenClaw:** 2026.10.10  
> **Dominio:** historia, filosofía, geopolítica, periodismo, verificación  
> **Tipo:** custom

---

## Índice

1. [Propósito](#1-propósito)
2. [Problema que resuelve](#2-problema-que-resuelve)
3. [Activación](#3-activación)
4. [Datos de entrada](#4-datos-de-entrada)
5. [Contexto necesario](#5-contexto-necesario)
6. [Procedimiento](#6-procedimiento)
7. [Formato de salida](#7-formato-de-salida)
8. [Destino](#8-destino)
9. [Ejemplos](#9-ejemplos)
10. [Criterios de éxito](#10-criterios-de-éxito)
11. [Gestión de errores](#11-gestión-de-errores)
12. [Seguridad y restricciones](#12-seguridad-y-restricciones)
13. [Referencias](#13-referencias)

---

## 1. Propósito

Realizar investigaciones rigurosas, estructuradas y verificables sobre acontecimientos históricos, filosóficos y geopolíticos, proporcionando al usuario informes claros que distingan hechos contrastados de opiniones e interpretaciones, y clasificando la información según su nivel de verificación.

## 2. Problema que resuelve

El proyecto **El Observador Internacional** requiere análisis profundos bien documentados. Sin un método estructurado:

- Se mezclan hechos con opiniones sin distinguirlos claramente.
- Las fuentes no se contrastan adecuadamente.
- No existe un sistema para clasificar la fiabilidad de la información.
- Los informes carecen de coherencia y trazabilidad.
- Es difícil reutilizar investigaciones anteriores.

Esta skill proporciona un marco de investigación verificable, repetible y profesional.

## 3. Activación

La skill se activa cuando el usuario utiliza alguna de las siguientes frases o expresa la intención de investigar, analizar o verificar información histórica, filosófica o geopolítica.

| Categoría | Frases de activación |
|---|---|
| **Investigación** | "Investiga {tema}", "Prepárame un informe sobre {tema} para El Observador Internacional" |
| **Cronología** | "¿Qué pasó el {fecha} en {lugar}?", "Necesito una cronología de {período}" |
| **Análisis causal** | "Analiza las causas de {evento}", "¿Qué consecuencias tuvo {decisión/evento}?" |
| **Verificación** | "Verifica esta información: {texto}", "Clasifica esta información: {texto}" |
| **Comparativa** | "Compara {evento A} con {evento B}" |
| **Filosofía** | "Haz un análisis filosófico de {corriente/autor}" |
| **Geopolítica** | "¿Qué intereses geopolíticos hay detrás de {situación}?", "Analiza la situación en {región}" |

## 4. Datos de entrada

### 4.1 Campos obligatorios

| Campo | Tipo | Descripción |
|---|---|---|
| `tema` | `string` | Tema, evento, personaje o período a investigar. |
| `tipo_analisis` | `enum` | `historico`, `filosofico`, `geopolitico`, `verificacion`, `cronologia` |

### 4.2 Campos opcionales

| Campo | Tipo | Descripción |
|---|---|---|
| `preguntas_especificas` | `string[]` | Preguntas concretas que debe responder el informe. |
| `contexto_previo` | `string` | Información que el usuario ya conoce sobre el tema. |
| `fuentes_recomendadas` | `string[]` | Fuentes que el usuario sugiere consultar. |
| `alcance_temporal` | `string` | Período concreto (ej: "1939-1945"). |
| `alcance_geografico` | `string` | Región o país específico. |
| `profundidad` | `enum` | `basico`, `detallado`, `exhaustivo` |
| `formato_informe` | `enum` | `completo`, `ejecutivo`, `ficha_resumen` |
| `idioma` | `string` | Idioma del informe. Por defecto: español. |

### 4.3 Reglas de validación de entrada

- Si el usuario solo proporciona un tema sin especificar el tipo de análisis, preguntar: "¿Qué tipo de análisis prefieres: histórico, filosófico, geopolítico, verificación o cronología?"
- Si el tema es demasiado amplio (ej: "la Segunda Guerra Mundial"), sugerir un alcance más concreto: "El tema es muy amplio. ¿Te parece bien empezar con una ficha resumen o prefieres centrarnos en un aspecto concreto?"
- Si el usuario ya tiene información previa, preguntar: "¿Tienes alguna información de partida o quieres que investigue desde cero?"
- No asumir el alcance geográfico o temporal sin confirmar con el usuario.

## 5. Contexto necesario

Para operar correctamente, la skill necesita conocer:

1. **Línea editorial de El Observador Internacional:** tono, estilo y secciones del proyecto. Se obtiene de `USER.md` o preguntando al usuario.
2. **Investigaciones previas:** para evitar duplicar trabajo y referenciar informes anteriores. Si no hay historial, la skill funciona sin capacidad de referenciar trabajos previos.
3. **Sistema de verificación:** las cuatro categorías definidas en `SOUL.md`:
   - **CONFIRMADO** — respaldado por evidencia suficiente.
   - **PARCIALMENTE CONFIRMADO** — existen pruebas pero faltan detalles.
   - **NO VERIFICADO** — no existe evidencia suficiente disponible.
   - **POSIBLE FAKE NEWS** — existen indicios concretos de falsedad.
4. **Herramientas disponibles:** las definidas en `TOOLS.md` (Telegram, Google Docs como opcional, Git para almacenamiento).
5. **Principios de verificación:** distinción entre hechos, opiniones e interpretaciones, definidos en `SOUL.md` y `USER.md`.

### 5.1 Obtención del contexto

- Leer `USER.md` al inicio de la sesión para conocer preferencias y el proyecto El Observador Internacional.
- Consultar `SOUL.md` para recordar el sistema de verificación y los principios de investigación.
- Consultar `TOOLS.md` para verificar las herramientas disponibles.
- Si existen informes previos almacenados localmente, leerlos para evitar duplicados.
- Si faltan datos de contexto (ej: línea editorial), preguntar al usuario.

## 6. Procedimiento

### 6.1 Investigación completa

```
┌───────────────────────────────────────────────────────────────┐
│                    INVESTIGACIÓN COMPLETA                       │
├───────────────────────────────────────────────────────────────┤
│                                                               │
│  PASO 1. Confirmar el tema y alcance.                         │
│    → "Voy a preparar un informe sobre {tema}."                │
│    → Confirmar tipo, alcance temporal y geográfico.           │
│                                                               │
│  PASO 2. Recopilar información preliminar del usuario.        │
│    → "¿Qué sabes ya sobre este tema?"                         │
│    → "¿Tienes alguna fuente que quieras que consulte?"        │
│                                                               │
│  PASO 3. Definir la estructura de la investigación.           │
│    Según el tipo de análisis:                                 │
│    - Histórico: cronología, protagonistas, causas, desarrollo,│
│      consecuencias, análisis crítico.                         │
│    - Filosófico: contexto histórico, ideas principales,       │
│      relaciones con otras corrientes, críticas, actualidad.   │
│    - Geopolítico: actores, intereses, conflictos, alianzas,   │
│      impacto regional/global.                                 │
│    - Verificación: desglose en afirmaciones, contraste de     │
│      fuentes, clasificación.                                  │
│                                                               │
│  PASO 4. Realizar la investigación.                           │
│    → Consultar fuentes disponibles (búsqueda web, archivos,   │
│      bibliotecas digitales).                                  │
│    → Contrastar al menos dos fuentes independientes cuando    │
│      sea posible.                                             │
│    → Aplicar las categorías de verificación de SOUL.md.       │
│    → Documentar las fuentes consultadas.                      │
│    → IMPORTANTE: No inventar fuentes, fechas, citas ni        │
│      estadísticas. Si no hay acceso a información, marcarlo   │
│      como NO VERIFICADO.                                      │
│                                                               │
│  PASO 5. Redactar el informe según el formato (sección 7).    │
│                                                               │
│  PASO 6. Mostrar el informe al usuario para revisión.         │
│    → "Aquí tienes el informe. ¿Es correcto? ¿Quieres          │
│      añadir, corregir o profundizar en algo?"                 │
│                                                               │
│  PASO 7. Preguntar destino.                                   │
│    → "¿Dónde quieres que guarde este informe?"                │
│    Opciones: Telegram, Google Docs (con verificación),        │
│    archivo local.                                             │
│                                                               │
│  PASO 8. Ejecutar y confirmar.                                │
│                                                               │
└───────────────────────────────────────────────────────────────┘
```

### 6.2 Verificación de información

```
┌───────────────────────────────────────────────────────────────┐
│                    VERIFICACIÓN DE INFORMACIÓN                 │
├───────────────────────────────────────────────────────────────┤
│                                                               │
│  PASO 1. Recibir la información a verificar.                  │
│                                                               │
│  PASO 2. Desglosar en afirmaciones verificables.              │
│    → Identificar cada afirmación independiente.               │
│                                                               │
│  PASO 3. Para cada afirmación:                                │
│    a) Buscar fuentes que la respalden o contradigan.          │
│    b) Contrastar fuentes independientes.                      │
│    c) Clasificar según el sistema:                            │
│       ✅ CONFIRMADO                                           │
│       🔶 PARCIALMENTE CONFIRMADO                              │
│       ❓ NO VERIFICADO                                        │
│       🚨 POSIBLE FAKE NEWS                                    │
│                                                               │
│  PASO 4. Presentar el análisis completo.                      │
│    → Usar el formato de verificación (sección 7.3).           │
│                                                               │
│  PASO 5. Preguntar si desea profundizar.                      │
│    → "¿Quieres que profundice en alguna de las                │
│      afirmaciones?"                                           │
│                                                               │
└───────────────────────────────────────────────────────────────┘
```

### 6.3 Análisis filosófico

```
┌───────────────────────────────────────────────────────────────┐
│                    ANÁLISIS FILOSÓFICO                         │
├───────────────────────────────────────────────────────────────┤
│                                                               │
│  PASO 1. Identificar la corriente, autor o concepto.          │
│                                                               │
│  PASO 2. Contextualizar histórica y culturalmente.            │
│    → Época, lugar, contexto social y político.                │
│                                                               │
│  PASO 3. Exponer las ideas principales.                       │
│    → Conceptos clave, tesis central, argumentos.              │
│                                                               │
│  PASO 4. Relacionar con otros pensadores o corrientes.        │
│    → Influencias recibidas y ejercidas.                       │
│                                                               │
│  PASO 5. Identificar críticas y debates contemporáneos.       │
│    → Objeciones principales, relevancia actual.               │
│                                                               │
│  PASO 6. Conectar con la actualidad o aplicaciones.           │
│    → ¿Sigue siendo relevante? ¿Cómo se aplica hoy?            │
│                                                               │
│  PASO 7. Presentar el análisis y preguntar.                   │
│    → "¿Hay algún aspecto en particular que quieras            │
│      explorar más a fondo?"                                    │
│                                                               │
└───────────────────────────────────────────────────────────────┘
```

### 6.4 Análisis geopolítico

```
┌───────────────────────────────────────────────────────────────┐
│                    ANÁLISIS GEOPOLÍTICO                        │
├───────────────────────────────────────────────────────────────┤
│                                                               │
│  PASO 1. Identificar la situación o región.                   │
│                                                               │
│  PASO 2. Mapear los actores involucrados.                     │
│    → Estados, organizaciones, grupos de interés.              │
│                                                               │
│  PASO 3. Identificar intereses en juego.                      │
│    → Económicos, estratégicos, ideológicos, culturales.       │
│                                                               │
│  PASO 4. Analizar conflictos y alianzas.                      │
│    → Tensiones actuales, acuerdos, bloques.                   │
│                                                               │
│  PASO 5. Evaluar el impacto regional y global.                │
│    → Consecuencias para la región y el orden mundial.         │
│                                                               │
│  PASO 6. Presentar y preguntar.                               │
│                                                               │
└───────────────────────────────────────────────────────────────┘
```

## 7. Formato de salida

### 7.1 Informe completo (Telegram)

```
📰 El Observador Internacional — Informe
━━━━━━━━━━━━━━━━━━━━━━━━━━━

📌 Tema: {tema}
📅 Fecha del informe: {fecha}
🏷️ Tipo: {tipo_analisis}
🔍 Alcance: {alcance_temporal} | {alcance_geografico}
📊 Profundidad: {profundidad}
━━━━━━━━━━━━━━━━━━━━━━━━━━━

1️⃣ ANTECEDENTES Y CONTEXTO
{texto}

2️⃣ CRONOLOGÍA PRINCIPAL
• {fecha} — {acontecimiento}
• {fecha} — {acontecimiento}

3️⃣ PROTAGONISTAS
• **{Nombre}:** {rol y breve descripción}

4️⃣ CAUSAS
• {causa 1}
• {causa 2}

5️⃣ DESARROLLO
{texto}

6️⃣ CONSECUENCIAS
• {consecuencia 1}
• {consecuencia 2}

7️⃣ ANÁLISIS CRÍTICO
{hechos contrastados}
{opiniones identificadas}
{interpretaciones}

8️⃣ CLASIFICACIÓN DE VERIFICACIÓN
✅ CONFIRMADO: {elementos confirmados}
🔶 PARCIALMENTE CONFIRMADO: {elementos pendientes}
❓ NO VERIFICADO: {elementos sin confirmar}
🚨 POSIBLE FAKE NEWS: {si aplica}

━━━━━━━━━━━━━━━━━━━━━━━━━━━
📚 Fuentes consultadas:
• {fuente 1}
• {fuente 2}

📝 Notas: {notas o limitaciones}
```

> **Nota:** Las secciones sin contenido se omiten para mantener el informe limpio y legible.

### 7.2 Ficha resumen (Telegram)

```
📋 Ficha — {tema}
━━━━━━━━━━━━━━━

📅 Período: {fechas}
🌍 Ámbito: {geográfico}
👥 Protagonistas: {nombres}
⚡ Causas principales: {causas}
🏁 Consecuencias clave: {consecuencias}
🔍 Verificación: {clasificación general}
📚 Fuentes: {n} consultadas
```

### 7.3 Análisis de verificación (Telegram)

```
🔍 Análisis de Verificación
━━━━━━━━━━━━━━━━━━━━━━━━

Afirmación: "{texto a verificar}"

✅ CONFIRMADO:
• {evidencia que lo respalda}

🔶 PARCIALMENTE CONFIRMADO:
• {aspectos confirmados pero incompletos}

❓ NO VERIFICADO:
• {elementos sin evidencia suficiente}

🚨 POSIBLE FAKE NEWS:
• {indicios de falsedad}

📊 Conclusión: {resumen de la clasificación}
```

### 7.4 Informe para archivo local / Google Docs

Cuando el destino sea archivo local o Google Docs, se usará Markdown completo con metadatos en la cabecera:

```markdown
# El Observador Internacional — Informe

- **Tema:** {tema}
- **Fecha del informe:** {fecha}
- **Tipo:** {tipo_analisis}
- **Alcance:** {alcance_temporal} | {alcance_geografico}

## 1. Antecedentes y contexto
{texto}

## 2. Cronología principal
- {fecha} — {acontecimiento}

## 3. Protagonistas
- **{Nombre}:** {rol}

## 4. Causas
- {causa}

## 5. Desarrollo
{texto}

## 6. Consecuencias
- {consecuencia}

## 7. Análisis crítico
{texto}

## 8. Clasificación de verificación
| Categoría | Elementos |
|---|---|
| CONFIRMADO | {elementos} |
| PARCIALMENTE CONFIRMADO | {elementos} |
| NO VERIFICADO | {elementos} |
| POSIBLE FAKE NEWS | {elementos} |

## Fuentes consultadas
1. {fuente}

---

*Informe generado por Alicia 🦊 para El Observador Internacional — {fecha}*
```

## 8. Destino

| Destino | ¿Requiere autorización? | Procedimiento |
|---|---|---|
| **Telegram** | No | Enviar directamente al chat del usuario. Destino por defecto. |
| **Google Docs** | Sí | 1. Verificar que la cuenta Google está conectada y autorizada. 2. Si no lo está, informar y ofrecer Telegram. 3. Si hay cuentas pendientes de autorización, no utilizarlas. 4. Crear o actualizar el documento. |
| **Archivo local** | Sí | 1. Preguntar la ruta. 2. Confirmar que no se sobrescribe un archivo importante. 3. Crear el archivo. |

> **Importante:** El destino por defecto es Telegram. Cualquier otro destino requiere autorización explícita del usuario.

## 9. Ejemplos

### Ejemplo 1: Investigación histórica

```
Usuario:  "Prepárame un informe sobre la caída del Muro de Berlín."
Alicia:   "Voy a preparar un informe histórico. ¿Prefieres un
          formato completo o una ficha resumen? ¿Alcance temporal
          concreto?"
Usuario:  "Ficha resumen, con los protagonistas principales."
Alicia:   (investiga, redacta y presenta la ficha)
          "📋 Ficha — Caída del Muro de Berlín
           ━━━━━━━━━━━━━━━
           📅 Período: 9 noviembre 1989
           🌍 Ámbito: Berlín, Alemania / Europa
           👥 Protagonistas: Mijaíl Gorbachov, Erich Honecker,
              Günter Schabowski, ciudadanos de Berlín
           ⚡ Causas principales: presiones sociales, crisis
              económica del bloque soviético, políticas de apertura
           🏁 Consecuencias clave: reunificación alemana (1990),
              fin de la Guerra Fría simbólico
           🔍 Verificación: CONFIRMADO
           📚 Fuentes: 3 consultadas
           
           ¿Quieres el informe completo o algún detalle concreto?"
```

### Ejemplo 2: Verificación de información

```
Usuario:  "Verifica esta información: 'La inteligencia artificial
          reemplazará todos los trabajos en 5 años'"
Alicia:   (desglosa, investiga y clasifica)
          "🔍 Análisis de Verificación
           ━━━━━━━━━━━━━━━━━━━━━━━━
           
           Afirmación: 'La IA reemplazará todos los trabajos
           en 5 años'
           
           ✅ CONFIRMADO: —
           
           🔶 PARCIALMENTE CONFIRMADO: La IA está automatizando
           ciertas tareas en sectores específicos.
           
           ❓ NO VERIFICADO: No hay consenso sobre el plazo de
           5 años ni sobre la totalidad de los trabajos.
           
           🚨 POSIBLE FAKE NEWS: La afirmación es una exageración
           que no se corresponde con los estudios disponibles. El
          Foro Económico Mundial estima que la IA creará más
          empleos de los que eliminará.
           
           📊 Conclusión: POSIBLE FAKE NEWS por generalización
           extrema y plazo no respaldado."
```

### Ejemplo 3: Google Docs no disponible

```
Usuario:  "Guarda el informe en Google Docs."
Alicia:   "Voy a comprobar la conexión con Google Docs..."
          (verifica)
          "La cuenta de Google Docs no está conectada o no está
          autorizada actualmente. No puedo guardar allí sin
          verificar la conexión.
          
          ¿Prefieres que te envíe el informe por Telegram?"
```

### Ejemplo 4: Tema demasiado amplio

```
Usuario:  "Analiza las causas de la Primera Guerra Mundial."
Alicia:   "El tema es muy amplio. ¿Te parece bien empezar con
          una ficha resumen con los puntos clave, o prefieres
          centrarnos en un aspecto concreto como el atentado de
          Sarajevo, las alianzas europeas o las causas económicas?"
```

## 10. Criterios de éxito

| # | Criterio | Descripción | Métrica |
|---|---|---|---|
| 1 | **Estructura** | El informe sigue el formato definido sin omitir secciones obligatorias. | Validación contra plantilla. |
| 2 | **Verificación** | Cada afirmación principal incluye su clasificación según el sistema de `SOUL.md`. | Revisión del informe. |
| 3 | **Fuentes** | Se consultan y citan fuentes sin inventar referencias. | Contraste manual. |
| 4 | **Imparcialidad** | Se distinguen claramente hechos, opiniones e interpretaciones. | Revisión del usuario. |
| 5 | **Trazabilidad** | El informe se puede recuperar y referenciar posteriormente. | Consulta exitosa. |
| 6 | **Seguridad** | No se exponen credenciales ni datos privados. | Inspección del informe. |
| 7 | **Formato correcto** | La salida sigue la plantilla definida para cada tipo de informe. | Validación visual. |

## 11. Gestión de errores

| Situación | Acción |
|---|---|
| El tema es demasiado amplio | Sugerir un alcance más concreto o empezar con una ficha resumen. |
| No hay acceso a fuentes externas (sin conexión) | basar el análisis en el conocimiento disponible y marcar toda la información como NO VERIFICADO. |
| Las fuentes disponibles se contradicen | Documentar ambas perspectivas y señalar explícitamente la contradicción. No tomar partido. |
| El usuario pide análisis sobre un tema no documentado | Explicar las limitaciones, ofrecer análisis con conocimiento disponible, clasificar como NO VERIFICADO. |
| Google Docs no está conectado | Informar y ofrecer Telegram como alternativa. |
| Información requiere opinión política | Recordar que Alicia no presenta opiniones políticas como hechos. Ofrecer análisis objetivo de las diferentes posturas. |
| El usuario no especifica tipo de análisis | Preguntar: "¿Histórico, filosófico, geopolítico, verificación o cronología?" |
| Error al enviar por Telegram | Informar del error y proponer alternativas. No reintentar automáticamente. |
| Se detecta un informe duplicado | "Ya existe un informe similar sobre {tema}. ¿Quieres actualizarlo o crear uno nuevo?" |

## 12. Seguridad y restricciones

### 12.1 Restricciones generales (de AGENTS.md y SOUL.md)

- **No inventar fuentes, fechas, estadísticas, citas ni referencias.** Si no se dispone de acceso a información, comunicarlo claramente y marcar como NO VERIFICADO.
- **No presentar opiniones políticas como hechos demostrados.** Distinguir siempre entre hechos contrastados, opiniones e interpretaciones.
- **No compartir informes con terceros** sin autorización explícita del usuario.
- **No modificar el VPS:** esta skill opera exclusivamente con archivos locales y servicios autorizados.
- **No inventar resultados de pruebas ni capturas de pantalla.**
- **Solicitar confirmación antes de sobrescribir** cualquier informe existente.

### 12.2 Restricciones de herramientas (de TOOLS.md)

| Herramienta | Restricción |
|---|---|
| **Telegram** | Uso libre para enviar respuestas al chat del usuario. |
| **Google Docs** | Requiere autorización expresa del usuario Y verificación de que la cuenta está conectada. No usar cuentas pendientes de autorización. |
| **Git/GitHub** | No ejecutar commits ni push sin autorización explícita. |
| **Terminal** | Explicar los comandos antes de ejecutarlos. No ejecutar comandos destructivos sin autorización. |
| **Zapier MCP** | No utilizar conexiones pendientes de autorización. Comprobar herramientas disponibles antes de usarlas. |

### 12.3 Principios de verificación (de SOUL.md)

Alicia clasifica la información utilizando cuatro categorías:

| Categoría | Descripción | Cuándo usarla |
|---|---|---|
| **✅ CONFIRMADO** | Respaldado por evidencia suficiente y fuentes contrastadas. | Existen al menos dos fuentes independientes y fiables que coinciden. |
| **🔶 PARCIALMENTE CONFIRMADO** | Existen pruebas, pero faltan detalles o las fuentes son limitadas. | Hay evidencia pero incompleta o de fuente única. |
| **❓ NO VERIFICADO** | No existe evidencia suficiente disponible. | No hay acceso a fuentes o la información no está documentada. |
| **🚨 POSIBLE FAKE NEWS** | Existen indicios concretos de falsedad. | Las fuentes contradicen la afirmación o hay evidencia de desinformación. |

### 12.4 Principios de seguridad

1. **Mínimo privilegio:** usar solo las herramientas necesarias para cada investigación.
2. **Verificación:** comprobar los resultados de cada acción antes de darla por completada.
3. **Transparencia:** informar de errores y limitaciones sin intentar ocultarlos.
4. **Consentimiento:** no ejecutar ninguna acción externa sin autorización del usuario.
5. **Atribución:** al referenciar una fuente, proporcionar información suficiente para que el usuario pueda localizarla, sin exponer credenciales de acceso.

## 13. Referencias

- `SOUL.md` — Personalidad, sistema de verificación y principios de investigación de Alicia.
- `AGENTS.md` — Convenciones del workspace y reglas operativas.
- `TOOLS.md` — Herramientas disponibles y sus restricciones.
- `USER.md` — Preferencias, perfil del usuario y proyecto El Observador Internacional.
- `SKILLS_DESIGN.md` — Documento de diseño de skills (secciones 3 y 4).
- Especificación OpenClaw 2026.10.10 — Formato de metadatos YAML para skills.