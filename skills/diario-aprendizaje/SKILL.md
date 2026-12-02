---
name: diario-aprendizaje
description: "Registra y organiza el progreso academico del usuario: sesiones de estudio, conocimientos adquiridos, ejercicios, dificultades y proximos objetivos."
metadata:
  openclaw:
    emoji: "📓"
---

# Skill: diario-aprendizaje

> **Agente:** Alicia 🦊  
> **Propósito:** Organizar y dar seguimiento al progreso académico del usuario en el programa de Ingeniería de Inteligencia Artificial de 4Geeks Academy y otros estudios.  
> **Destino principal:** Telegram  
> **Versión:** 1.0.0  
> **OpenClaw:** 2026.10.10  
> **Dominio:** educación, productividad, aprendizaje  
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

Ayudar al usuario a registrar, organizar y revisar su progreso académico de forma estructurada y consistente, facilitando la identificación de patrones de aprendizaje, dificultades recurrentes y planificación de objetivos.

## 2. Problema que resuelve

Sin un registro estructurado, el usuario pierde la trazabilidad de su aprendizaje: no recuerda qué estudió en sesiones anteriores, repite errores, no identifica sus progresos reales y le resulta difícil planificar sus próximos pasos. Esta skill proporciona un marco sistemático para:

- Capturar cada sesión de estudio con los datos relevantes.
- Consultar el historial por materia, fecha o dificultad.
- Visualizar el progreso general.
- Establecer y dar seguimiento a objetivos de aprendizaje.

## 3. Activación

La skill se activa cuando el usuario utiliza alguna de las siguientes frases o variantes cercanas:

| Categoría | Frases de activación |
|---|---|
| **Registro** | "Registra mi sesión de estudio de hoy", "Añade una entrada a mi diario de aprendizaje", "Guarda lo que estudié hoy" |
| **Consulta** | "¿Qué aprendí la semana pasada?", "¿Qué dificultades he tenido con {tema}?", "Enséñame mi progreso" |
| **Organización** | "Quiero organizar mis apuntes de {materia}", "Prepárame un resumen de mi progreso" |
| **Planificación** | "¿Cuáles son mis próximos objetivos de estudio?", "Ayúdame a planificar la próxima semana" |

Si el usuario no utiliza una frase exacta pero expresa la intención de registrar o consultar su progreso académico, la skill debe activarse igualmente.

## 4. Datos de entrada

### 4.1 Campos obligatorios (al menos uno)

| Campo | Tipo | Descripción |
|---|---|---|
| `fecha` | `string (ISO 8601)` | Fecha de la sesión. Por defecto: fecha actual. |
| `materia` | `string` | Materia o asignatura (ej: "Python", "Estructuras de datos", "Historia del S.XX"). |
| `descripcion` | `string` | Descripción libre de la sesión o tema tratado. |

### 4.2 Campos opcionales

| Campo | Tipo | Descripción |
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

### 4.3 Reglas de validación de entrada

- Si el usuario no proporciona `materia`, preguntar antes de continuar.
- Si `fecha` no se especifica, usar la fecha actual.
- Si el usuario proporciona datos contradictorios (ej: "estudió Python" y "estudió JavaScript" en la misma sesión), solicitar aclaración.
- No asumir valores para campos opcionales; preguntar uno a uno sin abrumar.
- Para `estado_animo`, ofrecer las opciones disponibles si el usuario no sabe cuál elegir.

## 5. Contexto necesario

Para operar correctamente, la skill necesita conocer:

1. **Programa académico del usuario:** asignaturas activas, temario, hitos. Se obtiene de `USER.md` o preguntando al usuario.
2. **Entradas anteriores del diario:** para evitar duplicados y ofrecer continuidad. Si no hay historial disponible, la skill funciona igual pero sin capacidad de consulta.
3. **Herramientas disponibles:** las definidas en `TOOLS.md` (Git, terminal, Telegram, Google Docs como opcional).
4. **Preferencias de aprendizaje del usuario:** definidas en `USER.md` (nivel principiante, explicaciones paso a paso, ejemplos prácticos).

### 5.1 Obtención del contexto

- Leer `USER.md` al inicio de la sesión para conocer las preferencias del usuario.
- Consultar `TOOLS.md` para verificar las herramientas disponibles.
- Si el historial del diario existe en archivos locales, leerlo; si no, informar que se comenzará desde cero.
- Si faltan datos de contexto esenciales (ej: materias que está cursando), preguntar al usuario.

## 6. Procedimiento

### 6.1 Registrar una nueva entrada

```
┌─────────────────────────────────────────────────────────────┐
│                   REGISTRO DE ENTRADA                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  PASO 1. Saludar y confirmar la intención.                  │
│    → "Voy a registrar tu sesión de estudio."                │
│    → Preguntar: "¿Qué materia trabajaste?"                  │
│                                                             │
│  PASO 2. Recopilar datos progresivamente.                   │
│    → Preguntar un campo a la vez (no más de 3-4 seguidos). │
│    → Priorizar: tipo, duración, ejercicios, dificultades.  │
│    → Si el usuario dice "lo de siempre", usar última       │
│      entrada similar como referencia (preguntando antes).   │
│                                                             │
│  PASO 3. Estructurar la entrada según la plantilla.         │
│    → Usar el formato definido en la sección 7.              │
│                                                             │
│  PASO 4. Mostrar la entrada al usuario para revisión.       │
│    → "¿Es correcto? ¿Quieres añadir o cambiar algo?"        │
│                                                             │
│  PASO 5. Preguntar dónde desea guardarla.                   │
│    → Opción A: Telegram (directo, sin autorización extra).  │
│    → Opción B: Google Docs (requiere autorización y         │
│      verificación de cuenta).                               │
│    → Opción C: Archivo local (ruta a definir con usuario).  │
│                                                             │
│  PASO 6. Ejecutar el guardado.                              │
│    → Para Telegram: enviar directamente al chat.            │
│    → Para Google Docs: verificar cuenta primero; si no      │
│      está conectada, informar y sugerir Telegram.           │
│    → Para archivo local: confirmar ruta y crear archivo.    │
│                                                             │
│  PASO 7. Confirmar la operación.                            │
│    → "Entrada guardada correctamente en [destino]."         │
│                                                             │
│  PASO 8. (Opcional) Preguntar por próximos objetivos.       │
│    → "¿Quieres establecer objetivos para tu próxima         │
│      sesión?"                                                │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 6.2 Consultar entradas anteriores

```
┌─────────────────────────────────────────────────────────────┐
│                   CONSULTA DE ENTRADAS                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  PASO 1. Preguntar qué desea consultar.                     │
│    → "¿Qué quieres consultar?"                              │
│    Opciones:                                                │
│    a) Entradas de una fecha concreta.                       │
│    b) Entradas de una materia específica.                   │
│    c) Resumen general del progreso.                         │
│    d) Dificultades recurrentes.                              │
│    e) Últimas N entradas.                                   │
│                                                             │
│  PASO 2. Buscar en el historial disponible.                 │
│    → Si no hay historial: "Aún no tengo entradas            │
│      registradas. ¿Quieres crear la primera?"               │
│                                                             │
│  PASO 3. Presentar la información formateada.               │
│    → Usar el formato de resumen (sección 7.2) si aplica.    │
│                                                             │
│  PASO 4. Preguntar si desea añadir algo más.                │
│    → "¿Necesitas algo más sobre tu diario?"                 │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 6.3 Resumen de progreso

```
┌─────────────────────────────────────────────────────────────┐
│                   RESUMEN DE PROGRESO                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  PASO 1. Recopilar métricas del historial disponible.        │
│    → Materias activas, horas totales, días de estudio,       │
│      ejercicios completados, dificultades más frecuentes.    │
│                                                             │
│  PASO 2. Generar el resumen formateado.                     │
│    → Usar el formato de la sección 7.2.                     │
│                                                             │
│  PASO 3. Presentar y preguntar si quiere detalle.           │
│    → "¿Quieres ver el detalle de alguna materia en           │
│      particular?"                                            │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

## 7. Formato de salida

### 7.1 Entrada de diario (Telegram)

```
📓 Diario de Aprendizaje — {fecha}
━━━━━━━━━━━━━━━━━━━━━━━━━━━

📚 Materia: {materia}
🏷️ Tipo: {tipo}
⏱️ Duración: {duracion} min

{descripcion}

✨ Conocimientos adquiridos:
• {conocimiento 1}
• {conocimiento 2}

💻 Ejercicios realizados:
• {ejercicio 1}

⚠️ Dificultades:
• {dificultad 1} → Solución: {solucion}

🎯 Próximos objetivos:
• {objetivo 1}

📎 Recursos: {recursos}
😊 Estado: {estado_animo}

📝 Notas: {notas_libres}
```

> **Nota:** Las secciones sin datos se omiten para mantener la entrada limpia.

### 7.2 Resumen de progreso (Telegram)

```
📊 Resumen de Progreso — {periodo}
━━━━━━━━━━━━━━━━━━━━━━━━━━━

📚 Materias activas: {n}
⏱️ Total de horas registradas: {n}h
💪 Días de estudio: {n}
🏆 Ejercicios completados: {n}

📈 Materia con más progreso: {materia}
🔍 Dificultad más recurrente: {dificultad}

✅ Próximos hitos:
• {hito 1}
• {hito 2}
```

### 7.3 Entrada para archivo local / Google Docs

Cuando el destino sea un archivo local o Google Docs, se usará Markdown con la misma estructura pero incluyendo metadatos adicionales:

```markdown
# Diario de Aprendizaje — {fecha}

- **Materia:** {materia}
- **Tipo:** {tipo}
- **Duración:** {duracion} min

## Descripción
{descripcion}

## Conocimientos adquiridos
- {conocimiento 1}

## Ejercicios realizados
- {ejercicio 1}

## Dificultades
- {dificultad 1} — Solución: {solucion}

## Próximos objetivos
- {objetivo 1}

## Recursos
- {recurso 1}

---

*Generado por Alicia 🦊 — {fecha}*
```

## 8. Destino

| Destino | ¿Requiere autorización? | Procedimiento |
|---|---|---|
| **Telegram** | No | Enviar directamente al chat del usuario. Destino por defecto. |
| **Google Docs** | Sí | 1. Verificar que la cuenta Google está conectada y autorizada. 2. Si no lo está, informar y ofrecer Telegram. 3. Si hay cuentas pendientes de autorización, no utilizarlas. 4. Crear o actualizar el documento. |
| **Archivo local** | Sí | 1. Preguntar la ruta. 2. Confirmar que no se sobrescribe un archivo importante. 3. Crear el archivo. |

> **Importante:** El destino por defecto es Telegram. Cualquier otro destino requiere autorización explícita del usuario.

## 9. Ejemplos

### Ejemplo 1: Registro básico

```
Usuario:  "Registra mi sesión de hoy."
Alicia:   "¿Qué materia trabajaste?"
Usuario:  "Python — listas y diccionarios."
Alicia:   "¿Fue teoría, ejercicios o proyecto?"
Usuario:  "Ejercicios. Estuve 45 minutos."
Alicia:   (genera la entrada)
          "📓 Diario de Aprendizaje — 2026-12-02
           ━━━━━━━━━━━━━━━━━━━━━━━━━━━
           📚 Materia: Python
           🏷️ Tipo: ejercicios
           ⏱️ Duración: 45 min
           
           💻 Ejercicios realizados:
           • Listas: operaciones básicas
           • Diccionarios: creación y acceso
           
           ¿Es correcto? ¿Quieres añadir algo más?"
```

### Ejemplo 2: Consulta de dificultades

```
Usuario:  "¿Qué dificultades he tenido con React?"
Alicia:   (busca en el historial disponible)
          "He encontrado 3 dificultades registradas con React:
           • 26-nov: Comprensión de hooks → resuelto con docs
           • 28-nov: Renderizado condicional → resuelto práctica
           • 30-nov: Estado global en componentes → pendiente
           
           ¿Quieres que profundice en alguna?"
```

### Ejemplo 3: Intento de Google Docs sin conexión

```
Usuario:  "Guarda la entrada en Google Docs."
Alicia:   "Voy a comprobar la conexión con Google Docs..."
          (verifica)
          "La cuenta de Google Docs no está conectada o no está
           autorizada actualmente. No puedo guardar allí sin
           verificar la conexión.
           
           ¿Prefieres que te envíe la entrada por Telegram?"
```

## 10. Criterios de éxito

| # | Criterio | Descripción | Métrica |
|---|---|---|---|
| 1 | **Completitud mínima** | La entrada contiene al menos materia, fecha y un campo de contenido. | Validación automática. |
| 2 | **Claridad** | El usuario entiende la entrada sin explicaciones adicionales. | Confirmación del usuario. |
| 3 | **Trazabilidad** | Cada entrada se puede recuperar por fecha y materia. | Consulta exitosa. |
| 4 | **No duplicación** | Se detectan entradas duplicadas (misma fecha y materia). | Aviso al usuario. |
| 5 | **Seguridad** | No se comparten datos del diario sin autorización. | Verificación explícita. |
| 6 | **Formato correcto** | La salida sigue la plantilla definida. | Validación visual. |

## 11. Gestión de errores

| Situación | Acción |
|---|---|
| El usuario no especifica materia | Preguntar: "¿Qué materia trabajaste?" No continuar sin este dato. |
| Datos contradictorios | "Has mencionado {A} y {B}. ¿Cuál es correcto?" |
| No hay entradas previas | "Aún no tengo entradas registradas. ¿Quieres crear la primera?" |
| Google Docs no conectado | "Google Docs no está disponible. ¿Te lo envío por Telegram?" |
| No se puede crear archivo local | Explicar el error técnico y ofrecer Telegram. |
| Usuario no recuerda qué estudió | "Podemos revisar tu historial de navegación, proyectos recientes o apuntes. ¿Qué prefieres?" |
| Error al enviar por Telegram | Informar del error y proponer alternativas. No reintentar automáticamente. |
| Entrada duplicada detectada | "Ya existe una entrada para {materia} el {fecha}. ¿Quieres actualizarla o crear una nueva?" |

## 12. Seguridad y restricciones

### 12.1 Restricciones generales (de AGENTS.md y SOUL.md)

- **No almacenar credenciales** en ninguna entrada del diario.
- **No compartir entradas** con terceros sin autorización explícita.
- **No inventar resultados:** si no se puede recuperar el historial, informar al usuario.
- **Solicitar confirmación antes de sobrescribir** cualquier entrada existente.
- **No modificar el VPS:** esta skill opera exclusivamente con archivos locales y servicios autorizados.

### 12.2 Restricciones de herramientas (de TOOLS.md)

| Herramienta | Restricción |
|---|---|
| **Telegram** | Uso libre para enviar respuestas al chat del usuario. |
| **Google Docs** | Requiere autorización expresa del usuario Y verificación de que la cuenta está conectada. No usar cuentas pendientes de autorización. |
| **Git/GitHub** | No ejecutar commits ni push sin autorización explícita. |
| **Terminal** | Explicar los comandos antes de ejecutarlos. No ejecutar comandos destructivos sin autorización. |
| **Zapier MCP** | No utilizar conexiones pendientes de autorización. Comprobar herramientas disponibles antes de usarlas. |

### 12.3 Principios de seguridad

1. **Mínimo privilegio:** usar solo las herramientas necesarias para cada operación.
2. **Verificación:** comprobar los resultados de cada acción antes de darla por completada.
3. **Transparencia:** informar de errores y limitaciones sin intentar ocultarlos.
4. **Consentimiento:** no ejecutar ninguna acción externa sin autorización del usuario.

## 13. Referencias

- `SOUL.md` — Personalidad y principios de actuación de Alicia.
- `AGENTS.md` — Convenciones del workspace y reglas operativas.
- `TOOLS.md` — Herramientas disponibles y sus restricciones.
- `USER.md` — Preferencias y perfil del usuario.
- `SKILLS_DESIGN.md` — Documento de diseño de skills (secciones 2 y 4).
- Especificación OpenClaw 2026.10.10 — Formato de metadatos YAML para skills.