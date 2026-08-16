# DECISIONS.md — Registro de decisiones estructurales

**Versión:** 1.5
**Proyecto:** Gestión de Activos de TI (Infraestructura) sobre Snipe-IT
**Cierre de:** B0-Diseño · **Actualizado:** B2.7-Auditoría de viabilidad y evaluación de herramienta

> Formato ADR ligero (metodología §8). Las decisiones **no se reescriben**: si una se
> revisa, se agrega una nueva que la reemplaza, se referencian mutuamente, y la vieja
> se marca en su campo Estado con la retro-liga a la nueva (metodología §4.4d).
> Estados posibles: vigente / revisada / revertida.

---

## D-001 — La causa raíz es de fuente de verdad y disciplina, no de herramienta

**Estado:** vigente
**Contexto:** El descontrol de inventarios podía atribuirse a "mala herramienta" o "gente indisciplinada". Diagnosticar mal la causa lleva a soluciones que no funcionan.
**Decisión:** Se establece que las causas raíz son tres: (1) no hay fuente de verdad única; (2) la actualización del inventario está desacoplada del trabajo (paso opcional posterior); (3) el diseño previo puso la integridad en manos de la disciplina, no del sistema.
**Alternativas consideradas:** Atribuirlo a falta de capacitación/disciplina del equipo (descartado: el patrón es estructural — los procesos de alto volumen y baja ceremonia se caen sistemáticamente, los de bajo volumen y alta formalidad se sostienen; no es cuestión de voluntad).
**Consecuencias:** Todo el diseño se orienta a atacar estas tres causas (ver principios P1–P7 en SPECS §2). La solución no es "capacitar más" sino rediseñar para que el registro sea consecuencia del trabajo y el sistema impida la inconsistencia.

---

## D-002 — Herramienta: Snipe-IT (plan hospedado), no Jira Assets

**Estado:** vigente — **ratificada en B2.7** (ver D-059: evaluación de alternativas en instancia; Snipe-IT confirmado como la mejor opción para el core de custodia)
**Contexto:** El intento previo con Jira JSM + Jira Assets se abandonó tras ~3 semanas: demasiada configuración frágil, dependiente de la disciplina del agente; una desviación en el formulario dejaba la base inconsistente sin detección.
**Decisión:** Se adopta **Snipe-IT** en su **plan hospedado** (~$40 USD/mes) como sistema de custodia de activos. Se descarta continuar con Jira Assets.
**Alternativas consideradas:**
- *Jira Assets con modelo de "libro de movimientos"*: reaprovecha lo pagado, pero sigue en el ecosistema que ya frustró; alta fragilidad de configuración.
- *EZOfficeInventory*: excelente y más pulido, SaaS puro, usuarios ilimitados; descartado por ser más generalista y con costo que escala por volumen de ítems. Snipe-IT es el nicho exacto (custodia de hardware de TI) con menor superficie de configuración.
- *ManageEngine AssetExplorer*: bueno si se sumara descubrimiento por red y licencias; más de lo necesario hoy.
- *Suites enterprise (ServiceNow, Ivanti)*: sobradas y caras.
- *Self-hosted de Snipe-IT*: descartado para no cargar con servidor, respaldos y actualizaciones; el hospedado quita esa carga.
**Consecuencias:** El check-in/check-out nativo de Snipe-IT resuelve por diseño el problema de "equipo asignado a quien ya no está". Menor superficie de configuración = menos formas de que el agente active lo que no debe. La integración con CACEN se hará por proceso, no técnica al inicio (ver D-006). Jira se conserva solo para orquestación de flujo (ver D-003, P7).

---

## D-003 — Tres sistemas con fronteras claras de propiedad del dato

**Estado:** vigente
**Contexto:** Múltiples sistemas (Jira, el futuro Oracle Assets, los Excel) sin definir cuál manda para cada dato producían discrepancias.
**Decisión:** Jira = orquestación de flujo (solicitud/aprobación/CACEN). Snipe-IT = custodia operativa (estado, ubicación, asignación, historial, artefactos), fuente de verdad de "quién tiene qué y dónde". Oracle Fusion Assets = registro financiero/contable, fuente de verdad del dato contable. Los Excel se eliminan como registro formal.
**Alternativas consideradas:** Que Oracle llevara también la asignación operativa (descartado: el área confirmó que Oracle será solo financiero/contable, y solicita que TI le provea el custodio para conciliar).
**Consecuencias:** Snipe-IT provee el custodio a Oracle periódicamente (ver D-005). Separación limpia que evita duplicación y conflictos (P7).

---

## D-004 — El asset tag de Compras/Activos es el identificador primario compartido

**Estado:** vigente
**Contexto:** TI podría usar un identificador propio o el asset tag que asigna y pega Compras/Activos.
**Decisión:** El **asset tag** que asigna Compras/Activos es el identificador primario, y en Snipe-IT es el `asset tag` nativo. Se registra también el número de serie. No se inventa un identificador propio de TI. El "No. Inv. CENCOR" de la responsiva actual = este asset tag.
**Alternativas consideradas:** Identificador propio de TI (descartado: crearía dos lenguajes de identificación y discrepancias en conciliaciones).
**Consecuencias:** Los dos mundos (registro físico de Compras/Activos y custodia de TI) hablan el mismo idioma de identificación. Facilita conciliación con Oracle.

---

## D-005 — Conciliación con Oracle: periódica (mensual), no en tiempo real

**Estado:** vigente
**Contexto:** Oracle necesita el custodio (que provee TI). La sincronización podía ser en vivo o periódica.
**Decisión:** La conciliación Snipe-IT → Oracle del custodio es **mensual**, no en tiempo real. Se modela como proceso periódico fuera del flujo de cada evento.
**Alternativas consideradas:** Integración en tiempo real (descartado: reintroduce el tipo de integración frágil que se quiere evitar; el dato de custodio no requiere latencia baja).
**Consecuencias:** Menos acoplamiento. La conciliación no se dibuja como paso final de cada asignación/devolución sino como proceso aparte (SPECS §12).

---

## D-006 — El CACEN no se rediseña; el proceso de TI se engancha a él

**Estado:** vigente
**Contexto:** El CACEN (salida/entrada de almacén, de Compras/Activos) ya está productivo. Se quería tocar lo mínimo el proceso de otras áreas.
**Decisión:** El CACEN se mantiene tal cual y se usa como **disparador obligatorio**: cada salida CACEN obliga a un check-out en Snipe-IT; cada entrada CACEN obliga a un check-in. La integración es por **proceso (disciplina), no técnica** al inicio; la integración técnica vía API queda como fase posterior.
**Alternativas consideradas:** Integración técnica CACEN↔Snipe-IT desde el arranque (diferida: añade complejidad; el amarre por proceso basta para empezar).
**Consecuencias:** Compras/Activos no cambia su operación. TI engancha su registro al evento que ya ocurre. El folio del CACEN queda en el movimiento de Snipe-IT como hilo de cruce entre ambos sistemas.

---

## D-007 — Custodia en dos niveles: tránsito (técnico) y final

**Estado:** vigente
**Contexto:** Entre la salida de almacén y la asignación final pueden pasar semanas. El diseño previo no modelaba ese tramo; era un hueco donde se perdían equipos (causa directa de pagos a la arrendadora por no devolución). Compras/Activos exige, con razón, un custodio durante ese tránsito.
**Decisión:** Se modela **custodia de tránsito**: al salir de almacén, el equipo queda a nombre del **técnico** (estado "pendiente de asignar"), plenamente responsable, hasta la asignación final al custodio. La salida de almacén y la asignación final son **dos movimientos separados**.
**Alternativas consideradas:** Que el técnico nunca sea custodio y el equipo pase directo de almacén a asignado (descartado: deja el tramo de tránsito sin responsable, que es justo el hueco actual). Nota: para **reparación** sí aplica que el técnico no sea custodio (ver D-017) — son situaciones distintas.
**Consecuencias:** Habilita el **reporte de aging**: equipos demasiado tiempo en tránsito con un técnico saltan como alerta temprana. Convierte la exigencia de Compras/Activos en un control útil.

---

## D-008 — "Requiere borrado" es propiedad de la categoría, no decisión del técnico

**Estado:** vigente
**Contexto:** El borrado seguro aplica a equipos con datos (laptop, desktop, servidor) pero no a otros (monitor, teléfono básico, cable). Dejarlo a criterio caso por caso del técnico lo vuelve inconsistente.
**Decisión:** "Requiere borrado seguro" es una **propiedad de la categoría** del activo. La categoría dispara el requisito automáticamente; no es decisión del técnico en cada movimiento.
**Alternativas consideradas:** Decidir caso por caso (descartado por P3: el sistema debe imponer el control, no confiarlo al criterio).
**Consecuencias:** El check-in de un equipo de categoría "con datos" exige el borrado con evidencia; el de un monitor no lo pide. Uniforme y automático.

---

## D-009 — Ubicación de cliente: Institución + Sitio, sitio como catálogo independiente

**Estado:** vigente
**Contexto:** Los clientes son bancos con múltiples ubicaciones. Identificar solo por banco revuelve equipos de sitios distintos. Algunos sitios son datacenters de terceros que alojan varias instituciones.
**Decisión:** La ubicación de cliente se modela con dos ejes: **Institución** (el banco) y **Sitio** (ubicación física). Ambos obligatorios para un activo con cliente. El **sitio es un catálogo propio, independiente de la institución** (para soportar datacenters compartidos como Equinix, KIO, DataPark).
**Alternativas consideradas:** Un solo campo "cliente" (descartado: un banco tiene varios sitios). Sitio dependiente de institución (descartado: no soporta datacenters de terceros compartidos).
**Consecuencias:** Se requiere construir el catálogo de sitios. El custodio de cliente es la **entidad** (banco); un **contacto** firma el acuse de instalación.

---

## D-010 — La unidad de control es el activo, no el documento ni el ticket

**Estado:** vigente
**Contexto:** El diseño previo trataba documentos/tickets como unidad de control (ej.: "cancelar la responsiva" en devolución; "anexar un Excel" al ticket de entrada). Esto se rompe con devoluciones parciales y degrada el registro.
**Decisión:** Se adopta como principio (P1) que la unidad de control es el **activo individual**. Los documentos agrupan activos por conveniencia de un evento pero no controlan el estado. Cada activo tiene su ciclo propio (check-in/out por activo).
**Alternativas consideradas:** Mantener el documento/ticket como unidad (descartado: causa el desajuste de devoluciones parciales y registros en anexos no validables).
**Consecuencias:** Devoluciones, asignaciones y borrados operan por activo. Los documentos se vuelven registros de evento inmutables (P4, ver D-015). Regla de detección: frases como "anexar un Excel" o "registrar en el ticket" señalan control mal ubicado.

---

## D-011 — Aprobación de solicitudes: director del área solicitante

**Estado:** vigente
**Contexto:** Definir quién aprueba las solicitudes de equipo.
**Decisión:** Hoy aprueba el **director del área** solicitante. Se refleja así en el RACI (AprA = A/R en la aprobación).
**Alternativas consideradas:** Jefe directo o comité (el comité de compras existe para renovaciones, pero la aprobación de la solicitud de equipo la hace el director del área).
**Consecuencias:** El flujo de aprobación en Jira se configura hacia el director del área.

---

## D-012 — Check-out al técnico lo hace Compras/Activos en la entrega (Modelo B)

**Estado:** vigente
**Contexto:** El check-out al técnico (custodia de tránsito) podía hacerlo el propio técnico (Modelo A) o un punto de control en la entrega (Modelo B). Compras/Activos está dispuesto a colaborar.
**Decisión:** **Modelo B:** Compras/Activos hace el check-out al técnico **en el momento de la entrega**, como parte de su punto de control ya existente. El equipo no se entrega sin quedar registrado a nombre del técnico.
**Alternativas consideradas:** Modelo A (el técnico se auto-registra) — descartado por depender de que lo haga en el momento y no "al rato" (el patrón que desordenó el Excel). Modelo B es preventivo (P3).
**Consecuencias:** Requiere que Compras/Activos tenga acceso acotado a Snipe-IT (ver D-025). El registro ocurre pegado a la entrega física, cerrando el mini-hueco del trayecto.

---

## D-013 — Concurrencia de salida: coordinación ligera entre ~5 técnicos, sin motor de reservas

**Estado:** vigente
**Contexto:** Compras/Activos exige número de serie en el CACEN de salida (unidades específicas), lo que reintroduce riesgo de colisión (dos técnicos pidiendo las mismas series). Snipe-IT no tiene un estado nativo robusto de "reservado".
**Decisión:** No se implementa mecanismo de reservas en Snipe-IT. La concurrencia entre los **~5 técnicos instaladores** se maneja por **coordinación ligera entre ellos** (avisarse qué series piden), más consulta previa de disponibles en Snipe-IT. Se observa la frecuencia real de colisión antes de construir algo más.
**Alternativas consideradas:** Función "requestable assets" de Snipe-IT o un motor de reservas (descartado por P6: sobreingeniería para 5 personas que se coordinan; el traslape real será raro).
**Consecuencias:** Si la colisión resulta un dolor recurrente con datos reales, se reevalúa. Por ahora, regla de proceso, no de sistema.

---

## D-014 — Motivo y destino de la devolución son dimensiones independientes

**Estado:** vigente
**Contexto:** El diseño podía tratar cada combinación motivo×destino como un flujo distinto, o separarlos.
**Decisión:** El **motivo** (por qué regresa: baja, ya no requiere, baja de servicio, renovación, daño/pérdida) y el **destino** (a dónde va: almacén-conservar, almacén-baja, reparación) son **dimensiones independientes**. El motivo dispara la devolución; el destino define artefactos y candados.
**Alternativas consideradas:** Un flujo por combinación (descartado: árbol gigante e inmanejable; es una matriz, no un árbol).
**Consecuencias:** Un mismo motivo (ej. renovación) puede terminar en cualquier destino. Simplifica el diagrama y el proceso.

---

## D-015 — Devolución: acuse propio por activo; la responsiva original queda intacta

**Estado:** vigente
**Contexto:** El diseño previo "cancelaba la responsiva" en la devolución. Esto se rompe si el custodio devuelve solo parte del lote que amparaba la responsiva (ej. 1 monitor de 4 equipos): no hay match entre la responsiva y lo devuelto.
**Decisión:** Cada devolución genera un **acuse de devolución con folio propio** que ampara **solo lo efectivamente devuelto**. La **responsiva original queda intacta** (documento histórico del evento de entrega, inmutable, P4). El estado real "qué tiene hoy el custodio" lo da el sistema (check-outs vigentes) + los acuses.
**Alternativas consideradas:** Cancelar/modificar la responsiva original (descartado: rompe con devoluciones parciales; modificar documentos firmados es un lío de versiones y firmas). Reflejar devoluciones parciales en la responsiva (descartado por lo mismo).
**Consecuencias:** Documentos inmutables por evento; el sistema es la foto del estado actual. Resuelve el desajuste de devoluciones parciales. El acuse lo firma quien entrega (si está) y quien recibe (TI siempre está), lo que también resuelve el caso de baja de empleado ausente.

---

## D-016 — Baja de activo: candado de hoja firmada por el Director de Infraestructura

**Estado:** vigente
**Contexto:** La baja por obsolescencia/daño es un evento sensible (auditado, con impacto contable).
**Decisión:** El destino "baja" exige una **hoja de baja firmada por el Director de Infraestructura** como **condición obligatoria** para completar la transición a "dado de baja". Formato ya existe (Excel).
**Alternativas consideradas:** Baja sin firma o con firma de menor nivel (descartado: es un control patrimonial que amerita autoridad).
**Consecuencias:** El estado "dado de baja" no se cierra sin el documento adjunto. En Snipe-IT, la baja se reserva al grupo Administrador (ver D-025).

---

## D-017 — Reparación es un estado que recuerda el origen, no una reasignación al técnico

**Estado:** vigente
**Contexto:** Hoy el equipo que va a reparación "regresa al técnico que lo mandó". Eso vuelve al técnico un custodio de negocio y crea un limbo.
**Decisión:** La reparación es un **estado del activo** ("en reparación"), no una reasignación de custodia. El sistema **recuerda de dónde salió** (empleado/cliente/almacén). Al regresar reparado, vuelve **a su origen** por defecto, o a almacén si ya no aplica (empleado que se fue, cliente que canceló).
**Alternativas consideradas:** El técnico como custodio del equipo en reparación (descartado: crea limbo y pierde el origen real). Nota: esto contrasta con D-007 (tránsito) deliberadamente — asignación y reparación son situaciones distintas.
**Consecuencias:** El técnico es ejecutor del movimiento, no custodio. Cierra el ciclo de reparación de forma trazable.

---

## D-018 — Reubicación directa cliente A → cliente B con eventos registrados en orden

**Estado:** vigente
**Contexto:** Es común que un técnico retire equipo de un cliente y lo instale en otro sin pasar por almacén. Hoy es un hueco de trazabilidad.
**Decisión:** Se modela como subproceso propio con secuencia registrada **en orden**: check-in de A → borrado seguro con evidencia → check-out a B → acuse de instalación firmado por contacto de B. Aunque físicamente no toque almacén, ambos eventos (salida de A, entrada a B) quedan registrados.
**Alternativas consideradas:** Un movimiento único e instantáneo A→B (descartado: no deja lugar para el borrado en medio ni registra ambos eventos).
**Consecuencias:** No se pierde rastro en traslados entre clientes. El borrado cabe en su lugar lógico (un equipo no lleva datos de un banco a otro).

---

## D-019 — Daño/pérdida: rama especial con dictamen y resolución patrimonial (reparto pendiente)

**Estado:** vigente (con parte pendiente de ratificar)
**Contexto:** El reemplazo por daño o pérdida es un motivo real con implicaciones patrimoniales (conecta con la responsabilidad de la responsiva). No estaba modelado.
**Decisión:** Se añade como motivo con rama especial: se **dictamina la causa** (mal uso vs. falla vs. pérdida); si es imputable, aplica la responsiva (reparación/reposición); equipo perdido se marca **"extraviado"** (no vuelve a almacén) y se coordina reposición/cobro. **Propuesta de reparto** (pendiente de ratificar con las áreas): dictamen **técnico** a TI (ITAM); resolución **patrimonial** según custodio — RH para empleados, Compras/comercial para clientes/arrendadora; **registro contable** de la baja/pérdida a Compras/Activos (dueños de Oracle Assets).
**Alternativas consideradas:** Asignar todo el dictamen a Compras/Activos (descartado: no tienen criterio técnico del daño ni autoridad laboral para el cobro). No modelar el caso (descartado: es real y patrimonialmente relevante).
**Consecuencias:** El reparto queda como **decisión abierta** a ratificar con RH y Compras/Activos (ver MAINTENANCE). El RACI marca esas filas como "pendiente".

---

## D-020 — Pase de salida: no-laptop que sale de Torre Esmeralda II (revisada en B0)

**Estado:** vigente
**Contexto:** El pase de salida (firmado por el Director) lo exige la seguridad del edificio Torre Esmeralda II (arrendador del inmueble) para equipo que sale de **ese** edificio. Se precisó en B0 que no es un control universal de todo cruce de puerta.
**Decisión:** El pase se dispara por **dos condiciones combinadas**: el equipo **no es laptop** Y **sale físicamente de Torre Esmeralda II**. Aplica sin importar el custodio ni si la salida es temporal o definitiva, mientras salga de ese edificio (incluye empleado que se lleva torreta/monitores/desktop a casa; salida a cliente; devolución a arrendadora desde el edificio; reparación externa desde el edificio). **No aplica** a equipo que nunca cruza Torre Esmeralda II — p. ej. servidores/red en datacenters externos que se retiran directo del datacenter (esos sitios tienen su propio control, ajeno a TI). El formato ya existe (TI, en **Word**); ahora **se resguarda** ligado al activo.
**Alternativas consideradas:** Aplicarlo a todo no-laptop que cruce cualquier puerta (descartado: equipo en datacenter externo no cruza TE-II y no lleva el pase de TI). Aplicarlo solo a salidas hacia cliente (descartado: un empleado que se lleva una desktop a casa también saca equipo de TE-II).
**Consecuencias:** Firma el Director de Infraestructura. Se cierra el hueco de pases no resguardados. La condición se ata a la ubicación de salida, no solo al tipo de equipo.

---

## D-021 — Borrado seguro: transversal en recepción, obligatorio con evidencia, con excepción para reparación

**Estado:** vigente
**Contexto:** El borrado protege la información; se dispara porque el equipo trae datos, no por su destino. Es tema auditado y la auditoría exige **evidencia** que compruebe el borrado, no solo constancia. Un equipo dañado que va a reparación puede no poder borrarse.
**Decisión:** El borrado seguro es **control transversal en la recepción**, **antes** de decidir el destino. Es **condición para cerrar el check-in**: registrar resultado + **adjuntar evidencia**. Salidas válidas: hecho (con evidencia) / no aplica (categoría sin datos, D-008) / destrucción física del medio. **Excepción documentada:** equipo que va a reparación puede salir **sin borrado**, como decisión consciente y registrada; borrado diferido al regresar si aplica. Uniforme para todo tipo de equipo.
**Alternativas consideradas:** Borrado en la rama de baja únicamente (descartado: un equipo que va a almacén-conservar para reasignarse también debe borrarse — es fuga si no). Bastar con constancia sin evidencia (descartado: auditoría exige evidencia). Borrado obligatorio sin excepción (descartado: imposible para equipo dañado que no enciende).
**Consecuencias:** Cierra el hueco actual (servidores/red documentados, laptops en tierra de nadie). La validación de que la evidencia sea genuina se hace por auditoría de muestreo (la herramienta obliga a adjuntar, no valida contenido). Pendiente confirmar con auditoría el formato de evidencia y con qué herramienta se borra (ver MAINTENANCE).

---

## D-022 — Responsivas con EULA nativo de Snipe-IT; dos variantes por categoría

**Estado:** **REVISADA en B2.7 — ver D-056** (la premisa "EULA nativo soporta las responsivas del diseño" se desmintió al validar en instancia: el EULA se ata a categoría y no a custodio, se dispara en todo check-out incluido el tránsito, no permite elegir texto al vuelo, y la firma es por activo y no por evento. D-056 la reemplaza con manejo documental por fuera + adjunto). Se conserva íntegra abajo como registro histórico.
**Contexto:** Las responsivas deben tener logo, formato y validez. La actual (CENCOR) se definió con Legal. Hay dos tipos de equipo: personal (con responsabilidad patrimonial) y de área/espacio (sin ella).
**Nota de terminología:** Snipe-IT llama **EULA** (*End User License Agreement*, heredado del software) a su función de texto de aceptación con firma. Aquí esa función se usa para las **responsivas**; "función EULA de Snipe-IT" = mecanismo para mostrar el texto de la responsiva y capturar la firma.
**Decisión:** Se usa la **función EULA nativa** de Snipe-IT: logo (branding), texto legal de la responsiva, datos del activo autocompletados, firma digital capturada, PDF firmado. **Dos variantes por categoría**: responsiva individual (con responsabilidad patrimonial) y carta de resguardo de área (sin responsabilidad patrimonial, firma el responsable de área). Documentos **multi-activo** vía check-out masivo + folio común. La responsiva CENCOR encaja (título + tabla + 3 párrafos + firma; "No. Inv. CENCOR" = asset tag).
**Alternativas consideradas:** Personalizar la plantilla PDF por código desde el inicio (diferido: solo si Legal exige formato corporativo elaborado que el editor de EULA — texto plano/markdown — no da). Mantener el formato por fuera y solo adjuntar (último recurso: reintroduce paso manual).
**Consecuencias:** **Pendientes con Legal** (ver MAINTENANCE): (1) qué del formato es requisito vs. adaptable; (2) **crítico**: validez de firma digital vs. exigencia de firma autógrafa en papel (condiciona todo el flujo de responsivas).

---

## D-023 — Rol dedicado: IT Asset Manager, dueño de la disciplina

**Estado:** vigente
**Contexto:** La gestión de activos no era responsabilidad de nadie en particular; estaba repartida entre técnicos que la hacían "además de" su trabajo. Lo que es de todos es de nadie.
**Decisión:** Se crea el rol **IT Asset Manager (ITAM)**, asignado a una persona del área de microinformática, como **dueño de la disciplina** (la "A" en casi todo el RACI: rinde cuentas de la integridad del registro). Transición: el responsable del proyecto (Director de Infraestructura) opera/supervisa al inicio y **delega al ITAM una vez implementado y estabilizado**.
**Alternativas consideradas:** Mantener la gestión repartida entre técnicos (descartado: es la causa de fondo del descontrol). 
**Consecuencias:** Las firmas y autoridad que hoy son del Director (bajas, pases de salida) permanecen en ese rol (hoy, el propio responsable). El ITAM asume la operación de la gestión.

---

## D-024 — Alcance por fases: cómputo-empleados primero

**Estado:** vigente
**Contexto:** Hay tres inventarios (cómputo-empleados, hardware-clientes, servidores/red). El de cómputo-empleados es el de mayor dolor y volumen; el de servidores/red es estático y de bajo dolor.
**Decisión:** El proyecto arranca acotado a **cómputo-empleados** (Fase 1, B1–B7), se estabiliza a producción, y luego replica: Fase 2 (clientes), Fase 3 (servidores/red). Las fases 2 y 3 no se detallan por adelantado.
**Alternativas consideradas:** Abarcar todo de una vez (descartado: alcance no acotado fue parte del problema del intento previo; P6).
**Consecuencias:** Un alcance manejable que se puede validar antes de replicar. Fase 2 añade modelo institución+sitio y acuse de cliente; Fase 3 es más estático.

---

## D-025 — Roles y permisos en Snipe-IT por grupos, acotados

**Estado:** vigente
**Contexto:** Involucrar a Compras/Activos en el check-out exige darles acceso, pero acotado. Snipe-IT tiene permisos por grupo, pero **no distingue por categoría de activo** (una vez que puedes mover activos, mueves todas las categorías).
**Decisión:** Tres grupos: **Administrador** (responsable + ITAM: control total, config, altas, **bajas**, reportes), **Técnicos de infraestructura** (~20 personas: check-out/check-in, editar activos), **Almacén** (Compras/Activos: check-out/check-in + lectura del catálogo, sin configurar ni dar de baja). La **baja** se reserva al grupo Administrador (candado D-016 no depende de nadie más). El almacén podrá ver el catálogo y la lista de personas (Snipe-IT lo requiere para el check-out), pero no alterar config.
**Alternativas consideradas:** Restringir al almacén por categoría de activo (no soportado por Snipe-IT hoy; es petición abierta de la comunidad). No es problema porque el almacén maneja de facto la salida de todo tipo de equipo.
**Consecuencias:** La disciplina de "el almacén solo hace check-out hacia técnicos" es **regla de proceso**, no impuesta por el sistema (se documenta en el procedimiento). El modelo de dos movimientos (D-007) ayuda: almacén hace el primer check-out (al técnico); los técnicos hacen la transición al custodio final.

---

## D-026 — Sin prueba de concepto previa; la validación es la implementación incremental

**Estado:** vigente
**Contexto:** La metodología (§3.2) sugiere una PoC para herramientas nuevas. Pero en el intento previo una PoC *light* dio falsa señal de éxito, costó una semana y no sirvió — los problemas reales aparecieron al implementar.
**Decisión:** **No se hace PoC previa.** La herramienta ya se validó por investigación concreta (Snipe-IT hace check-in/out, EULA con firma, permisos, adjuntos). La validación se hace **implementando lo real de forma incremental**: los bloques B1–B4 son la validación real, con pocos activos, antes de la carga masiva (B5). La red de seguridad es la granularidad de bloques + el ritual de validación al cierre de cada uno, no una PoC paralela.
**Alternativas consideradas:** PoC light previa (descartado por experiencia: falsa señal de éxito y desperdicio). 
**Consecuencias:** Matiza la metodología §3.2: una PoC solo vale si ejercita los casos que pueden romper el diseño; si va a ser light, mejor implementar lo real. Se registra como lección (ver METODOLOGIA v1.5 y MAINTENANCE si aplica). Riesgo mitigado por la incrementalidad de los bloques.

---

## D-027 — Flujos antes que carga masiva

**Estado:** vigente
**Contexto:** Se puede cargar el inventario primero (para tener visibilidad pronto) o configurar los flujos primero (para validar el modelo antes de comprometer la carga).
**Decisión:** **Flujos primero (B3, B4), carga masiva después (B5).** Se validan asignación y devolución con pocos activos de prueba antes de migrar los ~2000.
**Alternativas consideradas:** Carga primero (descartado: si el modelo resulta mal tras cargar, se rehace la carga de 2000 activos — el tipo de retrabajo que la metodología §3.1 advierte sobre modelo de datos).
**Consecuencias:** El inventario visible completo llega hasta B5, pero sobre un modelo ya validado. Menor riesgo de retrabajo.

---

## D-028 — Empresa propietaria como atributo obligatorio del activo

**Estado:** vigente
**Contexto:** Infraestructura es servicios compartidos para ~4 empresas del grupo. Cada equipo pertenece a una de esas empresas. Sin este dato no se puede reportar "activos de la empresa X" ni conciliar bien con Oracle (que probablemente lleva activos por empresa). Detectado en B0 antes de la carga masiva.
**Decisión:** Cada activo lleva **empresa propietaria** como atributo **obligatorio** (una de las ~4 empresas). Es independiente del custodio (quién lo usa) y de la ubicación (dónde está). Se usará el concepto nativo "Company" de Snipe-IT.
**Alternativas consideradas:** Una sola empresa tenedora dueña de todo (descartado: el usuario confirmó que cada activo es de una empresa distinta). Empresa como texto libre (descartado: degrada datos; va como catálogo).
**Consecuencias:** La segmentación de vista por empresa en Snipe-IT (cada empresa ve solo lo suyo, vía "full company support") vs. empresa solo como atributo de reporte queda **diferida al bloque de configuración** (ver MAINTENANCE). Impacta la carga masiva: el dato de empresa debe estar en los datos de origen.

---

## D-029 — Custodio de espera en devolución a arrendadora: el almacén (equipo en edificio)

**Estado:** vigente
**Contexto:** Al recuperar un equipo para devolverlo a la arrendadora, hay un lapso de espera (juntar el lote, coordinar logística) donde el equipo no puede quedar sin custodio — Compras/Activos lo cuestionaría, con razón.
**Decisión:** Durante la espera de devolución, el equipo tiene custodio: se hace **check-out al almacén (Compras/Activos)** como custodio de espera, estado "pendiente de devolución a arrendadora", mientras está resguardado físicamente en el almacén. No es "ninguno". Al salir hacia la arrendadora, se registra la salida definitiva → "devuelto a arrendadora".
**Alternativas consideradas:** Dejar el equipo "sin custodio" en espera (descartado: hueco de responsabilidad, mismo principio que el tránsito de asignación D-007).
**Consecuencias:** Nunca hay hueco de custodia; Compras/Activos son custodios reconocidos en ese tramo (correcto: el equipo está en su almacén). El estado habilita el reporte de "lo que está por devolver".

---

## D-030 — Devolución a arrendadora desde datacenter externo: custodio de espera = área responsable

**Estado:** vigente
**Contexto:** Servidores/red en datacenters externos (Equinix, KIO, DataPark) se devuelven a la arrendadora **sin pasar por almacén ni por Torre Esmeralda II**. Rompe el supuesto de D-029 (custodio = almacén).
**Decisión:** Cuando el equipo está en datacenter externo, el custodio de espera es el **área de infraestructura responsable** (no el almacén). El equipo de servidores/red hace check-in → estado "pendiente de devolución a arrendadora" con custodio = área responsable → salida directa del datacenter a la arrendadora → "devuelto a arrendadora". **No requiere el pase de salida de Torre Esmeralda II** (no cruza ese edificio).
**Alternativas consideradas:** Forzar el paso por almacén (descartado: no refleja la realidad; el equipo ya vive fuera). Dejar sin custodio (descartado: hueco).
**Consecuencias:** Un **solo flujo** de devolución a arrendadora sirve para los tres inventarios; el "lugar de espera" y el "custodio de espera" se parametrizan según dónde vive el equipo (almacén si estaba en el edificio, área responsable si en datacenter). El pase de salida de TE-II se condiciona a cruzar ese edificio (ver D-020 revisada).

---

## D-031 — Ubicación desde catálogo; dos catálogos separados (internas vs. sitios de cliente)

**Estado:** vigente
**Contexto:** "Ubicación" significa cosas distintas según dónde esté el equipo (oficina, casa, almacén, datacenter, sitio de cliente). El texto libre degrada los datos.
**Decisión:** La ubicación se toma de **catálogos**, no texto libre. Se manejan **dos catálogos separados** (decisión del usuario): **ubicaciones internas** (Torre Esmeralda II, almacén) y **sitios de cliente** (institución + sitio, incluyendo datacenters externos con equipo de clientes). Un datacenter físico puede figurar como sitio de cliente y, por separado, como ubicación de equipo propio.
**Alternativas consideradas:** Un solo catálogo unificado de sitios con institución como atributo aparte (descartado: el usuario prefirió separar internas de sitios de cliente para no mezclar equipo interno con equipo de cliente).
**Consecuencias:** Snipe-IT maneja ubicaciones nativas/jerárquicas. Hay que construir ambos catálogos antes de la carga masiva.

---

## D-032 — Modelo de arrendamiento: modalidad, contrato vigente, vencimiento, historial

**Estado:** vigente
**Contexto:** No todos los equipos están arrendados; los que sí, deben ligarse a su contrato para planear renovaciones por vencimiento y saber qué reunir en una devolución. Detectado en B0 antes de la carga (decisión de modelo, metodología §3.1).
**Decisión:** El activo lleva: **modalidad de adquisición** (arrendamiento/compra), **contrato de arrendamiento vigente** (vacío si es propiedad), **fecha de vencimiento**, e **historial de contrato**. Cuando un equipo arrendado es adquirido, la modalidad pasa a compra y el contrato vigente se vacía, pero el **historial conserva** a qué contrato perteneció y hasta cuándo (P4), para consultas posteriores.
**Alternativas consideradas:** No registrar contrato (descartado: sin él no se planean renovaciones ni se sabe qué devolver). Borrar el vínculo al adquirir (descartado: se pierde el histórico útil).
**Consecuencias:** Habilita el **reporte de vencimientos próximos** (insumo de renovaciones y devoluciones). Impacta la carga masiva (el dato de contrato/modalidad debe venir en los datos de origen). Snipe-IT maneja arrendamiento/vencimiento nativo; lo que falte, campo personalizado.

---

## D-033 — Fin de arrendamiento: tres desenlaces (devolver, vender, adquirir la empresa)

**Estado:** vigente
**Contexto:** Al vencer un contrato, el diseño solo tenía destinos internos (almacén, baja, reparación). Faltaban los desenlaces de fin de arrendamiento. Detectado en B0.
**Decisión:** Se modelan tres desenlaces, todos precedidos de check-in y de borrado seguro **si la categoría lo requiere**:
(a) **Devolución a la arrendadora** — estado final "devuelto a arrendadora"; custodio de espera según ubicación (D-029/D-030); no requiere hoja del Director (es lo normal, no una baja por obsolescencia); incluye registro de **no devolución / equipo faltante** para visibilidad antes de pagarlo.
(b) **Compra por el empleado / venta a tercero** — estado final "vendido al custodio"; el activo se archiva; historial de contrato se conserva.
(c) **Adquisición por la empresa** — el activo **no sale** del parque; cambia modalidad de arrendamiento a compra; conserva historial de contrato.
**Alternativas consideradas:** Tratar la devolución a arrendadora como una baja por obsolescencia (descartado: son cosas distintas; la devolución no requiere hoja del Director). No modelar los tres casos (descartado: son reales y el fin de arrendamiento es el dolor más caro — pagos por no devolución).
**Consecuencias:** El proceso de Devolución (SPECS §8.7) incorpora estos destinos. El estado "pendiente de devolución a arrendadora" da el reporte que hoy falta.

---

## D-034 — Venta/compra: alcance acotado a registrar la transición del activo

**Estado:** vigente
**Contexto:** El proceso administrativo de venta/compra al fin del arrendamiento no está bien definido, y lo dispararía TI aunque debería ser Compras/Activos. Intentar modelarlo sería complejizar de más (P6).
**Decisión:** El alcance de TI se limita a **registrar correctamente la transición del activo** (estado final "vendido al custodio" o cambio de modalidad a compra; fecha; rastro; historial de contrato conservado). **No se modela** el proceso administrativo de la compraventa (gestión con la arrendadora, valor residual, documento de compraventa) — eso es de Compras/Activos.
**Alternativas consideradas:** Modelar el proceso completo de venta (descartado por P6 y porque no es de TI ni está definido).
**Consecuencias:** Queda pendiente en MAINTENANCE por si se formaliza el proceso administrativo después. Por ahora, solo se garantiza que el activo quede bien registrado en su estado final.

---

## D-035 — Catálogo de áreas jerárquico único, con responsable titular fijo por nodo

**Estado:** vigente · revisada en su parte jerárquica por D-049 (B1): las áreas se implementan como Departments planos con jerarquía en el nombre
**Contexto:** Los equipos se asignan a áreas como custodio (monitores a espacios de Contabilidad/Operaciones; servidores/red a subáreas de TI Infraestructura). Hay jerarquía: empresa → área → subárea (TI → Infraestructura → Servidores/Redes/Microinformática/soporte brokers/soporte aplicaciones). De cada área hay que derivar al responsable que firma el resguardo. Una misma área de infra puede ser también área usuaria (Redes con equipo de red, y Redes con los monitores de sus puestos).
**Decisión:** Un **solo catálogo jerárquico** de áreas (empresa → área → subárea). Cualquier nodo puede ser custodio-área. Cada nodo-custodio tiene un **responsable titular fijo** (atributo del nodo) que firma la carta de resguardo; al asignar a un área, el sistema deriva ese responsable. Una misma área actúa como custodio de infraestructura o como área usuaria según el tipo de equipo asignado — no se duplica.
**Alternativas consideradas:** Dos catálogos separados (áreas de infraestructura vs. áreas usuarias) — descartado: una misma área puede ser ambas, se duplicaría y habría que sincronizar. Responsable variable por caso — descartado por P6 (ver D-039 para el caso de ausencia).
**Consecuencias:** Precisa el custodio "área" que ya existía en estados/RACI como "cualquier nodo del catálogo con responsable". Snipe-IT soporta jerarquía nativa. El caso de firma por ausencia del titular queda diferido (D-039 / MAINTENANCE).

---

## D-036 — Catálogo de áreas cargado bajo demanda

**Estado:** vigente
**Contexto:** Las áreas usuarias de las 4 empresas pueden ser muchas. Cargar el organigrama completo sería un catálogo enorme, gran parte quizá nunca custodio.
**Decisión:** El catálogo de áreas se carga **bajo demanda**: solo áreas con equipo efectivamente asignado, empezando por las de TI Infraestructura (fijas y conocidas), agregando áreas usuarias cuando aparezca equipo asignado a ellas.
**Alternativas consideradas:** Cargar el organigrama completo de las 4 empresas desde el inicio (descartado por P6 y por coherencia con arrancar acotado en cómputo-empleados).
**Consecuencias:** Catálogo pequeño y relevante. Se amplía conforme la operación lo requiere.

---

## D-037 — Contrato de arrendamiento como entidad de catálogo

**Estado:** revisada por D-043 (B1) — el contrato NO se implementa como entidad con ficha en Snipe-IT, sino como atributo de agrupación
**Contexto:** Al ligar cada equipo arrendado a su contrato (D-032), el contrato debe existir como entidad con sus datos, no como texto suelto por activo (que se escribiría distinto y haría inútil el reporte de vencimientos).
**Decisión:** El contrato de arrendamiento es una **entidad de primer nivel** (catálogo): identificador, arrendadora, fechas (inicio, vencimiento), empresa titular del grupo, equipos ligados. Las renovaciones se planean **por contrato** (no equipo por equipo). 
**Alternativas consideradas:** Contrato como texto libre en cada activo (descartado: hace inútil el reporte de vencimientos y el razonamiento por contrato).
**Consecuencias:** Reporte de vencimientos confiable. El concepto de contrato no es tan nativo en Snipe-IT; la implementación exacta se aterriza en el bloque de configuración.

---

## D-038 — Cambio de modalidad y salidas por venta se registran como evento

**Estado:** vigente
**Contexto:** Al adquirir la empresa un equipo arrendado, solo cambiar la modalidad (arrendamiento→compra) no explica por qué, cuándo ni a partir de qué. Se necesita trazabilidad sin modelar el proceso administrativo (que sigue fuera de alcance, D-034).
**Decisión:** El **cambio de modalidad** (adquisición por la empresa) y la **venta al custodio/tercero** se registran como **evento en el historial del activo** con fecha, responsable y motivo (aprovecha el historial nativo, P2), no como edición silenciosa de un campo. La trazabilidad se compone de tres piezas: estado/modalidad actual + historial de contrato + evento con motivo.
**Alternativas consideradas:** Editar el campo modalidad silenciosamente (descartado: pierde el porqué/cuándo). Modelar el proceso administrativo completo (descartado, D-034, P6).
**Consecuencias:** Trazabilidad completa a bajo costo. Se apoya en el log/notas nativo del activo en Snipe-IT.

---

## D-039 — Firma del resguardo por ausencia del responsable: diferida (suplente autorizado)

**Estado:** vigente (decisión: diferir)
**Contexto:** El responsable de área es fijo (D-035), pero podría no estar presente durante una asignación. Surge la pregunta de si alguien más puede firmar en su ausencia.
**Decisión:** Por ahora **se mantiene el responsable fijo**, sin mecanismo de suplencia. El manejo de ausencia queda **diferido** a MAINTENANCE. La propuesta registrada (para si se retoma): concepto de **suplente autorizado** — cada área tiene, además del titular, uno o dos suplentes pre-autorizados que pueden firmar en ausencia del titular, quedando registrado en qué calidad firmó (titular / suplente autorizado). No es "cualquiera firma"; la autorización es anticipada, preservando control y trazabilidad.
**Alternativas consideradas:** Implementar suplentes desde el inicio (descartado por P6: complejidad para un caso de frecuencia aún desconocida; se retoma con datos reales). Permitir que firme cualquiera en ausencia (descartado: rompe el control).
**Consecuencias:** Pendiente en MAINTENANCE. Se retoma si la ausencia del titular resulta un dolor real en operación.

---

## D-040 — Plan contratado: Snipe-IT Basic Hosting mensual (ruta de upgrade a Small Business)

**Estado:** vigente
**Contexto:** D-002 adoptó Snipe-IT hospedado (~$40/mes) sin fijar plan concreto. Al contratar, la investigación mostró que todos los planes tienen usuarios y activos ilimitados (los ~2000 activos no empujan a un tier caro); el tier se elige por características (backups, API rate, restricción de IP), no por volumen.
**Decisión:** Se contrata **Basic Hosting mensual** (~$40/mes): hosting gestionado (backups, SSL, upgrades, mantenimiento de servidor, soporte por correo, 120 API/min). Se descarta self-hosted (traslada el parcheo de seguridad al equipo, contra el espíritu del proyecto; hubo un CVE crítico RCE en 2026). Plan de migrar a **Small Business anual** una vez validado en producción, solo si se confirma que la herramienta es la adecuada.
**Alternativas consideradas:** Self-hosted gratis (descartado: carga de mantenimiento/seguridad). Small Business desde el inicio (diferido: no se necesita restricción de IP aún). Anual desde el inicio (diferido: no comprometer el año hasta validar).
**Consecuencias:** Costo bajo de arranque sin encierro. El upgrade Basic→Small Business es transparente (mismo software, mismos datos; solo se activan capacidades como restricción de IP y más API/min); confirmado que no exige reconfigurar. Verificar con soporte al migrar (respaldo previo, adjuntos de responsivas intactos, IP no bloquee a técnicos).

---

## D-041 — Segmentación por empresa: Basic Company Support (empresa como atributo), sin FMCS

**Estado:** vigente (resuelve M-005)
**Contexto:** D-028 fijó la empresa propietaria como atributo obligatorio y pidió reportes por empresa. Snipe-IT ofrece dos modos: Basic Company Support (todos ven todo; empresa organizativa) y Full Multiple Company Support (FMCS, que filtra listas, búsquedas, exportaciones y API a la empresa del usuario).
**Decisión:** Se usa **Basic Company Support**: la empresa propietaria es atributo de reporte, no aislamiento de vista. **FMCS queda desactivado.**
**Alternativas consideradas:** FMCS (descartado: Infraestructura es servicios compartidos — los ~20 técnicos deben ver todo el parque; FMCS obligaría a hacerlos super-admin, rompiendo D-025, o dejaría activos invisibles. No existe rol "ve varias empresas pero no todas": o una, o todas).
**Consecuencias:** Cumple D-028 (reporte "activos de empresa X" filtrando por el campo Company). Si en el futuro se necesita aislamiento real entre empresas, FMCS es un toggle (probar fuera de producción antes). En la carga (B5), el CSV debe traer la empresa por activo (Basic Company Support no la fuerza).

---

## D-042 — Modelado del arrendamiento: Supplier nativo + fieldset de campos personalizados (resuelve M-011)

**Estado:** vigente (resuelve M-011; ver D-043 que matiza D-037)
**Contexto:** D-032/D-037 pedían ligar cada activo a su contrato, arrendadora y vencimiento, con reporte por contrato. Snipe-IT no tiene entidad "contrato" nativa. Requisito real del usuario (aclarado en B1): **saber a qué contrato pertenece cada activo, de forma filtrable/reportable** — no gestión de ciclo de vida del contrato ni conciliación de facturación (esas viven en el desarrollo propio del usuario y en Oracle).
**Decisión:** El arrendamiento se modela así:
- **Arrendadora → Supplier nativo** de Snipe-IT (entidad con ficha propia). En este proyecto, **Supplier = arrendadora / quien factura**, no el distribuidor operativo.
- **Modalidad de adquisición** (lista: Arrendamiento/Compra), **Contrato** (lista predefinida con los identificadores reales) y **Vencimiento** (fecha) → **campos personalizados** agrupados en el fieldset **"Arrendamiento"**, colgado de todos los modelos de cómputo.
**Alternativas consideradas:** Contrato como texto libre (descartado: rompe el filtrado confiable). Usar campos nativos Order Number / EOL para contrato/vencimiento (descartado: Order Number es texto libre y semánticamente es "orden de compra"; EOL es "fin de vida útil", concepto distinto de "vencimiento de arrendamiento"). Full lease management (fuera de alcance; vive en el desarrollo propio del usuario).
**Consecuencias:** Requisito central cubierto y validado con evidencia (activo de prueba con contrato; búsqueda/filtro por contrato funcionando). Redundancia: el vencimiento se repite por activo (no hay entidad contrato de donde derivarlo) — mitigada por carga CSV y bulk edit de activos, no por captura manual. El fieldset se cuelga por modelo (ver M-014).

---

## D-043 — Matización de D-037: el contrato es atributo de agrupación, no entidad con ficha

**Estado:** vigente — **revisa D-037** (D-037 pasa a "revisada", retro-ligada aquí)
**Contexto:** D-037 (B0) definió el contrato como "entidad de primer nivel (catálogo) con identificador, arrendadora, fechas, empresa titular, equipos ligados". En B1 se aclaró que el **detalle contractual ya vive en un sistema propio del usuario** (su fuente de verdad), y que el requisito real en Snipe-IT es solo etiquetar/consultar el contrato por activo.
**Decisión:** El contrato **NO** se modela como entidad con ficha propia en Snipe-IT (evitaría duplicar la fuente de verdad, P5). Es un **atributo de agrupación consultable** del activo: campo personalizado tipo lista con los identificadores reales de contrato (ver D-042). La arrendadora sí es entidad nativa (Supplier).
**Alternativas consideradas:** Mantener D-037 literal, duplicando la ficha del contrato en Snipe-IT (descartado: duplica la fuente de verdad, P5). 
**Consecuencias:** Modelo más simple y alineado con P5/P6. El "reporte de vencimientos por contrato" se logra filtrando activos por el campo Contrato + Vencimiento (no por una ficha de contrato). Ver M-013 (si el ciclo de vida del contrato en Snipe-IT se vuelve necesario, reevaluar).

---

## D-044 — Identificador de contrato: número real del documento legal de la arrendadora

**Estado:** vigente
**Contexto:** El campo Contrato (D-042) es una lista predefinida. Había que decidir si usar el número real de contrato o una nomenclatura inventada.
**Decisión:** Se usa el **número de contrato tal cual aparece en el documento legal emitido por la arrendadora** (Dell Leasing Mexico), que es con lo que el usuario y la arrendadora identifican cada arrendamiento. Se cargaron los 39 identificadores reales de DLM como valores de la lista.
**Alternativas consideradas:** Nomenclatura propia inventada (descartado: perdería trazabilidad con la arrendadora y el sistema propio de contratos).
**Consecuencias:** Trazabilidad directa con la arrendadora y el sistema de contratos del usuario. La lista de contratos se mantiene manualmente (baja rotación); en Fase 1 solo contratos de DLM (las otras arrendadoras son F3).

---

## D-045 — Modelos específicos por número de modelo del fabricante (no genéricos)

**Estado:** vigente
**Contexto:** Al modelar los equipos, se evaluó usar pocos modelos genéricos por categoría (Laptop, Desktop…) vs. modelos específicos por marca/modelo. Los genéricos harían trivial el fieldset (4 modelos), pero se perdería el detalle de marca/modelo.
**Decisión:** Se usan **modelos específicos**, uno por **número de modelo del fabricante** (ej. Dell "210-BDGO"), que es el identificador de trazabilidad con la arrendadora. El número de modelo es el criterio de unicidad. Se cargaron 31 modelos de cómputo Fase 1 vía import CSV.
**Alternativas consideradas:** Modelos genéricos por categoría (descartado: el usuario requiere detalle de marca/modelo; se perdería reporte por modelo específico). 
**Consecuencias:** Catálogo de modelos rico y trazable. Costo: el fieldset "Arrendamiento" debe colgarse por modelo (ver M-014). Nombres desambiguados cuando dos comparten descripción (se agrega el sufijo del número de modelo).

---

## D-046 — Import de modelos por CSV; el fieldset se asigna después, modelo por modelo

**Estado:** vigente
**Contexto:** 31 modelos de cómputo Fase 1. Se evaluó captura manual vs. import CSV.
**Decisión:** Los modelos se cargan por **import CSV** (Asset Models). El importador **no asigna el fieldset**; tras importar, el fieldset "Arrendamiento" se cuelga **modelo por modelo** (no hay bulk edit de modelos ni columna de fieldset en el import — verificado). Se hizo una sola vez para los 31.
**Alternativas consideradas:** Captura manual de 31 modelos (descartado: más lento/propenso a error). Dejar que los modelos se autogeneren en la carga de activos B5 (descartado: nacerían sin fieldset y con riesgo de duplicados/inconsistencia en medio de la carga masiva). API para colgar fieldset (descartado: más esfuerzo que hacerlo a mano a este volumen).
**Consecuencias:** Catálogo de modelos limpio y con fieldset antes de B5. La asignación por-modelo del fieldset es la limitación registrada en M-014.

---

## D-047 — Convención de nomenclatura del proyecto: Title Case, respetando grafía de marcas y siglas

**Estado:** vigente
**Contexto:** Los catálogos iniciales se cargaron con criterios mixtos (empresas en MAYÚSCULAS, categorías en Title Case). Convenía fijar una convención única para consistencia en reportes y desplegables.
**Decisión:** **Title Case** como regla general (ej. "Dell Leasing Mexico", "En almacén"), **respetando la grafía oficial de marcas** (ASUS, GIGABYTE) y **las siglas en mayúscula** (BIVA, CSC, EMX, MEI, PIP). Se normalizaron los catálogos ya cargados a esta convención. Se registra en CLAUDE.md §4.
**Alternativas consideradas:** MAYÚSCULAS en todo (descartado: peor legibilidad, contra la convención de la herramienta, rompe grafía de marcas). Dejarlo mixto (descartado: inconsistente).
**Consecuencias:** Catálogo consistente y legible. Regla fija para bloques futuros.

---

## D-048 — Empresas y ubicaciones son transversales: sin Company/Manager en la ubicación

**Estado:** vigente
**Contexto:** Al crear ubicaciones y áreas, Snipe-IT ofrece campos Company y Manager. Definir si se llenan.
**Decisión:** Las **ubicaciones** se dejan **sin Company y sin Manager**: son geografía compartida por varias empresas (ej. un piso de Torre Esmeralda II lo ocupan varias unidades de negocio). La empresa propietaria es atributo del activo (D-028), no de la ubicación; el responsable titular es del área (D-036), no de la ubicación. Geografía, propiedad y organización son ejes independientes (P5).
**Terminología fijada:** "unidad de negocio" = empresa/Company (las 5 propietarias); "área" = Department (TI, Finanzas…). Son ejes distintos.
**Consecuencias:** Modelo limpio sin fusionar dimensiones. Ubicaciones internas Fase 1: Torre Esmeralda II (padre) con hijos Piso 18, Piso 22, Centro de Datos Piso 18/22, Almacén S2, Almacén S3; más KIO MEX-2 y KIO MEX-5 (externas). Los centros de datos se crearon aunque su equipo (servidores) sea F3, para cerrar el tema.

---

## D-049 — Matización de D-035: áreas planas (Departments) con jerarquía expresada en el nombre

**Estado:** vigente — **revisa D-035** (D-035 pasa a "revisada" en su parte de "jerárquico", retro-ligada aquí)
**Contexto:** D-035 (B0) pedía un catálogo de áreas **jerárquico** con responsable titular por nodo. La entidad nativa de Snipe-IT para áreas es **Department**, que tiene **Manager** (= responsable titular, cubre D-036) y se liga a Company/Location, pero es **plana** (no soporta Parent Department / anidamiento).
**Decisión:** Las áreas se implementan como **Departments planos**, con la **jerarquía expresada en la nomenclatura** (ej. "TI - Infraestructura - Redes ..."). El criterio de granularidad es operativo: **existe un área al nivel donde hay un responsable que firma el resguardo** (ni más grueso —firmaría alguien sin relación real con el equipo— ni más fino de lo necesario). El responsable titular es el Manager del Department.
**Alternativas consideradas:** Jerarquía nativa (no existe en Departments). Simular jerarquía con otra entidad (descartado: Department ya trae Manager + Company + Location, cubre el requisito real).
**Consecuencias:** Se pierde el árbol visual nativo, pero se conserva lo esencial (responsable por área-hoja para el resguardo). Las áreas de Redes/Servidores **codifican en el nombre las empresas/unidades de negocio que atienden** (nombres explícitos, no "el resto" implícito, para evitar conocimiento tácito y asignación al responsable equivocado). Nota operativa: si cambia el reparto de unidades por área, actualizar el nombre del Department. Áreas de arranque cargadas: 15 (12 de TI + Administración, Finanzas, Riesgos). Manager pendiente hasta que existan usuarios (B2).

---

## D-050 — Robo y extravío comparten estado "Extraviado"; la causa y el acta se registran en el evento (no como estado)

**Estado:** vigente (genera M-012)
**Contexto:** El robo (más frecuente que el extravío simple) exige que el empleado levante acta ante autoridades como requisito del seguro. Surgió si el robo necesita su propio estado.
**Decisión:** Robo y extravío **comparten el estado "Extraviado"** (SPECS §6): custodialmente son idénticos (equipo fuera de control, sin custodio, no vuelve a almacén, se persigue reposición/cobro). La **distinción robo/extravío es de causa, no de estado**, y se registra como atributo del **evento de pérdida** en la rama de daño/pérdida (SPECS §8.6), junto con los datos del seguro. El **acta ante autoridades** es un artefacto nuevo (documento externo que TI resguarda adjunto al activo, no lo genera ni firma TI).
**Alternativas consideradas:** Estado "Robado" separado (descartado: se comportaría idéntico a "Extraviado", multiplicando estados sin diferencia de comportamiento, contra P5/P6).
**Consecuencias:** Catálogo de estados intacto. Se genera M-012 para modelar en B4 la causa de pérdida (robo/extravío) en el evento y el alta del "acta de robo/pérdida" en el catálogo de artefactos (SPECS §10). Relacionado con M-004.

---

## D-051 — El grupo operativo se llama "Operación de Activos" (no "Técnicos")

**Estado:** vigente
**Contexto:** D-025 (B0) definió tres grupos de permisos, nombrando al operativo "Técnicos de infraestructura". Al configurarlo en B2, el usuario objetó el término "Técnicos": algunas personas lo perciben como despectivo, y además el nombre apunta al escalafón y no a la función real del grupo.
**Decisión:** El grupo se nombra **"Operación de Activos"** en Snipe-IT. El nombre describe la función (operan el ciclo del activo: asignación, devolución, edición) en lugar del rango de las personas. Es un cambio de nomenclatura; el contenido de permisos de D-025 no cambia.
**Alternativas consideradas:** "Especialistas de Infraestructura" (evita "técnico" pero es largo); "Custodios de Tránsito" (preciso por D-007 pero es jerga interna); "Infraestructura" (se confunde con el Department "TI - Infraestructura"). Descartadas por ambigüedad o longitud.
**Consecuencias:** Los tres grupos en Snipe-IT son: Administrador, **Operación de Activos**, Almacén. Title Case (D-047). Referencias futuras a "Técnicos" en canónicos previos deben leerse como "Operación de Activos".

---

## D-052 — Alta del Department "Administración - Compras Activos" (16º área)

**Estado:** vigente — **matiza D-049**
**Contexto:** B1 cargó 15 Departments (D-049). En B2, al mapear el padrón de usuarios, el equipo de Almacén (Compras/Activos) resultó no tener un Department propio: apuntaban a "Administración - Compras Activos", que no existía en el catálogo.
**Decisión:** Se da de alta el Department **"Administración - Compras Activos"** (bajo demanda, D-036), llevando el catálogo de 15 a **16 áreas**. Su Manager es Karem Flores. Es un área hija de Administración expresada en el nombre (Departments planos, D-049). Se distingue de "Administración" (Manager: Paola Hernández), que queda como su propia área.
**Alternativas consideradas:** Ligar el Almacén a "Administración" a secas (descartado: mezcla dos responsables titulares distintos en una sola área, contra el criterio de granularidad de D-049).
**Consecuencias:** 16 Departments, todos con Manager tras B2. El área de Almacén tiene su responsable titular para el resguardo. Confirma el patrón de alta de áreas bajo demanda cuando aparece el responsable (D-036).

---

## D-053 — Modelo de permisos de B2: 3 grupos, Administrador = Superadmin, candado de baja por ausencia de Assets:delete

**Estado:** vigente — **implementa D-025 y D-016**
**Contexto:** B2 configuró los grupos de D-025 en Snipe-IT v8.7.0. La documentación de permisos reveló que conceder Admin/Superadmin **ignora** los permisos granulares, y que el candado de baja (D-016, "solo Administrador da de baja") no es un permiso positivo que se concede, sino la **ausencia** del permiso de borrado en los otros grupos.
**Decisión:** (1) El grupo **Administrador es Superadmin** (control total, incluida configuración del sistema): coherente con D-025 y con que Gabriela/Javier de Microinformática serán el motor del ITAM. (2) El **candado de baja (D-016) se implementa quitando "Assets: delete"** a Operación de Activos y Almacén (dejándolo en rojo/deny); los Superadmin pueden borrar de forma inherente. (3) **Operación de Activos** puede ver/crear/editar/checkout/checkin activos + ver catálogo/usuarios/reportes, **sin** borrar. (4) **Almacén** puede ver + checkout/checkin + ver catálogo/usuarios/reportes, **sin** crear/editar/borrar.
**Alternativas consideradas:** Administrador como "Admin" no-Superadmin (descartado: D-025 pide control total incl. config, lo que exige Superadmin). Candado como permiso positivo (imposible: Snipe-IT no lo modela así).
**Consecuencias:** El candado depende de la **ausencia** correcta del permiso (más frágil que un candado positivo, contra el espíritu de P3), por lo que se **validó con prueba funcional real** (cuenta de cada grupo): Operación y Almacén ven "This item cannot be deleted"; solo Administrador puede borrar. Requisito central de B2 demostrado con evidencia, no visual. Los reportes (Reports: view) se concedieron a los tres grupos operativos (necesarios para la operación diaria y B7).

---

## D-054 — Resolución de identidad del Director: se conserva la cuenta jgarcia@cencor.com

**Estado:** vigente
**Contexto:** El Director de Infraestructura (responsable del proyecto) figura en el padrón como "Jorge García" con correo jgarcia@biva.mx, pero ya existía en Snipe-IT como cuenta administrativa (Default Admin) con correo jgarcia@cencor.com. Tiene ambas cuentas de correo; importar la fila del padrón habría creado un duplicado suyo.
**Decisión:** Se conserva la cuenta existente **jgarcia@cencor.com** como identidad única del Director en el sistema. Se **quitó a Jorge García del CSV de import** (23 usuarios importados en vez de 24) y se **ajustó la cuenta existente** (nombre, Department = TI - Infraestructura, grupo Administrador). La cuenta @biva.mx no se usa en Snipe-IT.
**Alternativas consideradas:** Importar la fila del padrón y borrar/fusionar después (descartado: crea duplicado y trabajo de merge innecesario).
**Consecuencias:** Una sola cuenta del Director, que es Manager de TI - Infraestructura y Superadmin. Patrón a recordar para el ITAM: antes de importar, verificar colisiones con cuentas existentes.

---

## D-055 — Mapeo de estados de negocio a Snipe-IT: qué es status label y qué es meta-estado; "En tránsito (técnico)" como estado único de tránsito

**Estado:** vigente — **precisa SPECS §6**; nace de la validación en instancia de B2.7
**Contexto:** B1 dio de alta los status labels pero **nunca se documentó** el mapeo entre cada estado de negocio (SPECS §6) y su **Status Type** de Snipe-IT (Deployable / Pending / Undeployable / Archived), ni cuáles estados son *labels* y cuáles *meta-estados automáticos*. En B2.7, al validar el flujo de asignación en la instancia, ese hueco causó errores: el label "Pendiente de asignar" estaba como **Pending**, y un activo con Status Type Pending **no admite check-out** (Snipe-IT: "this asset has a status label that is undeployable and cannot be checked out"), lo que impedía el primer movimiento del flujo (Almacén → técnico). Además se confirmó que "Asignado" **no puede ser un label**: al hacer check-out de un Deployable, Snipe-IT le sobrepone automáticamente el meta-estado **"Deployed"**, conservando visible el label de abajo.
**Decisión:**
1. **El estado de tránsito del técnico se llama "En tránsito (técnico)"** (renombrado desde "Pendiente de asignar"), Status Type **Deployable**. Es **único** para los tres flujos donde un técnico tiene el equipo temporalmente: asignación (almacén→técnico→custodio), devolución (usuario→técnico→almacén) y reubicación cliente-cliente (cliente A→técnico→cliente B). El nombre neutral evita crear un label por caso (P5, P6).
2. **"Asignado" NO es un status label**: es el meta-estado automático **"Deployed"** que Snipe-IT aplica al hacer check-out de un activo Deployable. SPECS §6 lo lista como estado de negocio, pero en la herramienta se materializa como meta-estado, no como label.
3. **El aging de tránsito se ancla en "el custodio actual es un técnico"** (miembro del grupo Operación de Activos), no en el status label — porque el meta-estado "Deployed" se sobrepone y la vista no distingue por label. La distinción tránsito/asignado la da el *tipo de custodio*, no el estado.
4. **Mapeo completo de los 8 labels** (Status Type): En almacén = Deployable · En tránsito (técnico) = Deployable · En reparación = Pending · Pendiente de devolución a arrendadora = Pending · Extraviado = Undeployable · Dado de baja = Archived · Devuelto a arrendadora = Archived · Vendido al custodio = Archived.
**Alternativas consideradas:** Crear un label "Asignado" Deployable y fijarlo en el segundo movimiento (descartado: depende de disciplina al elegir el status en cada check-out, contra P3; el meta-estado "Deployed" ya cumple la función). Dos labels de tránsito (ida/vuelta) (descartado: mismo comportamiento, viola P5/P6; el sentido lo da el historial y el custodio).
**Consecuencias:** **Fricción residual conocida**: un equipo con su custodio final se ve como "\<label\> + Deployed", y el label de abajo puede quedar en un valor que no dice "asignado" (queda el label previo). La vista de estado no refleja limpiamente "asignado a custodio final" — se acepta como límite de la herramienta (ver M-018). Es uno de los "huecos core" que el rediseño B3+B4 debe manejar del mejor modo posible dentro de lo que Snipe-IT permite.

---

## D-056 — Responsivas y acuses NO se hacen con el EULA nativo, sino como documento externo firmado + adjunto (revisa D-022)

**Estado:** vigente — **revisa D-022** (D-022 pasa a "revisada", retro-ligada). Habilitada por la resolución de M-001 (Legal prefiere papel).
**Contexto:** D-022 (B0) asumió que la función EULA de Snipe-IT soportaba las responsivas del diseño. En B2.7 se validó en instancia y se desmintió en cuatro puntos: (1) el EULA se ata a **categoría**, pero la variante de responsiva depende del **custodio** (empleado→individual, área→resguardo), y una misma categoría puede ir a ambos; (2) el EULA se dispara en **todo** check-out, incluido el tránsito al técnico, generando aceptaciones que no deben existir; (3) el texto **no se puede elegir ni editar** en el momento del check-out (viene fijo de la categoría); (4) la firma es **por activo**, no una firma única por evento que ampare el lote (el check-out masivo agrupa la notificación en un correo, pero la aceptación sigue siendo por activo). Además, **Legal prefiere firma autógrafa en papel** (resuelve M-001): el manejo digital era propuesta nuestra, no requisito legal, y su justificación ("forzaría el cumplimiento") se cae porque se verificó que Snipe-IT **no fuerza** el cumplimiento documental de todos modos (no hay candados nativos; ver D-057).
**Decisión:** Los documentos —responsiva individual, carta de resguardo de área, acuse de devolución/recibido, entrega de obsoletos a almacén, pase de salida— se manejan **"a la antigüita"**: se generan/firman **en papel** (fuera de Snipe-IT), se **escanean**, y se **adjuntan** al activo vía la sección **Files** de Snipe-IT (valida PDF hasta 25 MB, con autoría "Created By" y fecha "Created At" — verificado en instancia). El **folio** del documento se registra como amarre entre los activos de un mismo evento (campo consultable / Notes). La variante de documento (individual vs. resguardo) la elige el operador según el custodio, no la herramienta.
**Alternativas consideradas:** EULA nativo (descartado, ver arriba). Personalizar plantilla PDF por código/API (diferido: no aporta si el documento se firma en papel). Generar el PDF por sistema y solo adjuntar (posible mejora futura; el documento sigue firmándose en papel).
**Consecuencias:** **El manejo documental deja de estar "dentro" del flujo de Snipe-IT y pasa a ser proceso + adjunto + auditoría de muestreo** (coherente con SPECS §12, que ya aceptaba el muestreo como límite de P3 para el borrado). Multi-activo: pendiente de decidir en B3+B4 si el PDF se duplica en cada activo del lote o se sube a uno y se amarra por folio (ver decisiones abiertas de B3+B4). La inmutabilidad del adjunto no es nativa (se puede borrar) → se controla por permisos/proceso. **Este es el cambio de enfoque central de B2.7**: Snipe-IT cubre la custodia, la capa documental se arma por fuera.

---

## D-057 — Los candados de cumplimiento documental (P3) no son nativos en Snipe-IT; se sustituyen por control detectivo + auditoría de muestreo

**Estado:** vigente — precisa el alcance real de P3; nace de la validación en instancia de B2.7
**Contexto:** El diseño pedía que el sistema **impidiera** movimientos sin su documento: no asignar sin responsiva firmada, no cerrar el check-in de devolución sin evidencia de borrado (D-021). En B2.7 se validó en instancia que Snipe-IT **no puede forzar** nada de esto: (1) el check-out se completa aunque no se firme la aceptación — "sin firmar" no impide nada ni deja marca que frene movimientos; (2) el check-in no exige ningún campo de evidencia para cerrarse (se completa con el botón); (3) **no existe acuse de devolución nativo** — el mecanismo de firma/EULA es exclusivo del check-out, el check-in no genera documento alguno.
**Decisión:** Se acepta que P3 tiene un **límite duro en la capa documental** con esta herramienta. El cumplimiento no se logra por candado del sistema (preventivo) sino por **control detectivo**: reportes que cacen los incumplimientos (activos asignados sin responsiva adjunta, devoluciones sin evidencia de borrado, equipos sin folio) + **auditoría por muestreo** (SPECS §12). Esto extiende a responsivas y acuses el régimen que §12 ya preveía para el borrado.
**Alternativas consideradas:** Forzar vía API/automatización externa (diferido: posible mejora futura si el goteo de incumplimientos lo justifica; ver M-019). Aceptar el riesgo sin control (descartado: reintroduce el descontrol que originó el proyecto).
**Consecuencias:** El valor prometido en B0 de "el sistema fuerza el cumplimiento" **no proviene de la herramienta**; proviene de disciplina de proceso + red detectiva + muestreo. Expectativa recalibrada y honesta. Los reportes detectivos correspondientes se diseñan en B3+B4 y se configuran en B7.

---

## D-058 — Custodio "área/espacio" se modela como check-out al Manager del área (persona), no como entidad-área

**Estado:** vigente — resuelve el hueco de custodios múltiples para Fase 1; relacionado con D-036, D-049
**Contexto:** El diseño contempla cuatro tipos de custodio final (empleado, cliente, espacio, área) más tres de tránsito/espera (SPECS §5.3). Snipe-IT solo ofrece **tres destinos de check-out: User, Asset, Location**, y **no permite check-out a un Department** (que es como están modeladas las áreas, D-049). El custodio-área necesita un **responsable que firme el resguardo** (D-036); las Locations no tienen Manager (D-048), los Departments sí (validado en B2: 16 con Manager).
**Decisión:** Cuando el custodio es un **área o espacio de trabajo**, el equipo se hace **check-out al Manager del área** (persona, destino User), que es el responsable titular que firma el resguardo (D-036). No se inventa una entidad "espacio" ni se usa Location como custodio (evita mezclar el eje ubicación con el eje custodio, D-048). Coincide con la lógica que ya maneja Compras/Activos ("alguien responde por ese equipo").
**Alternativas consideradas:** Location-padre que agrupe espacios/áreas como custodios (descartado: las Locations no tienen Manager firmante y mezcla ejes, D-048). Reconsiderar D-048 para dar Manager a Locations (descartado: erosiona la separación de ejes por un caso acotado).
**Consecuencias:** El custodio-área reutiliza lo ya construido en B2 (Managers de Department). **Consecuencia a manejar en B3+B4**: como tanto la responsiva individual como el resguardo de área terminan siendo check-out a un User, la **variante de documento no la distingue Snipe-IT** — la elige el operador según si la persona recibe el equipo para uso personal (individual, con responsabilidad patrimonial) o como responsable de área (resguardo, sin ella). Ver D-056.

---

## D-059 — Evaluación de alternativas de herramienta en instancia (B2.7): EZOffice y GLPI descartadas; Snipe-IT ratificada

**Estado:** vigente — **ratifica D-002**
**Contexto:** Tras acumular en B2.7 varios hallazgos de que el diseño de B0 asumió capacidades que Snipe-IT no tiene, surgió la duda legítima (arrastrada desde B2) de si la elección de herramienta fue correcta. Se hizo la evaluación consciente de alternativas que faltó en B0, contra 12 criterios ponderados derivados de las causas raíz (D-001) y del flujo real. Se evaluaron **en instancia** (no de gabinete) las dos candidatas con mejor puntaje potencial.
**Decisión:** Se **ratifica Snipe-IT** (D-002). Hallazgos de instancia: **EZOffice** — estados fijos no ampliables (no se puede crear "En tránsito"), solo dos destinos de check-out (Member/Location), sin modelo asociable al activo, check-out masivo solo a Location: **peor que Snipe-IT en el core**. **GLPI** — la asignación de equipo a usuario es **relacional (editar un campo Usuario en la ficha), no un check-out transaccional** que registre el movimiento como acto de trabajo (contra P2); orientada a tickets/CMDB, enredada con Entities/recursividad: **peor que Snipe-IT en la custodia core**. De las tres herramientas evaluadas a fondo, Snipe-IT es la que mejor modela la custodia transaccional que es el corazón del proyecto.
**Alternativas consideradas:** (en la propia evaluación) EZOfficeInventory (trial 15 días, ~$475/mes a 3000 ítems — presupuesto viable, pero descartada por capacidades); GLPI (open-source gratuito, mencionada por un técnico — descartada por capacidades). Se dejó fuera reevaluar suites enterprise (sobradas/caras, sin cambio desde B0).
**Consecuencias:** La duda de herramienta queda **cerrada con evidencia de instancia**, no por inercia. Los defectos de Snipe-IT (capa documental, reportes, custodios múltiples, fricción de estados) son reales pero **rodeables y ya mapeados**; las alternativas fallan en algo más fundamental (el concepto mismo de custodia transaccional). El costo de migrar (tirar B1+B2 validados) no se justifica. El camino es rediseñar los procesos a las capacidades reales de Snipe-IT (bloque B3+B4).

---

*DECISIONS.md v1.5 — Actualizado en B2.7 (auditoría de viabilidad y evaluación de herramienta). Últimos IDs: D-059. Las decisiones no se reescriben; se agregan y se referencian.*
