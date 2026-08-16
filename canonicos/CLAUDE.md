# CLAUDE.md — Contexto operativo del proyecto

**Versión:** 1.3
**Proyecto:** Gestión de Activos de TI (Infraestructura) sobre Snipe-IT
**Cierre de:** B0-Diseño · **Actualizado:** B2.7

> Contexto operativo (metodología §3, §4.2): herramientas, actores, accesos, convenciones y
> restricciones. Este documento dice *cómo se trabaja el proyecto*; el *qué* está en SPECS,
> el *por qué* en DECISIONS, el *plan* en BLOCKS.

---

## 1. Qué es el proyecto

Implementar la gestión de activos de hardware del área de Infraestructura de TI sobre **Snipe-IT**, resolviendo el descontrol de inventarios (Excel no confiables, pérdida de trazabilidad, pagos a la arrendadora por no devolución). El diseño completo está en SPECS.md.

**Arranque acotado:** Fase 1 = cómputo-empleados (mayor dolor y volumen). Luego Fase 2 (clientes) y Fase 3 (servidores/red). Ver D-024.

---

## 2. Actores del proyecto

| Rol | Quién | Papel |
|---|---|---|
| **Responsable del proyecto / Director de Infraestructura** | El usuario | Dirige, decide, ejecuta en las herramientas, valida, aprueba. Hoy firma bajas y pases de salida. |
| **IT Asset Manager (ITAM)** | Persona de microinformática (rol nuevo) | Dueño de la disciplina de gestión de activos. Asume la operación una vez estabilizado (D-023). |
| **Técnicos de infraestructura** | ~20 personas (microinformática, redes, servidores) | Operan asignaciones/devoluciones. ~5 son instaladores. |
| **Compras/Activos** | Área independiente | Almacén, CACEN, etiquetado (asset tag), Oracle Assets. Colabora con el proyecto. |
| **RH** | Área | Dispara altas/bajas de empleado. |
| **Legal** | Área | Debe resolver validez de firma digital de responsivas (M-001). |
| **Claude (conversacional)** | Asistente | Diseña, analiza, redacta entregables, guía configuración, mantiene canónicos, genera HANDOFF. No ejecuta en las herramientas. |

**Modelo de trabajo (metodología §2):** el usuario ejecuta en las herramientas (configura Snipe-IT, habla con las áreas, carga datos), guiado por Claude. Claude no tiene acceso a las herramientas; produce diseño, instrucciones paso a paso y entregables, y el usuario los materializa y reporta resultados (a menudo con capturas).

---

## 3. Herramientas y sistemas

| Sistema | Rol en el proyecto | Notas |
|---|---|---|
| **Snipe-IT** (plan hospedado) | Sistema de custodia de activos (lo nuevo) | ~$40 USD/mes. Check-in/out nativo, función EULA con firma, permisos por grupo, adjuntos, import CSV, API REST. Ver D-002. |
| **Jira** (HPD + CACEN) | Orquestación de flujo (solicitud/aprobación; salida/entrada almacén) | Se conserva. No se rediseña el CACEN (D-006). |
| **Oracle Fusion — Assets** | Registro financiero/contable | De Compras/Activos. Recibe el custodio de TI, conciliación mensual (D-005). |
| **Excel** | Inventarios actuales (a reemplazar) | Fuente de la carga masiva (B5), previa limpieza. No confiables. |

**Restricción de datos:** el asset tag de Compras/Activos es el identificador primario compartido (D-004). No se inventa identificador propio de TI.

---

## 4. Convenciones de comunicación (emergieron en B0, mantener)

- **Idioma:** español neutro.
- **Revisor crítico:** el usuario pidió explícitamente que Claude señale cuando algo está mal en el diseño actual o previo, aunque venga del propio usuario, con el razonamiento — no ser un espejo que valida. Esta convención nació de la lección de "se mantuvo la cancelación de la responsiva cuando no convenía" (ver D-015). Aplicar el ojo crítico de forma proactiva.
- **Formato para móvil:** el usuario suele trabajar desde móvil. Preferir bloques de código copiables para comandos y prompts. Preguntas por opciones cortas y mutuamente excluyentes, una a tres por tanda (metodología §12).
- **Decisiones con recomendación marcada:** al trasladar una decisión, acompañarla siempre de recomendación y justificación breve (metodología §12).
- **Consensuar antes de redactar:** no arrancar un bloque redactando el entregable; cerrar primero las decisiones abiertas (metodología §13.5).
- **Gate de lectura de fuentes:** antes de proponer/confirmar/cuestionar algo ya documentado (D-xxx, SPECS, M-xxx), abrir y leer la fuente en el canónico, en el mismo turno; citar la fuente; si no se leyó, declararlo (metodología §1g, §4.4). Verificar vigencia (§4.4d).
- **Validar en la instancia, no en la documentación (lección dura de B2.7):** la documentación de la herramienta (y la memoria de Claude sobre ella) **miente o promete de más**. Toda capacidad de Snipe-IT que el diseño dé por sentada debe **probarse en la instancia con activos desechables** antes de comprometer diseño encima. En B2.7 esto destapó cuatro supuestos falsos sobre el EULA, la ausencia de candados, y descartó dos herramientas alternativas que "en el papel" ganaban. Regla: **para afirmar que la herramienta hace X, se probó X en la instancia** — no se dedujo de la doc. Aplica también a Claude: si Claude va a guiar pasos en una herramienta, que sea con la fuente verificada (doc oficial vía web) o pidiendo al usuario que reporte lo que ve, no de memoria.
- **Nomenclatura de catálogos (D-047):** Title Case como regla general (ej. "Dell Leasing Mexico", "En almacén"), respetando la grafía oficial de marcas (ASUS, GIGABYTE) y las siglas en mayúscula (BIVA, CSC, EMX, MEI, PIP). Terminología: "unidad de negocio" = empresa/Company; "área" = Department (ejes independientes, D-048).
- **Grupos de permisos (D-025, D-053):** los tres grupos en Snipe-IT se llaman **Administrador** (Superadmin), **Operación de Activos** (renombrado en B2 desde "Técnicos de infraestructura", D-051) y **Almacén**. Nota: en la tabla de actores (§2) "Técnicos de infraestructura" sigue nombrando al **rol humano** (las ~20 personas del área); "Operación de Activos" es el **grupo de permisos** en la herramienta. No confundir el rol con el grupo.

---

## 5. Principios de diseño (resumen; detalle en SPECS §2)

Criterio para evaluar cualquier cambio al proceso:

- **P1** La unidad de control es el activo individual, no el documento ni el ticket.
- **P2** El registro es consecuencia del trabajo, no un paso posterior.
- **P3** El sistema impide la inconsistencia; no se confía en la disciplina.
- **P4** Cada evento genera su propio documento inmutable.
- **P5** Un solo lugar para cada cosa.
- **P6** Simplicidad sobre sofisticación.
- **P7** Separar orquestación de flujo (Jira) del registro de activos (Snipe-IT).

Regla de detección: frases como "anexar un Excel" o "actualizar el inventario" como paso separado señalan control mal ubicado o registro desacoplado.

---

## 6. Restricciones y autoridad

- El usuario **tiene autoridad** para exigir "ningún equipo se mueve sin registro". El proceso es preventivo, no solo detectivo.
- Compras/Activos **colabora** con el proyecto (acepta hacer el check-out al técnico, D-012; conocen la iniciativa).
- **Sin PoC previa** (D-026): la validación es la implementación incremental por bloques.
- **Flujos antes que carga masiva** (D-027).
- Snipe-IT **no distingue permisos por categoría de activo** (D-025): la disciplina "almacén solo hace check-out a técnicos" es regla de proceso, no del sistema.

---

## 7. Estructura del repositorio

```
canonicos/          (versionado en git)
  METODOLOGIA.md    (transversal, v1.5)
  SPECS.md
  DECISIONS.md
  DIAGRAMAS.md
  CLAUDE.md
  BLOCKS.md
  MAINTENANCE.md
handoffs/           (NO versionado — en .gitignore; transicionales)
  HANDOFF-B[N].md
```

Los HANDOFF **no se versionan** (son transicionales); van a `handoffs/` con `.gitignore`. Solo los canónicos modificados se comitean en cada cierre (metodología §10.1).

---

*CLAUDE.md v1.3 — Actualizado en B2.7 (lección: validar en instancia). Contexto operativo vivo.*
