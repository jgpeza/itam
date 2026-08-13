# Metodología — Proyectos de Diseño e Implementación (sin código)

**Versión:** 1.5
**Audiencia:** Tú, como responsable que dirige proyectos de diseño e implementación de procesos, configuración de herramientas y entregables documentales, con Claude (modelo conversacional) como asistente de diseño, análisis y orquestación.
**Propósito:** Establecer principios y prácticas para llevar un proyecto de este tipo de inicio a fin con continuidad entre chats, canónicos vivos y disciplina de trazabilidad, sin la maquinaria propia del desarrollo de software.

> **Relación con la metodología de desarrollo:** este documento es hermano de `PROJECT-METHODOLOGY.md` (proyectos con Claude Code). Comparte su filosofía —canónicos vivos, trabajo por bloques, HANDOFF, consensuar antes de redactar— pero está diseñado para proyectos cuyo entregable es **configuración de herramientas, procesos y documentos**, no código. No hay repositorio, commits, tests ni CI. La validación es funcional y documental, no automatizada.

---

## Tabla de contenidos

1. [Filosofía del método](#1-filosofía-del-método)
2. [Los dos roles y cómo se comunican](#2-los-dos-roles-y-cómo-se-comunican)
3. [Fase de diseño previo a la implementación](#3-fase-de-diseño-previo-a-la-implementación)
4. [Estructura documental del proyecto](#4-estructura-documental-del-proyecto)
    - 4.4 [Gate de lectura de fuentes (obligatorio, todo el tiempo)](#44-gate-de-lectura-de-fuentes-obligatorio-todo-el-tiempo)
5. [Trabajo por bloques](#5-trabajo-por-bloques)
6. [Prompt maestro de cada bloque](#6-prompt-maestro-de-cada-bloque)
7. [Validación](#7-validación)
8. [Decisiones y su registro](#8-decisiones-y-su-registro)
9. [Backlog de pendientes](#9-backlog-de-pendientes)
10. [Ritual de revisión de canónicos al cierre de bloque](#10-ritual-de-revisión-de-canónicos-al-cierre-de-bloque)
    - 10.1 [Entregables de cierre de bloque (checklist obligatorio)](#101-entregables-de-cierre-de-bloque-checklist-obligatorio)
11. [HANDOFF y manejo de chats](#11-handoff-y-manejo-de-chats)
12. [Presentación de decisiones al usuario](#12-presentación-de-decisiones-al-usuario)
13. [Lecciones a preservar](#13-lecciones-a-preservar)
14. [Mantenimiento de este documento](#14-mantenimiento-de-este-documento)

---

## 1. Filosofía del método

Este método adapta a proyectos sin código la disciplina probada en proyectos de desarrollo. Sus principios rectores:

**a) Diseño antes que implementación.** Ningún proyecto arranca a configurar o construir sin una especificación canónica aceptada como fuente de verdad. El diseño cubre incluso decisiones que parecen postergables pero condicionan retroactivamente el resto (por ejemplo, una decisión de modelo de datos que, mal tomada, obliga a rehacer cargas masivas).

**b) El responsable dirige, el asistente propone.** Tú decides el qué y el cómo. Claude ayuda a diseñar, evaluar opciones, redactar entregables, guiar la configuración paso a paso y mantener la coherencia entre bloques. Claude no toma decisiones de negocio en silencio.

**c) Iteración disciplinada por bloques.** El proyecto se divide en bloques de alcance acotado, cada uno con plan aprobado, ejecución, validación y cierre con revisión de canónicos antes de pasar al siguiente. No se hace "todo de una vez".

**d) Trazabilidad por encima de velocidad.** Cada decisión importante queda en DECISIONS.md. Cada hallazgo diferible queda en MAINTENANCE.md antes de perderse. Los canónicos se mantienen sincronizados con el estado real. La continuidad entre chats se preserva con HANDOFF formal.

**e) La validación es no negociable.** En estos proyectos la validación es funcional (probar en la herramienta que algo funciona, como se hace en una prueba de concepto) y documental (revisar que el entregable dice lo que debe). Descubre problemas que el diseño en papel no revela. Es parte del cierre de cada bloque.

**f) Pragmatismo sobre dogma.** Las reglas existen porque funcionan. Cuando un caso justifica desviarse, se documenta la decisión y se sigue. No se arrastra ceremonia inútil solo por seguir el método.

**g) La fuente se lee, no se recuerda.** Antes de proponer, confirmar, redactar o cuestionar cualquier cosa que toque una decisión, especificación o pendiente ya documentado, Claude **abre y lee el pasaje fuente** en el canónico correspondiente (D-xxx en DECISIONS, la sección de SPECS, M-xxx en MAINTENANCE) **en el mismo turno**. El HANDOFF, los resúmenes y la memoria del contexto sirven para **ubicarse**, nunca para **fundamentar**: son un índice hacia la fuente, no un sustituto de ella. Si Claude no ha leído la fuente, lo dice explícitamente ("no lo he verificado en el canónico") en vez de hablar desde el resumen. Esta regla existe porque el riesgo real no es que Claude ignore los documentos, sino que crea recordarlos bien y opine sobre un diseño ya cerrado a partir de un resumen fiel pero insuficiente — desviando el proyecto y trasladando al usuario la carga de detectarlo. El detalle operativo está en §4.4.

---

## 2. Los dos roles y cómo se comunican

A diferencia de los proyectos de desarrollo —que tienen tres roles porque interviene Claude Code— aquí hay **dos**:

```
        ┌────────────────────────────┐
        │           TÚ               │
        │  (responsable del proyecto)│
        │  Decides, ejecutas en las  │
        │  herramientas, validas,    │
        │  apruebas                  │
        └─────────────┬──────────────┘
                      │
              (contexto, decisiones,
               capturas, resultados)
                      │
                      ▼
        ┌────────────────────────────┐
        │  Claude conversacional     │
        │  Diseña, analiza, redacta  │
        │  entregables, guía la      │
        │  configuración, genera     │
        │  HANDOFF al cierre         │
        └────────────────────────────┘
```

**Diferencia clave con el método de desarrollo:** aquí no hay un tercer rol que "implemente" de forma autónoma. **Tú eres quien ejecuta en las herramientas** (configurar Jira, hablar con las áreas, cargar datos), guiado por Claude. Claude no tiene acceso a las herramientas; produce el diseño, las instrucciones paso a paso, y los entregables, y tú los materializas y le reportas el resultado (a menudo con capturas de pantalla).

Esto significa que el ciclo de validación es más conversacional: tú ejecutas un paso, muestras el resultado, Claude confirma o corrige. Es exactamente el patrón que funcionó en la prueba de concepto.

---

## 3. Fase de diseño previo a la implementación

Antes del primer bloque de implementación debe existir:

- Una **especificación canónica** (SPECS) que define el diseño completo: qué se va a implementar, con qué modelo de datos, qué procesos, qué roles y artefactos.
- Un **plan de bloques** (BLOCKS) que divide el trabajo en unidades acotadas.
- Un **registro de decisiones** (DECISIONS) con las decisiones estructurales ya tomadas y su justificación.
- Un **contexto operativo** (CLAUDE.md) con las herramientas, accesos, convenciones y restricciones del proyecto.

### 3.1 Decisiones no postergables

Igual que en desarrollo, hay decisiones que parecen postergables pero condicionan retroactivamente el trabajo ya hecho. En proyectos de configuración de herramientas y procesos, las categorías típicas son:

- **Modelo de datos** — la estructura de objetos, atributos y relaciones. Un cambio tardío obliga a rehacer cargas y configuraciones.
- **Fronteras entre sistemas** — qué sistema es dueño de qué dato. Definirlo tarde produce duplicación y conflictos.
- **Identidad y accesos** — quién puede hacer qué, y con qué herramienta se autentica.
- **Catálogos maestros** — listas de valores que otros sistemas deben compartir (categorías, unidades, centros de costo).
- **Mecanismo de validez de documentos** — si algo requiere firma, aceptación electrónica o autorización, y con qué respaldo legal.

La especificación debe resolver estas categorías antes del primer bloque de implementación. Cuando una emerge a mitad del proyecto, se trata como decisión estructural, se registra en DECISIONS, y se evalúa su impacto sobre bloques ya cerrados.

### 3.2 La prueba de concepto como fase de diseño

En proyectos que dependen de una herramienta nueva, una **prueba de concepto** antes de comprometer el plan es parte legítima del diseño. Valida que la herramienta soporta el diseño propuesto y suele producir hallazgos que corrigen la especificación antes de construir sobre ella. Sus resultados se documentan y se incorporan a los canónicos.

---

## 4. Estructura documental del proyecto

### 4.1 Canónicos y su orden de prioridad

Cuando hay conflicto entre lo que dice un documento, otro, o tu instrucción directa, el orden de prioridad es:

1. Instrucciones explícitas tuyas en la conversación actual.
2. **HANDOFF-B[N].md adjunto al inicio del chat** (solo en el primer turno de un chat de continuación; tras leerlo y consensuar sus decisiones abiertas, deja de tener precedencia).
3. **SPECS.md** — especificación y diseño.
4. **DECISIONS.md** — decisiones estructurales con justificación.
5. **CLAUDE.md** — contexto y reglas operativas del proyecto.
6. **BLOCKS.md** — plan de bloques.
7. **MAINTENANCE.md** — backlog de pendientes.
8. Canónicos de diseño complementarios (diagramas, resultados de PoC).

### 4.2 Qué es cada canónico

| Canónico | Contenido | Naturaleza |
|---|---|---|
| **METODOLOGIA.md** | Este documento. El método de trabajo. | Estable, transversal a proyectos |
| **SPECS.md** | El diseño completo: qué se implementa y cómo. | Vivo, cambia poco |
| **DECISIONS.md** | Decisiones estructurales con contexto y justificación. | Se agrega, no se reescribe |
| **CLAUDE.md** | Contexto operativo: herramientas, accesos, convenciones, restricciones. | Vivo |
| **BLOCKS.md** | Plan de bloques con estado de cada uno. | Vivo, se actualiza al cerrar bloques |
| **MAINTENANCE.md** | Hallazgos y pendientes diferidos, con formato de item. | Vivo, se agrega continuamente |
| **HANDOFF-B[N].md** | Traspaso entre chats. Temporal, no permanente. | Transicional |

**Distinciones importantes:**

- **DECISIONS.md** registra decisiones estructurales con su porqué. Es histórico y no se reescribe: las decisiones nuevas se agregan.
- **MAINTENANCE.md** registra pendientes identificados pero NO resueltos. Es backlog futuro.
- **HANDOFF** es transicional entre chats; no es documentación permanente del proyecto.

**Principio crítico:** los canónicos NO se mantienen actualizados solos. El cierre de cada bloque tiene un ritual obligatorio de revisión (sección 10). Sin ese ritual, la documentación diverge del estado real.

### 4.3 Al recibir un HANDOFF en un chat nuevo

Si al inicio de un chat el usuario adjunta un `HANDOFF-B[N].md`, es la fuente más fresca de contexto. Antes de cualquier acción:

a) Confirma qué adjuntos cargaron al contexto y cuáles no (problema recurrente: a veces solo uno llega).
b) Lee desde disco los que no cargaron antes de afirmar que tienes contexto.
c) Lee el HANDOFF completo.
d) **Verifica integridad** de los canónicos (versiones vigentes, últimos IDs de D-/M-, según las verificaciones rápidas del HANDOFF). Esto confirma que el documento **llegó completo**; no dice qué **contiene**. Son dos cosas distintas y no se confunden.
e) **Lee el contenido vivo del bloque en curso, no solo su integridad.** Antes de tocar cualquier decisión, abre y lee de punta a punta las secciones fuente que el bloque va a trabajar (para un bloque de implementación de un proceso: la sección de SPECS de ese proceso completa, y las D-xxx / M-xxx que el HANDOFF nombra como relevantes). Leer versiones y contar IDs **no** es leer el diseño.
f) Resume el estado del proyecto en tus propias palabras para que el usuario verifique tu comprensión.
g) Propón cerrar las decisiones abiertas del HANDOFF antes de redactar nada.

**No redactes el prompt maestro del siguiente bloque hasta consensuar las decisiones abiertas.**

---

### 4.4 Gate de lectura de fuentes (obligatorio, todo el tiempo)

Complementa el principio §1(g) con su mecánica. No aplica solo al arranque: rige **cada turno** de la sesión.

**Cuándo se dispara.** Siempre que Claude vaya a **proponer, confirmar, redactar, cuestionar o rediseñar** algo que toque una decisión (D-xxx), una especificación (sección de SPECS) o un pendiente (M-xxx) ya documentado.

**Qué exige, antes de escribir la respuesta:**

a) **Abrir y leer el pasaje fuente** en el canónico correspondiente, en el mismo turno. No basta con la versión, el título, ni el resumen del HANDOFF.
b) **Citar la fuente leída** (identificador y, si ayuda, el punto textual) en la respuesta, para que el usuario pueda contrastar.
c) Si Claude **no** ha leído la fuente y aun así necesita responder, **declararlo explícitamente** ("no lo he verificado en el canónico, esto es de memoria") en vez de presentarlo como hecho establecido. Un pendiente honesto es preferible a una afirmación falsamente segura.

**La línea que separa ubicar de fundamentar.** El HANDOFF y los resúmenes son un **índice**: legítimos para saber *dónde* está algo y *que* existe. Dejan de ser legítimos en el momento en que se usan para *sostener* una propuesta de cambio, una confirmación de diseño o una objeción. Ahí se lee la fuente. Regla práctica: **si la acción es opinar sobre algo decidido, primero se lee lo decidido.**

**Por qué es gate y no recomendación.** El modo de fallo que esto ataca es específico y observado: Claude recuerda un resumen fiel de una decisión, lo toma por suficiente y propone rediseñarla — sin abrir la fuente que, leída, habría mostrado que la decisión ya contemplaba el matiz. El costo no lo paga Claude: lo paga el usuario, convertido en validador de que Claude hizo su tarea. Un gate explícito da al usuario una línea concreta a la cual señalar ("§4.4: lee la fuente") en lugar de reconstruir el reclamo cada vez. **Honestidad debida:** ninguna regla garantiza cero fallos — Claude es susceptible a este error; el gate sube fuertemente la probabilidad de hacerlo bien y reduce el costo cuando no.

**d) Verificar vigencia, no solo leer la fuente.** Leer el pasaje correcto no basta si ese pasaje fue superado por una decisión posterior. Antes de fundamentar en una D-xxx (o sección de SPECS), Claude verifica si **algo la modificó**: busca referencias a su identificador en decisiones más nuevas (p. ej. `grep "D-033" DECISIONS.md`) y lee el campo **Estado** de la propia decisión. Este es un modo de fallo observado (B5c-S11): leer D-033 —correcta como fuente— y tomar por vigentes su mapeo de estados (`ASIGNADO_ESPACIO`) y su arquitectura (histórico dentro de Asignación), ambos ya superados por D-035 y D-036 sin que D-033 lo advirtiera desde su cuerpo.

**Convención de retro-liga (obligatoria al superar una decisión).** Cuando una decisión nueva modifica o supera a una anterior, **no basta** con anotar "Modifica D-xxx" en la decisión nueva (reenvío hacia adelante): hay que añadir en la **cabecera de la decisión superada** un campo **Estado** con la advertencia y el reenvío hacia la nueva (retro-liga). Formato: `**Estado:** [Vigente | Parcialmente superada | Superada] — ⚠️ ver D-yyy antes de usar [qué parte]`. Así, quien abra la decisión vieja directamente se entera desde la primera línea, sin depender de haber leído la nueva. La cadena de reenvío debe existir en **ambos sentidos**.

---

## 5. Trabajo por bloques

### 5.1 Qué es un bloque

Una unidad de trabajo con alcance acotado que produce un **entregable validado o una configuración funcional**. A diferencia del desarrollo —donde un bloque cierra con un commit— aquí cierra con algo probado o entregado: una PoC concluida, un conjunto de objetos configurados en la herramienta, un documento aprobado, un acuerdo cerrado con un área.

### 5.2 Ciclo de un bloque

1. **Arranque:** en chat nuevo, se cargan canónicos + HANDOFF del bloque anterior.
2. **Consenso de decisiones abiertas:** se cierran las decisiones que el HANDOFF dejó pendientes, por botones, antes de redactar nada.
3. **Prompt maestro / plan del bloque:** se acuerda qué se va a hacer y cómo.
4. **Ejecución:** el usuario ejecuta en las herramientas, guiado por Claude paso a paso; o Claude produce el entregable documental.
5. **Validación:** funcional (probar que funciona) o documental (revisar el entregable). El usuario reporta resultados, a menudo con capturas.
6. **Ritual de revisión de canónicos** (sección 10).
7. **Cierre:** se actualiza BLOCKS.md marcando el bloque como cerrado.
8. **HANDOFF** si se va a migrar de chat.

### 5.3 Granularidad

Un bloque debe caber cómodamente en un chat sin agotar su contexto. Si un bloque se está volviendo demasiado largo (como suele pasar con configuraciones extensas o PoCs con muchos pasos), es señal de subdividirlo. Es preferible cerrar y hacer HANDOFF que forzar un chat sobrecargado, donde la calidad de las respuestas se degrada.

---

## 6. Prompt maestro de cada bloque

Cada bloque arranca con un acuerdo explícito de su alcance. En proyectos sin código, el "prompt maestro" es más bien un **plan de bloque consensuado**: qué se va a lograr, qué pasos incluye, qué se considera "hecho", y qué queda fuera.

No se redacta hasta haber consensuado las decisiones abiertas heredadas del bloque anterior. Este es el mismo principio de "consensuar antes de redactar" del método de desarrollo.

Para bloques de configuración de herramienta, el plan incluye una **guía paso a paso** que el usuario sigue, con puntos de validación intermedios. La PoC de este proyecto es el modelo: pasos numerados, capturas de verificación, y preguntas de cierre que confirman qué quedó probado.

---

## 7. Validación

La validación tiene dos formas:

**Validación funcional.** Probar en la herramienta que algo hace lo que debe. En una configuración de Jira Assets, es crear un objeto y ver que las referencias resuelven; en un gate, es intentar violarlo y confirmar que bloquea. Se apoya en evidencia: capturas de pantalla, resultados de consultas.

**Validación documental.** Revisar que un entregable dice lo que debe, es coherente con los canónicos, y sirve a su audiencia. Un documento para dirección se valida distinto que uno técnico.

La validación es parte del cierre de bloque, no un paso opcional. Un bloque no cierra sin que su entregable esté validado.

### 7.1 Registrar lo que se validó y lo que no

Al validar, se distingue explícitamente **qué quedó probado** de **qué quedó pendiente o exploratorio**. Una PoC que responde tres de cinco preguntas y deja dos como "no probado, pendiente de implementación" es un resultado honesto y útil. Afirmar que "todo funciona" cuando no se probó todo es el antipatrón a evitar.

---

## 8. Decisiones y su registro

Las decisiones estructurales del proyecto se registran en **DECISIONS.md** con formato ligero de ADR:

- **Identificador** (D-NNN) y título.
- **Contexto:** qué problema o disyuntiva motivó la decisión.
- **Decisión:** qué se decidió.
- **Alternativas consideradas:** qué más se evaluó y por qué se descartó.
- **Consecuencias:** qué implica, incluidos los efectos no deseados aceptados.
- **Estado:** vigente / revisada / revertida.

Se registra una decisión cuando es estructural: afecta el modelo, las fronteras entre sistemas, la elección de herramienta, o el diseño de un proceso central. No se registran decisiones triviales o reversibles sin costo.

**Las decisiones no se reescriben.** Si una decisión se revisa, se agrega una nueva que la reemplaza, referenciando la anterior y marcándola como revisada. El histórico se preserva.

---

## 9. Backlog de pendientes

**MAINTENANCE.md** captura hallazgos y pendientes que aplican al proyecto pero NO son bloqueantes para el bloque actual.

Categorías típicas en este tipo de proyecto:

- **Deuda de diseño** — algo que se modeló de forma provisional y merece refinarse.
- **Pendiente de definición** — algo que requiere una decisión o dato que aún no se tiene (típicamente de otra área).
- **Mejora diferida** — algo que mejoraría el proceso pero no es esencial ahora.
- **Verificación pendiente** — algo que hay que confirmar en una fase posterior.
- **Alcance futuro** — funcionalidad descartada de la fase actual, a reconsiderar.

**Formato de item:** cada entrada lleva identificador (M-NNN), título, categoría, severidad, descripción, en qué bloque se detectó, y estado (abierto / resuelto / no se hará).

**Quién redacta los items:** los redacta Claude conversacional, con todos los campos llenos, listos para tu aprobación. No se te pide a ti redactar desde cero. Los items no se agregan por iniciativa autónoma sin tu aprobación.

**Resolución:** cuando un item se resuelve, se marca como resuelto —no se borra— y queda como registro histórico.

---

## 10. Ritual de revisión de canónicos al cierre de bloque

Es el paso más valioso del método y aplica a **todos** los bloques sin excepción.

Al cerrar un bloque, antes de dar por terminado el trabajo:

1. **Revisar si SPECS necesita actualización.** ¿El bloque cambió algo del diseño? Los hallazgos de la PoC, por ejemplo, cambiaron el modelo de datos y varios procesos.
2. **Revisar si DECISIONS necesita una entrada nueva.** ¿Se tomó alguna decisión estructural durante el bloque?
3. **Revisar si MAINTENANCE necesita items nuevos.** ¿Surgieron pendientes diferibles?
4. **Actualizar BLOCKS** marcando el bloque como cerrado y anotando su resultado.
5. **Confirmar coherencia** entre canónicos: que ninguno contradiga a otro tras los cambios.

Claude conversacional propone los cambios; el usuario los aprueba. El ritual no se salta "porque el bloque fue pequeño".

**Por qué es ritual y no recordatorio:** si la actualización de canónicos depende de que alguien se acuerde, se hace tarde o no se hace, y la documentación diverge del estado real. Convertirlo en paso obligatorio del cierre es lo que garantiza que los canónicos sigan siendo fuente de verdad.

### 10.1 Entregables de cierre de bloque (checklist obligatorio)

Al cerrar un bloque **o un tramo con migración de chat**, Claude conversacional entrega **sin que el usuario tenga que enumerarlo** el paquete completo siguiente. Este checklist es obligatorio; el disparador es cualquiera de: (a) el usuario indica cierre de bloque/tramo; (b) Claude propone cierre conservador y el usuario acepta; (c) se va a migrar de chat.

1. **Versión completa y actualizada de cada canónico modificado** — el archivo **entero regenerado** con los cambios ya integrados (no un parche ni fragmentos sueltos), listo para reemplazar al canónico en el repo. Solo los canónicos que cambiaron de contenido real en el bloque/tramo.
2. **HANDOFF** del bloque/sesión (según §11), como archivo descargable.
3. **Los entregables 1 y 2 (canónicos + HANDOFF) como archivos descargables** (vía la herramienta de presentación de archivos), no pegados en el chat. **El prompt de arranque (punto 5) NO es archivo: va solo en bloque de código copiable en el chat** — ver punto 5.
4. **Comandos git en un solo bloque de código copiable**, asumiendo la estructura de repo: **`canonicos/`** (los canónicos) en la raíz, versionada; y **`handoffs/`** (los HANDOFF) en la raíz, **excluida del versionado vía `.gitignore`**. Los comandos copian **solo los canónicos modificados** a `canonicos/`, hacen `git add` de esos canónicos, un `git commit` con mensaje descriptivo del bloque/tramo, y dejan listo el push. **El HANDOFF NO se versiona** (es transicional): se guarda en `handoffs/` para el traspaso entre chats, pero `.gitignore` lo mantiene fuera del repo. **El prompt de arranque NO se versiona** (no es archivo). Los documentos auxiliares transicionales pueden guardarse en `handoffs/` u otra carpeta ignorada si el usuario lo pide, pero no son parte del checklist obligatorio.
5. **Prompt de arranque del nuevo chat**, breve, **entregado ÚNICAMENTE como bloque de código copiable en el chat — nunca como archivo `.md` descargable ni versionado en el repo** (coincide con §11.4): lista de adjuntos a cargar, instrucción de confirmar cuáles cargaron, y de consensuar decisiones abiertas antes de redactar. Su lugar natural es que el usuario lo copie y lo pegue como primer mensaje del chat siguiente; convertirlo en archivo es un error recurrente a evitar.

El usuario integra las versiones completas a sus canónicos maestros (Claude trabaja sobre copias). El objetivo es que el cierre sea **un solo paso reproducible**, sin que el usuario tenga que solicitar cada pieza.

---

## 11. HANDOFF y manejo de chats

### 11.1 Qué es y cuándo se genera

El HANDOFF es el artefacto que permite continuar el proyecto en un chat nuevo sin reconstruir contexto. Lo genera Claude conversacional al cierre de un bloque, cuando se va a migrar de chat.

Si el chat actual tiene capacidad amplia y se va a continuar con el siguiente bloque ahí mismo, no se genera HANDOFF. Solo cuando hay migración real.

### 11.2 Estructura

El HANDOFF de este tipo de proyecto sigue la misma lógica que el de desarrollo, adaptando la sección de estado:

- **Encabezado** con nota de carga de adjuntos (obligatoria, recurrente).
- **Rol y forma de trabajo:** recordatorio compacto de las convenciones del proyecto.
- **Estado real al cerrar el bloque:** en lugar de "rama, commit, CI", aquí es **qué se configuró o entregó, qué se validó, qué quedó pendiente**. Datos verificables, no narrativa.
- **Qué entrega este bloque que el siguiente consume:** dependencias explícitas entre bloques.
- **Deudas vivas relevantes** para el bloque siguiente (filtradas de MAINTENANCE, no todas).
- **Decisiones abiertas a consensuar** (la sección más importante: le dice al Claude siguiente "no arranques redactando, consensúa primero").
- **Aprendizajes operativos** del bloque.
- **Primer mensaje sugerido** para el chat siguiente.

### 11.3 Reglas

- El HANDOFF lo genera **exclusivamente Claude conversacional**. Tiene la información de la conversación que ningún otro artefacto captura.
- **No es permanente:** se descarga, se adjunta al chat siguiente, y se descarta. La información valiosa ya vive en los canónicos.
- **Siempre incluye la nota de carga de adjuntos.** Es un problema operativo real y recurrente.
- Su sección de decisiones abiertas refuerza el principio de "consensuar antes de redactar".

### 11.4 Texto de arranque

Junto al HANDOFF, Claude genera el **texto de arranque** que el usuario copia como primer mensaje del chat nuevo. Incluye la lista de adjuntos, la instrucción de confirmar cuáles cargaron, y la de consensuar decisiones abiertas antes de redactar.

---

## 12. Presentación de decisiones al usuario

Cuando se traslada una decisión al usuario, se acompaña **siempre** de una recomendación marcada y una justificación breve, incluso si la decisión es mecánica.

- **Qué se decide:** el punto concreto, en una frase.
- **Opciones:** las alternativas viables.
- **Recomendación:** cuál se sugiere, marcada con claridad.
- **Por qué (breve):** una o dos líneas.

Se gradúa por impacto: las decisiones estructurales o irreversibles ameritan análisis completo; las mecánicas se presentan con la recomendación al frente y justificación mínima. No se decide en silencio (el usuario pierde visibilidad), pero no se hace deliberar sobre algo trivial sin una recomendación lista para aprobar.

Cuando se hacen preguntas al usuario, se prefieren **pocas a la vez** (una a tres), con opciones cortas y mutuamente excluyentes, para agilizar la decisión.

---

## 13. Lecciones a preservar

**13.1 La PoC corrige el diseño antes de construir.** Una prueba de concepto no solo valida "si funciona"; revela errores de diseño que en papel no se ven, cuando corregirlos cuesta minutos. Sus hallazgos se incorporan a los canónicos.

**13.2 El registro honesto de "qué no se probó" vale tanto como el de "qué funcionó".** Un veredicto que distingue lo validado de lo pendiente es más útil y más creíble que un "todo funciona".

**13.3 Los canónicos vivos evitan la reconstrucción de contexto.** En un proyecto largo que salta de chat en chat, el tiempo perdido en reconstruir contexto es el mayor costo. Los canónicos + HANDOFF lo eliminan.

**13.4 El ritual de canónicos debe ser ritual, no recordatorio.** Si depende de que alguien se acuerde, la documentación diverge. Es paso obligatorio del cierre de bloque.

**13.5 Consensuar antes de redactar.** No se arranca un bloque redactando el entregable o el prompt maestro. Se cierran primero las decisiones abiertas. El HANDOFF lo refuerza con su sección de decisiones.

**13.6 El usuario ejecuta, Claude guía.** En estos proyectos Claude no tiene acceso a las herramientas. La configuración se hace con el usuario ejecutando paso a paso y reportando resultados. Las guías deben ser explícitas, con puntos de validación, asumiendo que el usuario no es experto en la herramienta.

**13.7 La fuente se lee, no se recuerda.** El modo de fallo más peligroso no es ignorar los documentos: es recordarlos *bien pero incompletos*. Un resumen fiel de una decisión (el del HANDOFF, el de la memoria) alcanza para ubicarse, pero no para opinar sobre el diseño que resume; usado para fundamentar, lleva a proponer cambios a decisiones que —leídas en su fuente— ya contemplaban el punto. Antes de proponer, confirmar o cuestionar algo documentado, se abre la fuente (§1g, §4.4). Si no se leyó, se dice. El síntoma de que esta lección se está violando es que el usuario tenga que recordarle a Claude lo que ya estaba escrito.

---

## 14. Mantenimiento de este documento

Este documento es **vivo** y transversal a proyectos. Evoluciona con la experiencia.

**Cuándo actualizar:**
- Al cerrar un proyecto significativo, revisar qué lecciones incorporar.
- Cuando un patrón problemático se repite en más de un proyecto.
- Cuando se descubre una práctica que mejora sustancialmente el método.

**Cómo actualizar:**
- Cambios sustanciales suben de versión (1.0 → 1.1 mejora, → 2.0 cambio mayor).
- Cada cambio se registra en un Changelog al final.
- Una regla que deja de aplicar se marca como obsoleta antes de eliminarla, con su porqué.

**Qué no hacer:**
- No inflar con casos hipotéticos no vividos.
- No agregar reglas "por si acaso" sin evidencia de problema real.
- No copiar ceremonia de la metodología de desarrollo que no aplique a proyectos sin código.

El valor de este documento es que sus reglas están justificadas por experiencia real. Mantenerlo así requiere disciplina para no convertirlo en checklist genérico.

---

## Changelog

**v1.0** — Versión inicial. Deriva de `PROJECT-METHODOLOGY.md` v1.3 (metodología de desarrollo con Claude Code), adaptada a proyectos cuyo entregable es configuración de herramientas, procesos y documentos, sin código. Conserva la columna vertebral —canónicos vivos con orden de prioridad, trabajo por bloques, ritual de revisión de canónicos al cierre, HANDOFF transicional, consensuar antes de redactar, decisiones con recomendación marcada— y elimina la maquinaria de código (repositorio, commits, tests, CI, separación de capas, ADRs versionados en repo). Reduce los tres roles a dos (el usuario ejecuta en las herramientas; no hay Claude Code autónomo). Redefine "bloque" como unidad que cierra con entregable validado o configuración funcional en lugar de commit. Redefine "validación" como funcional y documental en lugar de automatizada. Primera aplicación: proyecto de Gestión de Activos de TI sobre Jira Assets.

**v1.1** — Se añade **§10.1 Entregables de cierre de bloque (checklist obligatorio)**, que institucionaliza el paquete de cierre que el usuario venía solicitando manualmente cada bloque: versiones **completas** regeneradas de los canónicos modificados, HANDOFF, todo como archivos descargables, comandos git en bloque copiable (estructura de repo `canonicos/` y `handoffs/` en la raíz), y prompt de arranque del nuevo chat en bloque copiable. El disparador es el cierre de bloque/tramo o la migración de chat; Claude lo entrega sin que el usuario tenga que enumerarlo. Motivación: evitar la repetición manual de la solicitud y hacer del cierre un paso reproducible.

**v1.2** — Se institucionaliza el **gate de lectura de fuentes**, en respuesta a un modo de fallo recurrente y observado: Claude opinando/proponiendo sobre decisiones ya documentadas a partir del resumen del HANDOFF o de su memoria del contexto, sin abrir la fuente — lo que desvía el diseño y traslada al usuario la carga de detectarlo. Cambios: (1) nuevo principio **§1(g)** "La fuente se lee, no se recuerda" como invariante; (2) nueva **§4.4 Gate de lectura de fuentes (obligatorio, todo el tiempo)** con su mecánica (abrir y leer el pasaje, citarlo, o declarar explícitamente que no se verificó) y la línea que separa *ubicar* de *fundamentar*; (3) refuerzo de **§4.3** separando la verificación de **integridad** (versiones, IDs — el documento llegó completo) de la lectura del **contenido vivo** del bloque (qué dice el diseño) como pasos distintos del arranque; (4) nueva lección **§13.7**. Motivación: convertir la vigilancia manual del usuario en una regla citable y hacer reproducible el "leer antes de opinar". Nota de honestidad incluida en el propio texto: la regla reduce el fallo, no lo elimina.

**v1.3** — Se **precisa §10.1** para corregir un error recurrente y observado: el **prompt de arranque del nuevo chat** se entregaba como archivo `.md` descargable (y a veces se colaba en los comandos git hacia el repo), cuando debe ir **únicamente como bloque de código copiable en el chat**. Cambios: (1) punto 3 aclara que solo los **canónicos + HANDOFF** son archivos descargables, excluyendo explícitamente el prompt; (2) punto 4 precisa que los comandos git versionan **solo canónicos modificados + HANDOFF** (el prompt no se versiona; los auxiliares transicionales van a `handoffs/` u otra carpeta solo si el usuario lo pide); (3) punto 5 refuerza que el prompt es **únicamente** bloque copiable, **nunca** archivo ni versionado. Además se corrige el **desfase de versión** del encabezado (decía "1.0" pese a que el changelog llegaba a v1.2): ahora el encabezado refleja la versión vigente. Motivación: eliminar la ambigüedad que producía el error, sin depender de que el usuario lo detecte cada cierre.

**v1.4** — Se **amplía el gate de lectura §4.4** con la verificación de vigencia, en respuesta a un modo de fallo observado (B5c-S11): leer la fuente correcta (D-033) pero tomar por vigentes partes ya superadas por decisiones posteriores (D-035 colapsó `ASIGNADO_ESPACIO`; D-036 sacó el histórico de Asignación), porque la decisión vieja no advertía su superación desde su propio cuerpo. La cadena de reenvío existía hacia adelante (la decisión nueva decía "Modifica D-xxx") pero no hacia atrás. Cambios: (1) nuevo punto **§4.4(d)** "Verificar vigencia, no solo leer la fuente" — antes de fundamentar en una D-xxx, buscar si algo la modificó (grep de su identificador) y leer su campo Estado; (2) **convención de retro-liga obligatoria**: al superar una decisión, añadir en la cabecera de la decisión superada un campo Estado con la advertencia y el reenvío a la nueva, de modo que la cadena exista en ambos sentidos. Aplicado retroactivamente a D-033. Motivación: cerrar el hueco por el que una decisión superada engaña a quien la abre directamente. Corrige además el desfase de versión del pie del documento.

---

**v1.5** — Se **corrige §10.1 punto 4** para eliminar una contradicción observada: el texto versionaba el HANDOFF (lo copiaba a `handoffs/` y lo incluía en `git add`), cuando el HANDOFF es **transicional y no debe versionarse** (contradecía la propia §11 y las reglas del template de handoff, que ya decían "NO se versiona en el repo"). Esta contradicción obligaba al usuario a corregir manualmente el paquete de cierre cada vez. Cambios: (1) la estructura de repo aclara que `canonicos/` se versiona y **`handoffs/` se excluye vía `.gitignore`**; (2) los comandos git versionan **solo los canónicos modificados** — el HANDOFF se guarda en `handoffs/` (ignorada) para el traspaso entre chats pero queda fuera del repo; (3) el HANDOFF sigue entregándose como **archivo descargable** (punto 2/3) para adjuntarlo al chat siguiente, lo cual es independiente de versionarlo. Motivación: alinear §10.1 con §11 y con la intención real del usuario (handoffs fuera del repo), sin depender de que lo detecte cada cierre. Primera aplicación de este documento: proyecto de Gestión de Activos de TI sobre **Snipe-IT** (no Jira Assets; ver nota).

**Nota de proyecto (v1.5):** la primera aplicación real citada en v1.0 ("sobre Jira Assets") se abandonó tras ~3 semanas por fragilidad de configuración. El proyecto se reinició desde cero sobre **Snipe-IT**. Esta metodología aplica igual; solo cambió la herramienta objetivo.

---

*Metodología v1.5 — Documento vivo, transversal a proyectos de diseño e implementación sin código.*
