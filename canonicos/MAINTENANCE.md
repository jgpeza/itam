# MAINTENANCE.md — Backlog de pendientes

**Versión:** 1.3
**Proyecto:** Gestión de Activos de TI (Infraestructura) sobre Snipe-IT
**Cierre de:** B0-Diseño · **Actualizado:** B2.7-Auditoría de viabilidad y evaluación de herramienta

> Backlog de hallazgos y pendientes identificados pero NO resueltos (metodología §9).
> Formato de item: M-NNN, título, categoría, severidad, descripción, bloque donde se detectó, estado.
> Categorías: deuda de diseño · pendiente de definición · mejora diferida · verificación pendiente · alcance futuro.
> Estados: abierto · resuelto · no se hará.

---

## M-001 — Validez de la firma digital de responsivas (consulta a Legal)

- **Categoría:** pendiente de definición
- **Severidad:** ~~alta — bloqueante de B5.5~~ → **RESUELTO en B2.7**
- **Detectado en:** B0-Diseño · **Resuelto en:** B2.7
- **Descripción:** La responsiva actual se definió con Legal. Faltaba que Legal resolviera si aceptaba firma **digital** en Snipe-IT o exigía **firma autógrafa en papel**.
- **Resolución (B2.7):** El manejo actual **es en papel y Legal lo prefiere así** — la firma física es suficiente e incluso preferida por Legal. El manejo digital había sido **propuesta nuestra** (se pensaba que ayudaría a la operación y forzaría el cumplimiento), no un requisito legal. Dado que además se verificó en instancia que Snipe-IT **no fuerza** el cumplimiento documental de todas formas (D-057), la premisa que justificaba lo digital se cae. **Decisión:** responsivas y acuses se manejan en papel + escaneo + adjunto (ver D-056). Esto **desbloquea B5.5** (ya no depende de una definición pendiente de Legal). Queda como cierre de M-001; el detalle de formato sigue en M-002.
- **Estado:** resuelto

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

## M-018 — Fricción de estados: un activo asignado al custodio final se ve como "\<label previo\> + Deployed", no como "asignado"

- **Categoría:** deuda de diseño / límite de herramienta
- **Severidad:** media
- **Detectado en:** B2.7 (validación del flujo de asignación en instancia)
- **Descripción:** Al hacer check-out de un activo Deployable, Snipe-IT le sobrepone el meta-estado **"Deployed"** pero conserva visible el **status label de abajo** (el que tenía: "En almacén" o "En tránsito (técnico)"). Como no hay label "Asignado" (D-055 explica por qué no puede haberlo), un equipo con su custodio final se muestra como, p. ej., "En tránsito (técnico) + Deployed" o "En almacén + Deployed" — la vista de estado **no refleja limpiamente "asignado a custodio final"**. La distinción real tránsito/asignado se obtiene por el **tipo de custodio** (técnico vs. no-técnico), no por el label (D-055). Es uno de los "huecos core" a manejar en el rediseño B3+B4: decidir la mejor convención dentro de lo que Snipe-IT permite (p. ej. qué label fijar en el segundo movimiento, aceptando que dependerá de disciplina, o vivir con la imperfección de la vista y apoyarse en el custodio). Reevaluar vía API/custom si se vuelve crítico.
- **Estado:** abierto

---

## M-019 — Multi-activo documental: ¿folio que amarra o PDF duplicado por activo? (decidir en B3+B4)

- **Categoría:** pendiente de definición
- **Severidad:** media
- **Detectado en:** B2.7 (patrón documental)
- **Descripción:** Los documentos físicos (responsiva, acuse, entrega de obsoletos) son **multi-activo** (un evento ampara varios equipos), pero Snipe-IT **no tiene entidad "evento"**: los adjuntos (Files) se cuelgan del **activo individual**. Queda por decidir en B3+B4 el patrón: (a) subir el PDF a **un activo ancla** del lote y en los demás registrar el **folio** como amarre consultable (respeta P5, no duplica, pero requiere validar que el folio agrupe bien al buscarlo); (b) **duplicar** el PDF en cada activo del lote (autocontenido pero redundante, contra P5; tolerable para lotes de 3-4 equipos). La trazabilidad de "quién tiene qué" NO depende del documento — la lleva Snipe-IT nativamente por activo (D-010/D-015) — así que el documento es solo respaldo legal, lo que relaja la exigencia. Pendiente: validar en instancia si el folio en un campo consultable agrupa los activos del evento.
- **Estado:** abierto

---

## M-020 — Acuse de devolución y candados de cumplimiento no son nativos → reportes detectivos (diseñar en B3+B4, configurar en B7)

- **Categoría:** deuda de diseño
- **Severidad:** media-alta
- **Detectado en:** B2.7 (validación de devolución/candados en instancia)
- **Descripción:** Verificado en instancia (ver D-057): el check-in **no genera acuse firmable** (el EULA es exclusivo del check-out), **no exige evidencia de borrado** para cerrarse, y el check-out **no exige responsiva firmada**. El cumplimiento se logrará por **control detectivo**: reportes que cacen (1) activos asignados sin responsiva adjunta; (2) devoluciones cerradas sin evidencia de borrado adjunta (para categorías que lo requieren, D-008/D-021); (3) equipos sin folio de documento; (4) "pendientes de devolución a arrendadora" (dolor económico raíz). Estos reportes se **diseñan** en el rediseño B3+B4 y se **configuran** en B7. Ligado a M-004 (evidencia de borrado) y a la debilidad de reportes de Snipe-IT (verificar alcance del reporting nativo; ver M-021).
- **Estado:** abierto

---

## M-021 — Reporte de aging de tránsito y otros reportes: alcance del reporting nativo de Snipe-IT sin verificar

- **Categoría:** verificación pendiente
- **Severidad:** media
- **Detectado en:** B2.7 (tendencia observada, no probada a fondo)
- **Descripción:** El diseño necesita reportes que Snipe-IT podría no dar nativamente: **aging de tránsito** ("activos cuyo custodio es un técnico, ordenados por días desde el check-out", ancla de D-055), vencimientos de arrendamiento por rango, pendientes de devolución, y los reportes detectivos de M-020. En B2.7 no se probó a fondo el reporting, pero la tendencia (reporting nativo flojo) sugiere que varios requerirán **exportación + procesamiento externo** o **API**. Verificar en B3+B4/B7 qué se logra nativo y qué necesita apoyo externo. No bloquea el rediseño de flujos, pero condiciona B7.
- **Estado:** abierto

---

## M-022 — Modelo de alta de clientes (Fase 2) sin revolverlos con usuarios internos

- **Categoría:** alcance futuro (Fase 2)
- **Severidad:** media (para Fase 2)
- **Detectado en:** B2.7
- **Descripción:** Para Fase 2 (hardware en clientes) hay que definir cómo se dan de alta los **clientes** como custodios sin mezclarlos con los usuarios internos en el mismo catálogo de Users (sería "sucio"). El custodio-cliente no es un User: es una **entidad** (institución) + **sitio** + **contacto** que firma el acuse (D-009), modelo distinto al de empleados. Preguntas abiertas: ¿partición/segmentación separada?; ¿aplica aquí algún aislamiento de vista que para *empresas propietarias* se descartó (D-041, FMCS), dado que la pregunta cliente vs. interno es distinta de empresa propietaria? Nota: el patrón documental validado en B2.7 (papel + adjunto en Files) también servirá para el acuse de instalación de cliente; lo que falta es el **modelo de datos** del custodio-cliente. No se resuelve ahora (Fase 1 acotada, D-024); se retoma al diseñar Fase 2.
- **Estado:** abierto

---

*MAINTENANCE.md v1.3 — Actualizado en B2.7. Últimos IDs: M-022. M-001 resuelto. Los items no se borran; se marcan resueltos. Se agregan con aprobación del responsable.*
