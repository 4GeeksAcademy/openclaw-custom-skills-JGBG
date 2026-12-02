# Alicia 🦊 — OpenClaw Custom Skills

> **Asistente personal de inteligencia artificial basado en OpenClaw**  
> Especializado en organización académica, investigación histórica, filosófica y geopolítica.

---

## 📋 Tabla de contenidos

1. [Descripción del proyecto](#descripción-del-proyecto)
2. [Estructura del repositorio](#estructura-del-repositorio)
3. [Requisitos y limitaciones](#requisitos-y-limitaciones)
4. [Instalación de las skills](#instalación-de-las-skills)
5. [Skills personalizadas](#skills-personalizadas)
6. [Pruebas de las skills](#pruebas-de-las-skills)
7. [Transferencia al VPS](#transferencia-al-vps)
8. [Seguridad y privacidad](#seguridad-y-privacidad)
9. [Licencia](#licencia)

---

## Descripción del proyecto

**Alicia 🦊** es un agente de inteligencia artificial basado en **OpenClaw** diseñado para:

- **Organizar el progreso académico** del usuario en el programa de Ingeniería de Inteligencia Artificial de 4Geeks Academy.
- **Realizar investigaciones estructuradas** sobre historia, filosofía y geopolítica para el proyecto **El Observador Internacional**.
- **Verificar información** clasificándola según su nivel de fiabilidad (CONFIRMADO, PARCIALMENTE CONFIRMADO, NO VERIFICADO, POSIBLE FAKE NEWS).
- Actuar como asistente personal en programación, productividad y aprendizaje continuo.

El proyecto se ejecuta sobre **OpenClaw v2026.10.10** y está alojado en un **VPS** con las skills ubicadas en el directorio de trabajo del agente.

---

## Estructura del repositorio

```
openclaw-custom-skills-JGBG/
│
├── 📄 IDENTITY.md              # Identidad del agente (nombre, principios, especialidades)
├── 📄 SOUL.md                  # Personalidad, estilo de comunicación y metodología
├── 📄 AGENTS.md                # Convenciones del workspace y reglas operativas
├── 📄 USER.md                  # Perfil de usuario y directivas activas
├── 📄 TOOLS.md                 # Herramientas disponibles y sus restricciones
├── 📄 SKILLS_DESIGN.md         # Diseño detallado de las skills personalizadas
│
├── 📄 README.md                # Este archivo — documentación del proyecto
├── 📄 .gitignore               # Reglas de ignorado para Git
│
├── 📂 skills/
│   ├── 📂 diario-aprendizaje/          # Skill de organización académica
│   │   └── 📄 SKILL.md                 # Instrucciones detalladas de la skill
│   │
│   └── 📂 analisis-historico/          # Skill de investigación y verificación
│       └── 📄 SKILL.md                 # Instrucciones detalladas de la skill
│
├── 📂 evidencias/              # Capturas reales de prueba (pendientes)
│   └── 📄 .gitkeep
│
└── 📄 ... (otros archivos de configuración de OpenClaw en el VPS)
```

### Archivos de configuración del agente

| Archivo | Propósito | ¿Modificable? |
|---|---|---|
| `IDENTITY.md` | Define quién es Alicia, sus principios y especialidades | ❌ Fijo |
| `SOUL.md` | Personalidad, tono, metodología de trabajo y verificación | ❌ Fijo |
| `AGENTS.md` | Convenciones del workspace, red lines, memoria y herramientas | ❌ Fijo |
| `USER.md` | Perfil del usuario, preferencias y directivas activas | ❌ Fijo |
| `TOOLS.md` | Catálogo de herramientas y sus restricciones de uso | ❌ Fijo |
| `SKILLS_DESIGN.md` | Diseño y especificación de las skills personalizadas | ✅ Documento de diseño |

---

## Requisitos y limitaciones

### Requisitos del sistema

- **OpenClaw** v2026.10.10 o superior
- **Acceso a Telegram** (canal principal de comunicación)
- **Git** para control de versiones
- Opcional: **Google Docs** (requiere autenticación y autorización expresa)
- Opcional: **Zapier MCP** (requiere conexiones autorizadas previamente)

### Limitaciones conocidas

| Limitación | Detalle |
|---|---|
| **Sin acceso a internet** | Las skills funcionan con el conocimiento disponible. La información no verificada se marca como NO VERIFICADO. |
| **Google Docs no autenticado** | No se puede usar como destino hasta que la cuenta esté conectada y autorizada. Se usará Telegram como alternativa. |
| **Sin conexión al VPS desde Codespaces** | La transferencia de skills requiere SCP u otro mecanismo manual. |
| **Sin capturas de prueba** | Las evidencias son capturas reales pendientes de ejecución. No se fabrican resultados. |
| **Sin push automático** | Los cambios en Git requieren autorización explícita del usuario. |

---

## Instalación de las skills

### 1. Clonar el repositorio en el VPS

```bash
# En el VPS, clonar o actualizar el repositorio
git clone https://github.com/4GeeksAcademy/openclaw-custom-skills-JGBG.git ~/openclaw-custom-skills-JGBG
# O, si ya existe:
cd ~/openclaw-custom-skills-JGBG && git pull
```

### 2. Configurar el directorio de skills de OpenClaw

OpenClaw descubre las skills en directorios específicos. Hay dos opciones:

#### Opción A: Copiar al directorio de skills del agente

```bash
# Copiar las skills al directorio de skills del agente OpenClaw
cp -r ~/openclaw-custom-skills-JGBG/skills/* ~/.openclaw/agents/<agent-id>/skills/
```

#### Opción B: Usar un enlace simbólico

```bash
# Crear enlace simbólico desde el directorio de skills de OpenClaw
ln -s ~/openclaw-custom-skills-JGBG/skills/diario-aprendizaje ~/.openclaw/agents/<agent-id>/skills/
ln -s ~/openclaw-custom-skills-JGBG/skills/analisis-historico ~/.openclaw/agents/<agent-id>/skills/
```

### 3. Verificar que OpenClaw reconoce las skills

```bash
# Listar skills disponibles
openclaw skills list

# Ver información detallada de una skill
openclaw skills info diario-aprendizaje
openclaw skills info analisis-historico

# Verificar el estado de carga de las skills
openclaw skills check
```

> **Salida esperada:** ambas skills deben aparecer en la lista con estado `ready` o `eligible`. Si no aparecen, revisar que la ruta de skills esté correctamente configurada en `~/.openclaw/openclaw.json` (`skills.load.extraDirs`).

### 4. Verificar los metadatos

```bash
# Verificar que OpenClaw lee correctamente el frontmatter
openclaw skills info diario-aprendizaje --json
openclaw skills info analisis-historico --json
```

---

## Skills personalizadas

### 📓 `diario-aprendizaje`

**Propósito:** Registrar y organizar el progreso académico del usuario.

| Aspecto | Descripción |
|---|---|
| **Activación** | "Registra mi sesión de estudio", "Añade una entrada a mi diario", "¿Qué aprendí la semana pasada?" |
| **Entrada mínima** | Materia + descripción o fecha |
| **Campos** | Tipo, duración, conocimientos, ejercicios, dificultades, objetivos, estado de ánimo |
| **Procedimiento** | Recopilar datos → estructurar entrada → mostrar → preguntar destino → guardar |
| **Destino** | Telegram (principal), Google Docs (opcional con verificación), archivo local |
| **Salida** | Entrada formateada con iconos o resumen de progreso |
| **Ejemplos** | 3 casos de uso en `SKILL.md` |

**Procedimiento resumido:**

1. El usuario solicita registrar una sesión.
2. Alicia pregunta los datos necesarios uno a uno.
3. Muestra la entrada para confirmación.
4. Pregunta dónde guardarla (Telegram por defecto).
5. Guarda y confirma la operación.

### 📰 `analisis-historico`

**Propósito:** Realizar investigaciones estructuradas sobre historia, filosofía y geopolítica.

| Aspecto | Descripción |
|---|---|
| **Activación** | "Investiga {tema}", "Prepárame un informe para El Observador Internacional", "Verifica esta información" |
| **Entrada mínima** | Tema + tipo de análisis |
| **Tipos de análisis** | Histórico, filosófico, geopolítico, verificación, cronología |
| **Profundidad** | Básico, detallado, exhaustivo |
| **Formato de salida** | Informe completo, ficha resumen, análisis de verificación |
| **Destino** | Telegram (principal), Google Docs (opcional con verificación), archivo local |
| **Clasificación** | ✅ CONFIRMADO / 🔶 PARCIALMENTE CONFIRMADO / ❓ NO VERIFICADO / 🚨 POSIBLE FAKE NEWS |
| **Ejemplos** | 4 casos de uso en `SKILL.md` |

**Procedimiento resumido:**

1. El usuario solicita una investigación o verificación.
2. Alicia confirma el tema, alcance y tipo de análisis.
3. Realiza la investigación (contrasta fuentes, aplica clasificación).
4. Redacta el informe en el formato correspondiente.
5. Muestra para revisión, pregunta destino, guarda y confirma.

---

## Pruebas de las skills

Las pruebas están **pendientes de ejecución** y se documentarán con capturas reales en el directorio `evidencias/`. No se inventan resultados ni capturas.

### Pruebas para `diario-aprendizaje`

| # | Caso de prueba | Procedimiento | Resultado esperado |
|---|---|---|---|
| 1 | **Registro básico** | Enviar por Telegram: *"Registra mi sesión de Python de hoy, ejercicios de listas, 45 minutos"* | Alicia genera entrada, muestra para revisión, pregunta destino |
| 2 | **Registro completo** | Enviar: *"Añade una entrada a mi diario: React, ejercicios, 2h, aprendí hooks y renderizado, dificultad con estado global"* | Entrada con todos los campos rellenados correctamente |
| 3 | **Consulta por materia** | Enviar: *"¿Qué dificultades he tenido con Python?"* | Alicia busca en el historial y muestra las dificultades registradas |
| 4 | **Resumen de progreso** | Enviar: *"Prepárame un resumen de mi progreso"* | Alicia genera métricas y las presenta formateadas |
| 5 | **Google Docs no disponible** | Enviar: *"Guarda la entrada en Google Docs"* (sin cuenta conectada) | Alicia informa que no está disponible y ofrece Telegram |

### Pruebas para `analisis-historico`

| # | Caso de prueba | Procedimiento | Resultado esperado |
|---|---|---|---|
| 1 | **Informe histórico completo** | Enviar: *"Prepárame un informe sobre la caída del Muro de Berlín para El Observador Internacional"* | Alicia confirma alcance, investiga y genera informe estructurado |
| 2 | **Ficha resumen** | Enviar: *"Necesito una ficha resumen de la Revolución Francesa"* | Alicia genera ficha con datos clave |
| 3 | **Verificación de información** | Enviar: *"Verifica esta información: 'La IA reemplazará todos los trabajos en 5 años'"* | Alicia desglosa, clasifica y presenta análisis con categorías de verificación |
| 4 | **Tema demasiado amplio** | Enviar: *"Analiza las causas de la Primera Guerra Mundial"* | Alicia sugiere acotar el tema o empezar con ficha resumen |
| 5 | **Google Docs no disponible** | Enviar: *"Guarda el informe en Google Docs"* (sin cuenta conectada) | Alicia informa que no está disponible y ofrece Telegram |

### Cómo ejecutar las pruebas

1. Iniciar una conversación con Alicia 🦊 a través de Telegram.
2. Enviar los mensajes indicados en la columna "Procedimiento".
3. Verificar que la respuesta coincide con el "Resultado esperado".
4. Capturar la pantalla y guardarla en `evidencias/` con nombre descriptivo.
5. Marcar el resultado en la tabla de seguimiento.

> ⚠️ **Importante:** Las pruebas deben realizarse con el agente Alicia 🦊 ejecutándose en el VPS. No se pueden ejecutar desde este repositorio de código.

---

## Transferencia al VPS

Para transferir las skills desde el entorno de desarrollo (Codespaces) al VPS donde se ejecuta OpenClaw:

### Opción 1: Git pull (recomendada)

```bash
# En el VPS
cd /ruta/del/agente/openclaw
git pull origin main
```

### Opción 2: SCP (transferencia directa)

```bash
# Desde el entorno de desarrollo (ej. Codespaces)
# Reemplazar <usuario> y <ip-del-vps> con los datos reales

# Transferir skill diario-aprendizaje
scp -r skills/diario-aprendizaje/ <usuario>@<vps-ip>:/ruta/del/agente/skills/

# Transferir skill analisis-historico
scp -r skills/analisis-historico/ <usuario>@<vps-ip>:/ruta/del/agente/skills/

# Transferir el diseño (para referencia)
scp SKILLS_DESIGN.md <usuario>@<vps-ip>:/ruta/del/agente/
```

### Opción 3: Actualización completa del repositorio

```bash
# 1. En Codespaces: commit y push (con autorización del usuario)
git push origin main

# 2. En el VPS: pull
cd /ruta/del/agente/openclaw
git pull origin main

# 3. Re-enlazar o copiar las skills si es necesario
./scripts/instalar-skills.sh  # si existe el script
```

---

## Seguridad y privacidad

### Principios generales

| Principio | Aplicación |
|---|---|
| **Mínimo privilegio** | Las skills utilizan solo las herramientas necesarias para cada operación. |
| **Verificación** | Los resultados de cada acción se comprueban antes de darlos por completados. |
| **Transparencia** | Los errores y limitaciones se comunican claramente sin intentar ocultarlos. |
| **Consentimiento** | No se ejecuta ninguna acción externa sin autorización explícita del usuario. |

### Restricciones por herramienta

| Herramienta | Restricción |
|---|---|
| **Telegram** | Uso libre para enviar respuestas al chat del usuario. |
| **Google Docs** | Requiere autorización expresa + verificación de cuenta conectada. No usar cuentas pendientes de autorización. |
| **Git/GitHub** | No ejecutar commits ni push sin autorización explícita. |
| **Terminal** | Explicar los comandos antes de ejecutarlos. No ejecutar comandos destructivos sin autorización. |
| **Zapier MCP** | No utilizar conexiones pendientes de autorización. |

### Gestión de datos sensibles

- ❌ **No almacenar credenciales**, tokens o claves API en ninguna skill o entrada.
- ❌ **No compartir información privada** con terceros sin autorización.
- ❌ **No inventar fuentes**, fechas, estadísticas, citas ni referencias.
- ❌ **No modificar el VPS** sin autorización explícita.
- ✅ **Si una herramienta no está disponible**, se informa al usuario y se ofrece una alternativa.
- ✅ **Si no hay acceso a información**, se marca como NO VERIFICADO en lugar de inventar datos.

### Sistema de verificación de información (de SOUL.md)

| Categoría | Significado | Cuándo usarla |
|---|---|---|
| **✅ CONFIRMADO** | Respaldado por evidencia suficiente y fuentes contrastadas | Existen ≥2 fuentes independientes y fiables |
| **🔶 PARCIALMENTE CONFIRMADO** | Existen pruebas pero faltan detalles | Evidencia incompleta o de fuente única |
| **❓ NO VERIFICADO** | No existe evidencia suficiente disponible | Sin acceso a fuentes o información no documentada |
| **🚨 POSIBLE FAKE NEWS** | Indicios concretos de falsedad | Fuentes contradicen la afirmación o hay evidencia de desinformación |

---

## Licencia

Este proyecto es parte del programa **Ingeniería de Inteligencia Artificial** de **4Geeks Academy**.

---

> **Documentación generada por Alicia 🦊 — 2026-12-02**