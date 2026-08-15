# MAINTENANCE.md — Backlog de pendientes

**Versión:** 1.1
**Proyecto:** Gestión de Activos de TI (Infraestructura) sobre Snipe-IT
**Cierre de:** B0-Diseño · **Actualizado:** B1-Puesta en marcha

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
- **Estado:** **resuelto en B1** — se adoptó Basic Company Support (empresa como atributo, sin FMCS). Ver D-041.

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
- **Estado:** **resuelto en B1** — arrendadora=Supplier nativo; modalidad/contrato/vencimiento=fieldset de campos personalizados; contrato como atributo de agrupación (no entidad). Ver D-042, D-043. Deuda residual sobre ciclo de vida del contrato: M-013.

---

## M-012 — Causa de pérdida (robo/extravío) y acta como artefacto en la rama de daño/pérdida

- **Categoría:** pendiente de definición / deuda de diseño
- **Severidad:** media
- **Detectado en:** B1 (configuración de estados)
- **Descripción:** El estado "Extraviado" (SPECS §6) cubre robo y extravío por igual (misma situación custodial, ver D-050). La distinción robo vs. extravío es de **causa**, no de estado, y debe modelarse en la rama de daño/pérdida (SPECS §8.6, D-019) como atributo del **evento de pérdida**, junto con los datos del trámite de seguro. Además, el **acta ante autoridades** (que el empleado levanta como requisito del seguro en caso de robo) es un **artefacto nuevo** no contemplado en el catálogo de SPECS §10: a diferencia de los demás, no lo genera ni firma TI — es un documento externo que TI **resguarda** adjunto al activo (P4/P5). Definir en **B4**: (1) registro de causa de pérdida robo/extravío en el evento; (2) alta del "acta de robo/pérdida" en SPECS §10 como documento externo resguardado. Relacionado con M-004 (reparto de responsabilidades en daño/pérdida, RH/seguro).
- **Estado:** abierto

---

## M-013 — El contrato como campo de lista no modela su ciclo de vida (entidad-contrato como mejora futura)

- **Categoría:** deuda de diseño / alcance futuro
- **Severidad:** baja (para el requisito actual)
- **Detectado en:** B1 (modelado de arrendamiento)
- **Descripción:** El contrato se modela como campo personalizado tipo lista (D-042/D-043), suficiente para el requisito real (saber a qué contrato pertenece cada activo, filtrable). Pero un campo de lista **no modela el ciclo de vida del contrato**: (1) no distingue vigente/vencido/archivado (los vencidos se acumulan en la lista o, si se quitan, los activos históricos quedan huérfanos); (2) el alta de contrato nuevo es editar una lista de texto; (3) no hay relación estructural contrato↔arrendadora (correlación por convención). También: el **vencimiento se repite por activo** (redundancia; no hay entidad de donde derivarlo). Nada de esto afecta el requisito de hoy. **Reevaluar** una entidad-contrato (o sincronización vía API desde el sistema propio de contratos del usuario) **ante disparadores**: (a) vencimientos en volumen que exijan gestión de estado del contrato; (b) primer contrato multi-arrendador; (c) automatización de conciliación contra facturación. La mitigación de la redundancia del vencimiento probablemente pase por API, no por reestructurar el modelo hoy (P6).
- **Estado:** abierto

---

## M-014 — El fieldset de arrendamiento se asigna por modelo, no universalmente (riesgo de modelos sin fieldset)

- **Categoría:** deuda de diseño / verificación pendiente
- **Severidad:** media
- **Detectado en:** B1 (modelos + campos personalizados)
- **Descripción:** Snipe-IT asigna los fieldsets **a nivel de modelo** (un fieldset por modelo), y **no existe** forma nativa de asignarlo universalmente ni por categoría: no hay bulk edit de modelos, la casilla "Automatically add this to every new fieldset" solo aplica a **fieldsets** futuros (no a modelos), y el import de modelos no acepta columna de fieldset (todo verificado). Consecuencia: un **modelo nuevo creado en el futuro puede quedar sin el fieldset "Arrendamiento"**, y sus activos no mostrarían contrato/vencimiento — quedando **invisibles al reporte de renovaciones** (dolor central) sin dar error. Contradice P3 (el sistema no impide el fallo; depende de disciplina). **Mitigaciones:** (1) modelos creados controladamente en B1/B5 con su fieldset; (2) **regla operativa del ITAM** (B2): todo modelo nuevo se crea con el fieldset "Arrendamiento"; (3) **reporte detectivo (B7)**: "activos sin modalidad/contrato/vencimiento" que cace modelos creados sin fieldset antes de que causen daño. La red detectiva (3) es la mejor aproximación a P3 que la herramienta permite. Reevaluar vía API si el goteo de modelos nuevos se vuelve significativo.
- **Estado:** abierto

---

## M-015 — Bug del formulario de creación manual de activos: "Checkout to" exige usuario

- **Categoría:** verificación pendiente
- **Severidad:** baja
- **Detectado en:** B1 (activo de prueba)
- **Descripción:** En el formulario web de **creación manual** de activos, el bloque "Checkout to" viene con "User" preseleccionado y, si se interactúa con él, exige un usuario obligatorio aunque el status sea deployable ("En almacén") — impidiendo crear el activo sin asignar. Es un bug de formulario conocido (histórico en varias versiones), no comportamiento de diseño. **Rodeo confirmado en la instancia:** crear el activo **sin tocar en absoluto** el switch de "Checkout to" permite guardar sin asignar. **No afecta la carga real** (B5 es por import CSV, que crea activos "En almacén" sin exigir checkout). Relevante solo para el ITAM cuando cree activos sueltos a mano. Registrado para que no sorprenda.
- **Estado:** abierto

---

## M-016 — El importador de usuarios no lleva grupo de permisos ni Manager de Department (regla operativa del ITAM)

- **Categoría:** deuda de diseño / verificación pendiente
- **Severidad:** media
- **Detectado en:** B2 (alta de usuarios)
- **Descripción:** El importador CSV de usuarios de Snipe-IT v8.7.0 **no tiene columna para el grupo de permisos** (bug histórico #4709/#7482, nunca resuelto) ni asigna el **Manager de un Department** (ese campo se setea editando el Department, no la persona; la columna "Manager Username" del CSV llena el *manager personal/jefe*, que es otro atributo). Consecuencia: dar de alta usuarios es un proceso de **tres pasos** —(1) import CSV, (2) asignar grupo a mano/bulk edit, (3) asignar Manager editando el Department—, no un solo import. Un usuario nuevo creado por import **queda sin grupo hasta que alguien se lo asigne**, y un área nueva **queda sin Manager** hasta editarla. Contradice parcialmente P3 (depende de disciplina). **Mitigación / regla operativa del ITAM:** dejar escrito que todo alta de usuario nuevo se completa con la asignación de grupo (paso 2) y, si es responsable de área, la asignación como Manager de su Department (paso 3). Reevaluar vía API si el volumen de altas lo justifica. Relacionado con la regla de fieldset de M-014 (ambas son "cosas que el ITAM debe recordar hacer a mano tras un import").
- **Estado:** abierto

---

## M-017 — Los responsables sin grupo de permisos deben quedar impedidos de iniciar sesión (revisión futura)

- **Categoría:** mejora diferida / verificación pendiente
- **Severidad:** baja
- **Detectado en:** B2 (alta de usuarios)
- **Descripción:** 8 usuarios son **responsables de área que no operan el sistema** (Ignacio Solorzano, Beatriz Vázquez, Héctor Rivera, Alain Jaimes, Pedro Chontal, Paola Hernández, Mario Alba, Daniel Juárez): existen para ser Manager de su Department y firmar resguardos, pero no tienen grupo de permisos. Hoy están **con login deshabilitado** (Activated = 0), lo que los mantiene fuera del sistema. Cuando arranque la operación real y se habiliten logins selectivamente, **verificar que estos responsables sigan sin poder iniciar sesión** (o que, si entran, no vean nada relevante por no tener grupo). No es urgente mientras el login esté deshabilitado. Retomar al definir el arranque de operación (B7) o cuando se habiliten logins.
- **Estado:** abierto

---

*MAINTENANCE.md v1.2 — Actualizado en B2. Últimos IDs: M-017. Los items no se borran; se marcan resueltos. Se agregan con aprobación del responsable.*
