# HANDOFF.template.md — Plantilla de traspaso entre chats (proyectos sin código)

**Versión de la plantilla:** 1.0 (adaptada de HANDOFF_md.template v1.0 de proyectos de desarrollo)
**Audiencia:** Claude conversacional al cerrar un bloque, para generar el traspaso al chat siguiente.
**Propósito:** Permitir continuar el proyecto en un chat nuevo sin reconstruir contexto. Adaptada a proyectos cuyo entregable es **configuración de herramientas, procesos y documentos** — sin código, sin Claude Code, sin commits/CI/tests. Ver METODOLOGIA.md §11.

> **Diferencias con la plantilla de desarrollo:** aquí NO hay tercer rol (Claude Code), ni rama/commit/CI/tests/cobertura. El "estado real" es *qué se configuró o entregó, qué se validó, qué quedó pendiente*. Las referencias a decisiones son **D-xxx de DECISIONS.md** (no ADRs de repo).

---

## Estructura del documento generado

Secciones **obligatorias** siempre; **condicionales** solo si aplican.

---

### Encabezado (obligatorio)

```markdown
# HANDOFF-B[N].md — Traspaso de sesión para iniciar B[N+1] ([nombre del próximo bloque])

> Documento de continuidad entre sesiones de [nombre del proyecto]. Lo redacta Claude
> al cerrar B[N] y lo adjunta el usuario al abrir el chat nuevo de B[N+1], junto con los
> canónicos del repo (METODOLOGIA, SPECS, DECISIONS, DIAGRAMAS, CLAUDE, BLOCKS, MAINTENANCE).
>
> NOTA de carga (recurrente): a veces solo uno de los adjuntos llega al contexto del chat;
> el resto está en disco. Si al abrir B[N+1] ves que solo cargó un archivo, léelo, pero abre
> los demás desde disco antes de afirmar que tienes contexto, y avisa cuáles no cargaron.
```

La **nota de carga** es obligatoria y persistente.

---

### Sección 1 — Rol y forma de trabajo (obligatoria)

Recordatorio compacto del modo de operación, para que el Claude siguiente no vuelva a defaults genéricos. Contenido típico (adaptar):

- **Roles:** el usuario ejecuta en las herramientas (Snipe-IT, áreas, datos); Claude diseña, redacta, guía, mantiene canónicos. Claude NO tiene acceso a las herramientas.
- **Flujo por bloque:** consensuar decisiones abiertas → (si aplica) redactar guía/entregable → el usuario ejecuta y reporta (capturas) → validar → ritual de canónicos al cierre.
- **Convenciones del proyecto** (de CLAUDE.md §4): español neutro; **revisor crítico** (señalar lo que esté mal aunque venga del usuario, con razonamiento); formato para móvil (bloques copiables); preguntas por opciones cortas 1–3 por tanda; decisiones con recomendación marcada; consensuar antes de redactar; gate de lectura de fuentes (§4.4).

No repetir la metodología completa; solo lo específico del proyecto.

---

### Sección 2 — Estado real al cerrar B[N] (obligatoria)

Datos verificables, no narrativa. **Adaptado a proyecto sin código:**

- **Qué se configuró/entregó:** qué quedó hecho en Snipe-IT (categorías, permisos, flujos, etc.) o qué documento se entregó, de forma concreta.
- **Qué se validó:** qué se probó funcionalmente y con qué resultado. Distinguir explícitamente lo **validado** de lo **pendiente/exploratorio** (§7.1).
- **Qué quedó pendiente:** lo que no se alcanzó en el bloque.
- **Versiones de canónicos:** versión vigente de cada canónico tras el cierre, y últimos identificadores usados (última D-xxx, última M-xxx). Sirve para verificar integridad al abrir el chat siguiente.
- **Bloques cerrados hasta ahora:** lista con identificador y scope corto. Indicar cuál sigue.

No inventar métricas de código (commits, CI, cobertura): no aplican.

---

### Sección 3 — Qué entrega B[N] que B[N+1] consume (condicional)

Dependencias explícitas entre bloques. Contenido típico:

- **Configuración o catálogos** que el bloque dejó listos y que el siguiente usa (p. ej. "B1 dejó el catálogo de categorías con la propiedad requiere-borrado; B4 la consume para el borrado").
- **Artefactos diseñados** que el siguiente reutiliza (p. ej. una carta, una plantilla).
- **Decisiones asociadas:** referencia a **D-xxx** con título corto. Indicar "léela antes de diseñar B[N+1]".
- **Convenciones nuevas** que se cementaron en el bloque.

Si B[N+1] es independiente, omitir con nota: "B[N+1] no consume directamente de B[N]."

---

### Sección 4 — Deudas vivas relevantes para B[N+1] (condicional)

NO listar todo MAINTENANCE.md; solo las **M-xxx** que tocan el bloque siguiente. Para cada una: ID real, resumen de una línea, por qué es relevante, y recomendación de manejo ("decidir al abrir B[N+1]" / "tener presente" / "vigilar no propagar" / "de fondo"). Marcar explícitamente las **bloqueantes** (p. ej. "M-001 bloquea B5.5").

Si no hay relevantes: "Sin deudas de MAINTENANCE relevantes para B[N+1] más allá de las de fondo."

---

### Sección 5 — Decisiones de B[N+1] abiertas a consensuar (obligatoria)

La sección más importante: **no arranques redactando, arranca consensuando.**

- Lista enumerada de decisiones a cerrar al inicio del próximo chat, ANTES de redactar cualquier entregable/guía.
- Cada una: contexto breve, opciones, recomendación si aplica, restricciones (referencias a SPECS, D-xxx, BLOCKS).
- Incluir invariantes que no deben olvidarse (p. ej. "recordatorio: flujos antes que carga, D-027").

---

### Sección 6 — Aprendizajes operativos del bloque (condicional)

Tácticas que funcionaron y conviene repetir (p. ej. cómo se estructuró una guía paso a paso que el usuario ejecutó bien; un patrón de validación con capturas). Si no hubo: "Sin tácticas nuevas en B[N]; mantener las de bloques previos."

---

### Sección 7 — Primer mensaje sugerido para el chat de B[N+1] (obligatoria)

Para el Claude siguiente (no es el texto que copia el usuario; ese va aparte). Contenido:

> Al arrancar el chat de B[N+1]:
> 1. Confirma qué adjuntos cargaron (avisa de los que no y léelos de disco).
> 2. Verifica integridad (versiones de canónicos, últimos IDs) y **lee el contenido vivo** del bloque en curso (§4.3e).
> 3. Resume el estado del proyecto (verifica comprensión).
> 4. Propón cerrar las decisiones abiertas de §5 por opciones cortas.
> 5. NO redactes entregables de B[N+1] hasta consensuar las decisiones abiertas.

---

## Reglas de generación

- Lo genera **exclusivamente Claude conversacional** (tiene el contexto de la conversación).
- **No se versiona** en el repo: va a `handoffs/` (en `.gitignore`). Se descarga, se adjunta al chat siguiente, se descarta. La información valiosa ya vive en los canónicos.
- Nombre: `HANDOFF-B[N].md` (N = bloque cerrado; respetar sub-identificadores como B5.5).
- Estilo: bullets compactos, referencias concretas (D-xxx, M-xxx, no vaguedades), tono colaborativo, datos verificables.

---

## Texto de arranque del chat siguiente (aparte del HANDOFF)

Se entrega **solo como bloque copiable** en el chat (nunca archivo ni versionado). Plantilla:

```
Hola Claude. Continúo el proyecto [nombre] en un chat nuevo, mismo proyecto. Adjunto:
- HANDOFF-B[N].md: estado al cierre del Bloque [N].
- METODOLOGIA.md, SPECS.md, DECISIONS.md, DIAGRAMAS.md, CLAUDE.md, BLOCKS.md, MAINTENANCE.md.

Por favor:
1. Confirma qué adjuntos cargaron. Si alguno no cargó, léelo de disco y avísame.
2. Lee HANDOFF-B[N].md para ubicarte, y lee el contenido vivo del bloque en los canónicos (no solo versiones).
3. Confirma que seguirás la metodología (METODOLOGIA.md), en especial el ritual de canónicos al cierre y el gate de lectura de fuentes.
4. Si tienes búsqueda de chats anteriores del proyecto, úsala si necesitas contexto.
5. Resume el estado del proyecto en tus palabras para que yo verifique.
6. Propón cerrar las decisiones abiertas de la sección 5 del HANDOFF antes de redactar nada.

No redactes entregables de B[N+1] hasta que consensuemos las decisiones abiertas.
Comunícate en español neutro.
```

---

*Plantilla v1.0 (sin código) — Adaptada para el proyecto de Gestión de Activos de TI sobre Snipe-IT.*
