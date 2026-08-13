# MAINTENANCE.md — Backlog de pendientes

**Versión:** 1.0
**Proyecto:** Gestión de Activos de TI (Infraestructura) sobre Snipe-IT
**Cierre de:** B0-Diseño

> Backlog de hallazgos y pendientes identificados pero NO resueltos (metodología §9).
> Formato de item: M-NNN, título, categoría, severidad, descripción, bloque donde se detectó, estado.
> Categorías: deuda de diseño · pendiente de definición · mejora diferida · verificación pendiente · alcance futuro.
> Estados: abierto · resuelto · no se hará.

---

## M-001 — Validez de la firma digital de responsivas (consulta a Legal)

- **Categoría:** pendiente de definición
- **Severidad:** alta — **bloqueante de B5.5** (campaña de regularización de responsivas)
- **Detectado en:** B0-Diseño
- **Descripción:** La responsiva actual se definió con Legal. Falta que Legal resuelva si acepta que la responsiva se firme **digitalmente** en Snipe-IT (firma capturada en pantalla/táctil, PDF firmado) con validez para la empresa, o si exige **firma autógrafa en papel**. Si exige papel, el flujo de responsivas cambia (imprimir → firmar a mano → escanear → adjuntar) y la campaña de regularización (B5.5) se vuelve mucho más pesada. Debe resolverse **antes** de arrancar B5.5, para no generar cientos de responsivas de una forma que Legal luego rechace. Ver D-022, SPECS §10.1.
- **Estado:** abierto

---

## M-002 — Formato del documento de responsiva: qué es requisito vs. adaptable (Legal)

- **Categoría:** pendiente de definición
- **Severidad:** media
- **Detectado en:** B0-Diseño
- **Descripción:** Clasificar el formato de la responsiva actual en "exigido por Legal" (cláusulas, redacción, identificación) vs. "incidental/adaptable" (maqueta, tipografía). Si Legal solo exige contenido, la función EULA nativa de Snipe-IT basta. Si exige formato corporativo elaborado, hay que personalizar la plantilla PDF (código, open source). Decisión diferida hasta tener el requisito real. Ver D-022.
- **Estado:** abierto

---

## M-003 — Requisito de evidencia de borrado seguro (auditoría) y herramienta de wipe

- **Categoría:** pendiente de definición / verificación pendiente
- **Severidad:** alta
- **Detectado en:** B0-Diseño
- **Descripción:** Auditoría exige **evidencia** que compruebe el borrado (no basta la constancia). Confirmar con auditoría: (1) qué formato de evidencia requieren — ¿basta registro del movimiento, o exigen certificado técnico emitido por la herramienta de wipe con número de serie y método? (2) Con qué herramienta/método se borra hoy laptops y desktops, y si esa herramienta **emite certificado por equipo**. Si no emite certificado, evaluar migrar a una que sí (el requisito de auditoría es fuerte). También confirmar si hoy laptops/desktops dejan alguna constancia (los servidores/red sí, vía ticket Jira). Ver D-021, SPECS §9.2.
- **Estado:** abierto

---

## M-004 — Reparto de responsabilidades en daño/pérdida (ratificar con áreas)

- **Categoría:** pendiente de definición
- **Severidad:** media
- **Detectado en:** B0-Diseño
- **Descripción:** El reparto de dictamen y resolución patrimonial en daño/pérdida no está definido formalmente. Propuesta a ratificar con RH y Compras/Activos: dictamen **técnico** a TI (ITAM); resolución **patrimonial** según custodio (RH para empleados, Compras/comercial para clientes/arrendadora); **registro contable** de baja/pérdida a Compras/Activos. Llevar a esas áreas para acuerdo formal. Ver D-019, SPECS §8.6 y §11 (filas RACI marcadas "pendiente").
- **Estado:** abierto

---

## M-005 — Segmentación de vista por empresa en Snipe-IT

- **Categoría:** pendiente de definición
- **Severidad:** baja
- **Detectado en:** B0-Diseño
- **Descripción:** Definir en el bloque de configuración si se usa el "full company support" de Snipe-IT para que cada empresa vea solo sus activos, o si la empresa propietaria es solo un atributo de reporte y todo Infraestructura ve todo. Ver D-028, SPECS §5.5.
- **Estado:** abierto

---

## M-006 — Firma del resguardo por ausencia del responsable de área (suplente autorizado)

- **Categoría:** mejora diferida
- **Severidad:** baja
- **Detectado en:** B0-Diseño
- **Descripción:** El responsable de área es fijo (titular). Si resulta un dolor real que el titular no esté presente para firmar el resguardo, retomar el concepto de **suplente autorizado** (uno o dos suplentes pre-autorizados por área que pueden firmar en ausencia del titular, registrando en qué calidad firmaron). No se implementa ahora (P6); se retoma con datos reales de frecuencia. Ver D-039.
- **Estado:** abierto

---

## M-007 — Estrategia de rescate de responsivas históricas (esfuerzo según auditoría/legal)

- **Categoría:** pendiente de definición
- **Severidad:** media
- **Detectado en:** B0-Diseño
- **Descripción:** Se definió que **todo equipo con usuario debe tener responsiva** (recuperada o generada), como campaña B5.5. Falta decidir el **esfuerzo de rescate** de responsivas viejas: ¿migración masiva vía API (si están digitalizadas y organizadas) o recuperación/generación manual en el mismo pase que la reconciliación física? Dado que las viejas están dispersas (físico, repositorios personales), la vía realista es manual, combinada con la reconciliación física. Confirmar si auditoría/legal exige la responsiva de cada equipo desde el día uno (obliga a más esfuerzo) o si la campaña puede ejecutarse en un pase razonable. Ver B5.5 en BLOCKS.
- **Estado:** abierto

---

## M-008 — Formalización futura del proceso administrativo de venta/compra

- **Categoría:** alcance futuro
- **Severidad:** baja
- **Detectado en:** B0-Diseño
- **Descripción:** El alcance de TI en venta/compra al fin de arrendamiento se limitó a registrar la transición del activo (D-034). Si Compras/Activos define el proceso administrativo completo (gestión con arrendadora, valor residual, documento de compraventa), retomar para integrarlo. Por ahora fuera de alcance.
- **Estado:** abierto

---

## M-009 — Integración técnica CACEN ↔ Snipe-IT (fase posterior)

- **Categoría:** mejora diferida
- **Severidad:** baja
- **Detectado en:** B0-Diseño
- **Descripción:** El amarre CACEN ↔ Snipe-IT se hace por proceso (disciplina), no técnico, al inicio (D-006). Evaluar en fase posterior una integración técnica vía API (que un movimiento CACEN dispare/valide el check-out/check-in en Snipe-IT automáticamente), si el amarre por proceso muestra fricción. No es necesario para arrancar.
- **Estado:** abierto

---

## M-010 — Concurrencia de salida entre técnicos instaladores (observar frecuencia real)

- **Categoría:** verificación pendiente
- **Severidad:** baja
- **Detectado en:** B0-Diseño
- **Descripción:** La concurrencia (dos técnicos pidiendo las mismas series al CACEN) se maneja por coordinación ligera entre los ~5 instaladores, sin motor de reservas (D-013). Observar en operación real con qué frecuencia ocurre colisión. Si resulta un dolor recurrente, evaluar un mecanismo más formal, con datos reales en mano.
- **Estado:** abierto

---

## M-011 — Modelado del contrato de arrendamiento en Snipe-IT

- **Categoría:** verificación pendiente
- **Severidad:** media
- **Detectado en:** B0-Diseño
- **Descripción:** El contrato de arrendamiento es una entidad de catálogo (D-037), pero el concepto de "contrato" no es tan nativo en Snipe-IT como ubicación o empresa. Definir en el bloque de configuración (B1) cómo se modela exactamente (campos nativos de arrendamiento del activo, campos personalizados, o una entidad auxiliar) para que el reporte de vencimientos por contrato funcione. Ver D-032, D-037, SPECS §5.9.
- **Estado:** abierto

---

*MAINTENANCE.md v1.0 — Cierre de B0-Diseño. Los items no se borran; se marcan resueltos. Se agregan con aprobación del responsable.*
