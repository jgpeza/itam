# SPECS.md — Especificación y diseño del sistema de gestión de activos de TI

**Versión:** 1.4
**Estado:** Vigente
**Proyecto:** Gestión de Activos de TI (Infraestructura) sobre Snipe-IT
**Cierre de:** B0-Diseño · **Actualizado:** B2.7

> Este documento es la fuente de verdad del **diseño**: qué se va a implementar y cómo.
> El detalle de *por qué* se decidió cada cosa vive en DECISIONS.md (referencias D-xxx).
> El *cómo operativo* (herramientas, accesos, convenciones) vive en CLAUDE.md.
> El *plan de ejecución* vive en BLOCKS.md.

---

## Tabla de contenidos

1. [Contexto y problema](#1-contexto-y-problema)
2. [Principios de diseño](#2-principios-de-diseño)
3. [Arquitectura de sistemas y fronteras](#3-arquitectura-de-sistemas-y-fronteras)
4. [Modelo conceptual de custodia](#4-modelo-conceptual-de-custodia)
5. [Modelo de datos](#5-modelo-de-datos)
6. [Catálogo de estados del activo](#6-catálogo-de-estados-del-activo)
7. [Proceso de Asignación](#7-proceso-de-asignación)
8. [Proceso de Devolución](#8-proceso-de-devolución)
9. [Controles transversales](#9-controles-transversales)
10. [Artefactos documentales](#10-artefactos-documentales)
11. [Roles y RACI](#11-roles-y-raci)
12. [Procesos periódicos](#12-procesos-periódicos)
13. [Alcance por fases](#13-alcance-por-fases)

---

## 1. Contexto y problema

El área de Infraestructura de TI da servicio, como área de servicios compartidos, a las empresas de un grupo. Es responsable de un parque de hardware (~2000 activos de cómputo) adquirido mayormente en **arrendamiento** (48 meses para redes/servidores, 36 meses para cómputo).

Existe un área de **Compras/Activos** independiente que gestiona las compras, el registro contable de activos, el almacén, el etiquetado físico (asset tag) y la recepción de proveedores. Opera el sistema **CACEN** (en Jira) para salidas y entradas de almacén, y es dueña del módulo **Oracle Fusion — Assets** (registro financiero/contable).

### Problema

Los inventarios se llevan en Excel y no son confiables:

- No hay registro confiable de quién tiene cada equipo ni dónde está.
- En devoluciones a la arrendadora, se pierde semanas localizando equipos; algunos no se encuentran y se pagan por no devolución.
- Imposible entregar listados de asignación confiables a otras áreas.
- Los procesos de compra se vuelven levantamientos físicos manuales.
- La carta responsiva no se resguarda en un solo lugar; a veces no se sube.
- No hay documento formal de devolución en la práctica.
- El hardware en clientes tiene el mismo descontrol.

### Causa raíz

Tres causas de fondo (ver D-001):

1. **No hay fuente de verdad única.** Múltiples Excel + Jira + lo de Compras/Activos.
2. **La actualización del inventario está desacoplada del trabajo.** Es un paso opcional posterior que no ocurre.
3. **El diseño previo puso la integridad en manos de la disciplina**, no del sistema.

### Antecedente

Hubo un intento previo con Jira JSM + Jira Assets que se abandonó tras ~3 semanas: demasiada configuración frágil, dependiente de la disciplina del agente; una desviación en el formulario dejaba la base inconsistente sin detección. Este proyecto parte de cero con otra herramienta (ver D-002).

---

## 2. Principios de diseño

Estos principios son el criterio con el que se evalúa cualquier cambio futuro al proceso. Nacen de los errores detectados en el diseño previo.

**P1 — La unidad de control es el activo individual, no el documento ni el ticket.**
Cada activo tiene su propio ciclo de vida y estado. Los documentos (responsiva, acuse, CACEN) agrupan activos por conveniencia de un evento, pero no son la unidad de control. Confundir documento con unidad de control es la causa de fondo de varios problemas del diseño previo (ver D-010).

**P2 — El registro es consecuencia del trabajo, no un paso posterior.**
Si un registro puede hacerse "después" del trabajo físico, se cae. La actualización del inventario debe ser el acto mismo de trabajar (el check-in/check-out), no un apéndice opcional. Ningún equipo se mueve sin registro.

**P3 — El sistema impide la inconsistencia; no se confía en la disciplina.**
El camino correcto debe ser el más fácil, y los caminos incorrectos deben estar bloqueados o ser detectables. Los controles se implementan como condiciones para completar una acción, no como recordatorios.

**P4 — Cada evento genera su propio documento inmutable.**
Un documento refleja la situación del momento en que nació y no se modifica después. El estado actual se reconstruye del sistema (movimientos vigentes) más los documentos de cada evento, no editando documentos ya firmados.

**P5 — Un solo lugar para cada cosa.**
Cuando un artefacto puede vivir en dos lugares según el caso, se dispersa. Repositorio único por tipo de dato, sin excepción.

**P6 — Simplicidad sobre sofisticación.**
No se le pide al sistema que resuelva con configuración compleja lo que el proceso resuelve con una regla simple. Menos ramas, menos automatización frágil.

**P7 — Separar orquestación de flujo del registro de activos.**
Los sistemas de tickets (Jira) orquestan flujo (solicitudes, aprobaciones). El registro de activos (entidad que persiste y cambia de estado por años) vive en una herramienta de custodia (Snipe-IT). No se fuerza al activo a "vivir" en tickets.

---

## 3. Arquitectura de sistemas y fronteras

Tres sistemas, con fronteras claras de propiedad del dato (ver D-003):

| Sistema | Dueño | Responsabilidad | Fuente de verdad de |
|---|---|---|---|
| **Jira** (HPD + CACEN) | TI (HPD) / Compras-Activos (CACEN) | Orquestación de flujo: solicitud, aprobación, salida/entrada de almacén | El "quién pidió y quién aprobó" |
| **Snipe-IT** | TI / Infraestructura | Custodia operativa: estado, ubicación, asignación, historial de movimientos, artefactos | "Quién tiene qué y dónde está" |
| **Oracle Fusion — Assets** | Compras/Activos | Registro financiero/contable del activo (arrendamiento, ciclo, costo) | El dato contable del activo |

**Reglas de frontera:**

- Snipe-IT es la fuente de verdad del **custodio y la ubicación**. TI provee ese dato a Oracle.
- Oracle es la fuente de verdad del dato **contable**. No lleva asignación operativa.
- El **asset tag** que asigna Compras/Activos es el identificador primario compartido: en Snipe-IT es el `asset tag` nativo. No se inventa un identificador propio de TI (ver D-004).
- La conciliación Snipe-IT → Oracle del custodio es **periódica (mensual), no en tiempo real** (ver D-005), para evitar integraciones frágiles.
- El **CACEN no se rediseña.** El proceso de TI se engancha a él: cada salida/entrada CACEN dispara el check-out/check-in correspondiente en Snipe-IT (ver D-006).

---

## 4. Modelo conceptual de custodia

El corazón del diseño es el mecanismo nativo de Snipe-IT de **check-in / check-out con historial de custodia**:

- **Check-out:** marca un activo como en posesión de alguien. El activo no puede reasignarse a otro hasta su check-in de regreso. Esto previene por diseño la doble asignación y el escenario "equipo asignado a alguien que ya no está".
- **Check-in:** devuelve el activo a posesión de TI; cierra la responsabilidad del custodio anterior; libera el activo para lo que siga.

El inventario **no se actualiza manualmente**: es consecuencia de los check-in/check-out. El estado actual de un activo es el resultado de sus movimientos registrados (P2).

### Custodia en dos niveles (ver D-007)

Se distinguen dos tipos de custodia que el diseño previo tenía fundidos:

- **Custodio de tránsito (responsable operativo):** el técnico que saca equipos de almacén y responde por ellos hasta colocarlos. El equipo queda en estado "pendiente de asignar" a su nombre. Este nivel existe porque entre la salida de almacén y la asignación final pueden pasar semanas — y ese tramo era un hueco no modelado donde se perdían equipos.
- **Custodio final:** el empleado, cliente, espacio o área a quien se entrega definitivamente. Aquí se firma la responsiva/acuse y el activo pasa a "asignado".

La separación permite un **reporte de aging**: equipos que llevan demasiados días en tránsito con un técnico sin asignarse saltan como alerta temprana, en vez de descubrirse en la devolución a la arrendadora.

---

## 5. Modelo de datos

### 5.1 Activo

Cada activo es la unidad de control (P1). Campos:

- **Asset tag** (identificador primario; el que asigna Compras/Activos y pega físicamente).
- **Número de serie.**
- **Categoría** (define comportamiento, ver 5.2).
- **Marca, modelo.**
- **Empresa propietaria** (obligatorio; la unidad de negocio del grupo dueña del activo, ver 5.5).
- **Estado** (ver sección 6).
- **Custodio actual** (persona / cliente / **área del catálogo** / técnico en tránsito / almacén / área responsable).
- **Ubicación** (desde catálogo, ver 5.6).
- **Datos de arrendamiento** (ver 5.7): modalidad de adquisición, contrato vigente (del catálogo de contratos §5.9), vencimiento, historial de contrato.
- **Historial de movimientos** (check-in/out con fecha, responsable, folio).
- **Adjuntos** (responsiva, acuse de devolución, evidencia de borrado, pase de salida, hoja de baja).

Tres datos independientes que no deben confundirse: **empresa propietaria** (de quién es), **custodio** (quién lo usa/resguarda), **ubicación** (dónde está). Un activo puede ser de la empresa A, estar asignado a un empleado de la empresa B, y ubicado en Torre Esmeralda II.

### 5.2 Categoría y propiedad "requiere borrado"

La categoría del activo determina comportamientos automáticos (no decisión caso por caso del técnico):

- **Requiere borrado seguro:** propiedad de la categoría. `laptop`, `desktop`, `servidor` = sí. `monitor`, `teléfono básico`, `cable`, `equipo de red sin config sensible` = no (ver D-008). Esta condición aplica **siempre según categoría, sin importar motivo ni destino**: un monitor no pasa por borrado ni en devolución a arrendadora ni si lo adquiere el empleado; un equipo de cómputo sí, incluso si lo compra el mismo empleado que lo usaba.
- **Tipo de responsiva:** define qué texto de responsiva aplica (individual con responsabilidad patrimonial vs. resguardo de área).

### 5.3 Custodio

Cuatro tipos de custodio **final**:

- **Empleado** (uso personal; responsiva individual con responsabilidad patrimonial).
- **Cliente** (entidad; con contacto que firma acuse de instalación).
- **Espacio de trabajo** (puesto, sala; responsable de área firma carta de resguardo).
- **Área** (redes, servidores; responsable de área firma carta de resguardo).

Custodios **de tránsito / espera** (no finales, pero cierran huecos de responsabilidad):

- **Técnico** — custodio de tránsito entre salida de almacén y asignación final (D-007).
- **Almacén (Compras/Activos)** — custodio de espera de equipos que aguardan devolución a arrendadora resguardados en el almacén (D-029).
- **Área de infraestructura responsable** — custodio de espera de equipos en datacenter externo que aguardan devolución a arrendadora sin pasar por almacén (D-030).

### 5.4 Sitios de cliente: Institución + Sitio (ver D-009)

Para hardware en clientes, la ubicación se modela con dos ejes independientes:

- **Institución:** el banco cliente (BANAMEX, BBVA, SANTANDER, SCOTIABANK, etc.).
- **Sitio de cliente:** la ubicación física (Torre Mayor, Prado Norte, Santa Fé, Equinix, KIO Santa Fé, Torre Platino, DataPark, etc.).

Un activo con cliente se identifica por **ambos** campos, nunca solo por el banco (un banco tiene varios sitios). El catálogo de sitios de cliente es **independiente de la institución**, porque algunos son datacenters de terceros (Equinix, KIO, DataPark) que pueden alojar equipo de más de una institución.

### 5.5 Empresa propietaria (ver D-028)

El área de Infraestructura es de **servicios compartidos** para las ~4 empresas (unidades de negocio) del grupo. Cada activo **pertenece a una de esas empresas** (atributo obligatorio). Es distinto del custodio y de la ubicación. Snipe-IT tiene el concepto nativo de "Company"; la decisión de si se usa para **segmentar la vista** por empresa (cada empresa ve solo sus activos) o solo como atributo de reporte queda diferida al bloque de configuración (ver M-xxx).

### 5.6 Catálogo de ubicaciones (ver D-031)

La ubicación se toma de **catálogos**, no es texto libre (el texto libre degrada los datos). Se manejan **dos catálogos separados** (decisión del usuario):

- **Ubicaciones internas:** Torre Esmeralda II, almacén (y otras que apliquen).
- **Sitios de cliente:** institución + sitio (§5.4), incluyendo datacenters externos donde hay equipo de clientes.

Un mismo datacenter físico (p. ej. KIO) puede aparecer como sitio de cliente (si aloja equipo de un banco) y, por separado, como ubicación de equipo propio en datacenter externo. La separación de catálogos evita mezclar equipo interno con equipo de cliente.

### 5.7 Datos de arrendamiento (ver D-032)

No todos los equipos están arrendados; los que sí, deben identificarse por su contrato. Campos:

- **Modalidad de adquisición:** arrendamiento / compra (propiedad de la empresa).
- **Contrato de arrendamiento vigente:** identificador del contrato (vacío si el equipo es propiedad).
- **Fecha de vencimiento del arrendamiento:** para el equipo arrendado.
- **Historial de contrato:** preserva el vínculo pasado con un contrato aun después de que el equipo se adquiere (P4). Cuando un equipo arrendado es adquirido (por la empresa o por un empleado), la modalidad cambia a compra y el contrato vigente se vacía, **pero el historial conserva a qué contrato perteneció y hasta qué fecha**, para consultas posteriores.

Este dato habilita el **reporte de vencimientos próximos**: qué equipos vencen su arrendamiento en los próximos meses, insumo clave para planear/coordinar renovaciones y para saber qué reunir de cara a una devolución a la arrendadora — justo lo que hoy obliga a "correr a investigar". Snipe-IT maneja campos de arrendamiento/vencimiento de forma nativa; lo que no alcance, se añade como campo personalizado.

> **Implementación B1 (D-042):** arrendadora → **Supplier nativo** de Snipe-IT (Supplier = arrendadora/quien factura, no distribuidor). Modalidad, Contrato y Vencimiento → **campos personalizados** en el fieldset "Arrendamiento", colgado de todos los modelos de cómputo. Contrato = lista predefinida con los identificadores reales (D-044). El vencimiento se captura por activo (mismo valor para todos los del contrato; carga por CSV/bulk edit). Validado en B1: búsqueda/filtro por contrato funcionando.

### 5.8 Catálogo de áreas (jerárquico, ver D-035)

Los equipos pueden asignarse a **áreas** como custodio (monitores en espacios de trabajo de Contabilidad, servidores a cargo de la subárea Redes, etc.). Las áreas se modelan en **un solo catálogo jerárquico** (empresa → área → subárea):

- **Empresa** (las ~4 del grupo, §5.5).
- **Áreas** de cada empresa (Contabilidad, Operaciones, TI, etc.).
- Dentro de TI: sus áreas (Infraestructura, QA/BA, Desarrollo).
- Dentro de TI Infraestructura: sus subáreas (Servidores, Redes, Microinformática, soporte brokers, soporte aplicaciones).

Reglas:

- **Cualquier nodo del árbol puede ser custodio-área** de un equipo (con un responsable asignado).
- Una misma área puede actuar como **custodio de infraestructura** (Redes con equipos de red en datacenters) o como **área usuaria** (Redes con los monitores de sus puestos): es la misma entrada del catálogo; el papel lo determina el tipo de equipo asignado, no el área. Por eso es **un solo catálogo, no dos** (evita duplicar "Redes" y mantener sincronía).
- Cada nodo que pueda ser custodio tiene un **responsable titular fijo** (atributo del nodo): la persona que firma la carta de resguardo por esa área. Al asignar a un área, el sistema deriva el responsable que firma.
- El catálogo se carga **bajo demanda** (D-036): solo áreas con equipo efectivamente asignado, empezando por las de TI Infraestructura (fijas y conocidas), agregando áreas usuarias cuando aparezca equipo asignado. No se construye el organigrama completo de las 4 empresas por adelantado.

> **Implementación B1 (D-049, matiza D-035):** la entidad nativa **Department** de Snipe-IT tiene *Manager* (= responsable titular) y se liga a Company/Location, pero es **plana** (no soporta anidamiento padre-hijo). Las áreas se implementan como **Departments planos con la jerarquía expresada en el nombre** (ej. "TI - Infraestructura - Redes ..."). Criterio de granularidad: existe un área al nivel donde hay un responsable que firma el resguardo. Las áreas de Redes/Servidores **codifican en el nombre las empresas que atienden** (nombres explícitos, no "el resto" implícito).

> **Implementación B2 (D-052, resuelve la deuda de Manager):** las **16 áreas** (las 15 de B1 + "Administración - Compras Activos", D-052) tienen su **Manager asignado** tras crear los usuarios en B2. El Manager de cada Department es el responsable titular que firma la carta de resguardo por esa área (cubre D-036). Una persona puede ser Manager de más de un área (ej. Ignacio Solorzano en TI y TI - Desarrollo). Con esto queda saldada la deuda que B1 heredó a B2.

### 5.9 Catálogo de contratos de arrendamiento (entidad, ver D-037)

El contrato de arrendamiento es una **entidad de primer nivel** (catálogo), no un texto suelto en cada activo. Cada contrato tiene: identificador, arrendadora, fechas (inicio, vencimiento), empresa titular del grupo, y sus **equipos ligados**.

Beneficio: las renovaciones se planean **por contrato**, no equipo por equipo ("el contrato X vence en marzo, tiene 40 equipos, hay que decidir qué se renueva/devuelve/adquiere"). El reporte de vencimientos (§5.7) se vuelve confiable al filtrar contratos por fecha. El concepto de contrato no es tan nativo en Snipe-IT como ubicación o empresa; la implementación exacta se aterriza en el bloque de configuración.

> **Implementación B1 (D-043, revisa D-037):** el detalle contractual vive en el **sistema propio del usuario** (fuente de verdad). En Snipe-IT el contrato **NO** es entidad con ficha, sino un **atributo de agrupación consultable** del activo (campo personalizado tipo lista con los identificadores reales). El "reporte de vencimientos por contrato" se obtiene filtrando activos por Contrato + Vencimiento. Deuda sobre ciclo de vida del contrato (vencer/archivar/multi-arrendador): M-013.

### 5.10 Cambio de modalidad y salidas registradas como evento (ver D-038)

Los eventos que cambian la naturaleza del activo **se registran como movimiento con fecha, responsable y motivo** en el historial del activo, no como edición silenciosa de un campo (aprovecha el historial nativo, P2). Aplica a:

- **Cambio de modalidad** de arrendamiento a compra (adquisición por la empresa): queda registrado el evento con su motivo ("adquisición al vencimiento del contrato X"), de modo que el historial explique *por qué, cuándo y a partir de qué* cambió, complementando el historial de contrato (§5.7).
- **Venta al custodio / tercero:** queda registrado el evento "vendido al custodio el día Y".

Esto da trazabilidad completa sin modelar el proceso administrativo (que sigue fuera de alcance, D-034): tres piezas cuentan la historia — el estado/modalidad actual, el historial de contrato, y el evento con su motivo.

---

## 6. Catálogo de estados del activo

| Estado | Significado | Custodio |
|---|---|---|
| **En almacén** | Disponible para asignar/reasignar | Ninguno (almacén) |
| **En tránsito (técnico)** ⟵ *renombrado en B2.7 desde "Pendiente de asignar"* | En poder de un técnico temporalmente (salida de almacén, retorno de devolución, o reubicación cliente-cliente). Estado **único** de tránsito, Status Type Deployable (D-055) | Técnico |
| **Asignado** *(no es status label — ver nota)* | En uso por su custodio final | Empleado/cliente/espacio/área |

> **Nota B2.7 (D-055):** "Asignado" **no se materializa como status label** en Snipe-IT. Al hacer check-out de un activo Deployable, Snipe-IT le sobrepone el meta-estado automático **"Deployed"** y conserva visible el label previo. La distinción tránsito/asignado se obtiene por el **tipo de custodio** (técnico vs. custodio final), no por el label. Consecuencia: la vista de estado no refleja limpiamente "asignado" (M-018). El mapeo completo de cada estado a su Status Type de Snipe-IT está en **D-055**.
| **En reparación** | Interna o con proveedor; el sistema recuerda el origen | (recuerda origen) |
| **Pendiente de devolución a arrendadora** | Recuperado, aguardando salida hacia la arrendadora | Almacén (si en almacén) o área responsable (si en datacenter externo) |
| **Devuelto a arrendadora** | Salió definitivamente hacia la arrendadora (fin de arrendamiento) | Ninguno (fuera del parque) |
| **Vendido al custodio** | Adquirido por el empleado/tercero al fin del arrendamiento | Ninguno (fuera del parque) |
| **Dado de baja** | Retirado definitivamente por obsolescencia/daño; requiere hoja firmada por Director | Ninguno |
| **Extraviado** | Perdido; no vuelve a almacén; dispara resolución patrimonial | (último custodio) |

Nota sobre **adquisición por la empresa** al fin del arrendamiento: no es un estado final de salida. El activo **permanece** en el parque (sigue "asignado" o "en almacén" según dónde esté); lo que cambia es su **modalidad de adquisición** de arrendamiento a compra (§5.7). No sale del inventario.

Transiciones válidas: las definidas por los procesos de Asignación (sección 7) y Devolución (sección 8). No existen transiciones fuera de esas.

---

## 7. Proceso de Asignación

Diagrama de negocio (versión 2, corregida). Flujo de arriba hacia abajo.

### 7.1 Solicitud y aprobación (Jira)

- El usuario / RH levanta la solicitud de equipo (nuevo, préstamo o renovación) en Jira (HPD).
- Aprueba el **director del área solicitante** (ver D-011: hoy el director del área aprueba).

### 7.2 Salida de almacén + custodia de tránsito

- Se abre el **CACEN de salida** (proceso de Compras/Activos, sin cambios).
- Compras/Activos valida el CACEN y entrega los equipos al técnico.
- **En la entrega, Compras/Activos hace el check-out al técnico** en Snipe-IT (Modelo B, ver D-012): el equipo no se entrega sin quedar registrado a nombre del técnico. Estado: "pendiente de asignar".
- El activo queda con folio del CACEN de salida, fecha y responsable. Se habilita el cálculo de **aging** de tránsito.
- La solicitud en el CACEN lleva **número de serie** (requisito de Compras/Activos). La consulta de disponibles se hace en Snipe-IT (estado "en almacén"). La concurrencia entre los ~5 técnicos instaladores se maneja por **coordinación ligera entre ellos**, no por un motor de reservas (ver D-013).

### 7.3 Asignación final al custodio

- El técnico prepara/configura el equipo.
- **Transición del técnico al custodio final:** check-in del técnico + check-out al custodio. Estado: "asignado".
- Se ramifica según el sujeto (empleado / cliente / espacio / área), cada uno con su artefacto (sección 10).
- El documento (responsiva/acuse/resguardo) es **por evento, con folio, puede amparar varios activos, e inmutable** (P1, P4).

### 7.4 Aceptación o rechazo

- El custodio acepta (firma) o **declina con motivo** (Snipe-IT soporta declinación).
- Si rechaza (no es lo que pidió, llega dañado), el equipo regresa al técnico.

### 7.5 Registro

- El inventario se actualiza automáticamente como consecuencia del movimiento (P2).

---

## 8. Proceso de Devolución

Diagrama de negocio (versión 3, corregida). El **motivo** (por qué regresa) y el **destino** (a dónde va) son **dimensiones independientes** (ver D-014): un mismo motivo puede terminar en cualquier destino. El destino define artefactos y candados, no el motivo.

### 8.1 Motivos

Baja de empleado · empleado/cliente ya no lo requiere · baja de servicio del cliente · renovación · **daño/pérdida** (rama especial, ver 8.6).

### 8.2 Recepción por TI (check-in + acuse)

- TI recibe el equipo y hace **check-in por cada activo devuelto**.
- Se genera un **acuse de devolución** con folio propio, que ampara **solo lo devuelto** (ver D-015). La **responsiva original queda intacta** (P4): no se "cancela". Firman quien entrega y quien recibe.
- Resuelve el caso de devolución parcial: si un empleado con 4 activos devuelve 1 monitor, se hace check-in solo de ese monitor; los otros 3 siguen a su nombre con su responsiva vigente.

### 8.3 Control transversal: borrado seguro (ver sección 9.2)

Ocurre en la recepción, **antes** de decidir el destino, porque se dispara por "el equipo trae datos", no por el destino.

### 8.4 Destino

Destinos **internos** (el equipo permanece en el parque):

- **Almacén · conservar:** estado "en almacén", disponible para reasignar.
- **Almacén · baja:** por obsolescencia/daño. Requiere **hoja de baja firmada por el Director de Infraestructura** (candado obligatorio, ver D-016) → estado "dado de baja".
- **Reparación:** estado "en reparación"; el sistema recuerda el origen. Al regresar reparado, vuelve a su origen o a almacén si ya no aplica (ver D-017).

Destinos de **fin de arrendamiento** (§8.7).

### 8.5 Reubicación directa entre clientes (ver D-018)

Traslado cliente A → cliente B sin pasar por almacén. Secuencia real registrada en orden: check-in de A → borrado seguro con evidencia (si aplica por categoría) → check-out a B → acuse de instalación firmado por contacto de B. Aunque físicamente no toque almacén, los eventos quedan registrados para no perder rastro.

### 8.6 Rama especial: daño o pérdida (ver D-019)

- Se dictamina la causa (dictamen técnico: mal uso vs. falla natural vs. pérdida).
- Si es **imputable** al custodio, aplica la responsiva (reparación o reposición).
- Equipo **perdido:** se marca como "extraviado" (no vuelve a almacén); se coordina reposición/cobro.
- El reparto de responsabilidades de dictamen y resolución está **pendiente de ratificar** con las áreas (ver M-xxx y sección 11).

### 8.7 Fin de arrendamiento (ver D-029, D-030, D-032, D-033)

Cuando vence un contrato de arrendamiento hay **tres desenlaces**. Los tres comparten que el equipo pasó primero por check-in y por **borrado seguro si su categoría lo requiere** (§9.2):

**a) Devolución a la arrendadora.** El equipo se regresa. Nunca queda sin custodio durante la espera (D-029):
- *Equipo en Torre Esmeralda II / almacén:* check-in del custodio → check-out al **almacén** como custodio de espera, estado "pendiente de devolución a arrendadora" (resguardado mientras se junta el lote y se coordina logística) → salida hacia la arrendadora (con pase de salida, §9.1) → estado "devuelto a arrendadora".
- *Equipo en datacenter externo* (Equinix, KIO, DataPark) (D-030): no pasa por almacén ni por Torre Esmeralda II. Check-in por el equipo de servidores/red → custodio de espera = **área de infraestructura responsable**, estado "pendiente de devolución a arrendadora" → salida directa del datacenter hacia la arrendadora → estado "devuelto a arrendadora". **No requiere el pase de salida de Torre Esmeralda II** (no cruza ese edificio; el datacenter tiene su propio control, ajeno a TI).
- El estado "pendiente de devolución a arrendadora" habilita el **reporte de lo que está por devolver**, con fechas — lo que hoy obliga a "correr a investigar" en cada devolución.
- La devolución a arrendadora **no requiere hoja firmada por el Director** (es lo normal al fin del ciclo, no una baja por obsolescencia).
- **No devolución (equipo faltante):** si al armar el lote un equipo no aparece, se registra la situación para que sea visible y dispare búsqueda antes de tener que pagarlo a la arrendadora. Se registra el hecho; no se modela un flujo complejo (ver D-033 y M-xxx).

**b) Compra por el empleado / venta a tercero.** El custodio (o un tercero) adquiere el equipo. Pasa por borrado seguro si aplica por categoría (un equipo de cómputo comprado por el mismo empleado **sí** se borra; un monitor no). Estado final "vendido al custodio". El activo se archiva (sale del parque activo, permanece en histórico). El **historial de contrato se conserva** (§5.7).

**c) Adquisición por la empresa.** La empresa se queda el equipo en vez de devolverlo. El activo **no sale del parque**: cambia su **modalidad de adquisición** de arrendamiento a compra, se vacía el contrato vigente y **se conserva el historial de contrato** (§5.7). Sigue "asignado" o "en almacén" según dónde esté.

**Alcance acotado de venta/compra (D-034):** como el proceso administrativo de venta/compra **no está bien definido** y lo dispararía TI aunque debería ser Compras/Activos, el alcance de TI se limita a **registrar correctamente la transición del activo** (estado final + fecha + rastro + historial de contrato). No se modela el proceso administrativo de la compraventa (gestión con la arrendadora, valor residual, documento de compraventa) — eso es de Compras/Activos. Pendiente en MAINTENANCE por si se formaliza después.

---

## 9. Controles transversales

### 9.1 Pase de salida del edificio (ver D-020)

- Se dispara por **dos condiciones combinadas**: el equipo **no es laptop** Y **sale físicamente de Torre Esmeralda II** (el edificio donde la empresa renta oficina).
- Aplica sin importar el custodio ni si la salida es temporal o definitiva, **siempre que salga de Torre Esmeralda II**. Incluye: empleado que se lleva torreta financiera / monitores / desktop a casa; equipo que sale a un cliente; devolución a arrendadora desde el edificio; envío a reparación externa desde el edificio.
- **No aplica** a equipo que nunca cruza Torre Esmeralda II — p. ej. servidores/red en datacenters externos (Equinix, KIO, DataPark) que se retiran directamente del datacenter. Esos sitios tienen su propio control de salida, ajeno a TI.
- Formato **ya existe** (definido por TI, en **Word**). Firma el **Director de Infraestructura**.
- **Se resguarda** ligado al activo y al movimiento (hoy no se guardaba; es un cambio). El personal de seguridad de Torre Esmeralda II (externo, del arrendador del inmueble) lo solicita.

### 9.2 Borrado seguro (ver D-021)

- **Obligatorio si la categoría lo requiere** (laptop, desktop, servidor). La condición es **siempre por categoría** (D-008), sin importar motivo ni destino: aplica igual en devolución interna, devolución a arrendadora, compra por el empleado, o adquisición por la empresa. Un monitor nunca pasa por borrado; un equipo de cómputo comprado por el mismo empleado que lo usaba **sí**.
- Es **condición para cerrar el check-in** (cuando aplica): registrar resultado + **adjuntar evidencia** que compruebe el borrado (requisito de auditoría: no basta la constancia, debe subirse evidencia).
- Salidas válidas: **hecho** (con evidencia) · **no aplica** (categoría sin datos) · **destrucción física del medio** (equipo dañado que no se puede borrar).
- **Excepción documentada:** equipo que va a **reparación** puede salir **sin borrado**, como decisión consciente y registrada (equipo dañado que no enciende / debe diagnosticarse). Al regresar reparado, borrado diferido si aplica.
- Uniforme para todo tipo de equipo con datos (cierra el hueco actual: servidores/red documentados, laptops en tierra de nadie).
- La verificación de que la evidencia sea genuina se hace por **auditoría de muestreo** (Snipe-IT obliga a adjuntar, pero no valida el contenido — ver sección 12).

---

## 10. Artefactos documentales

Todos viven en un **repositorio único**: adjuntos al activo y al movimiento en Snipe-IT (P5). Se acabó el "a veces al HPD, a veces al CACEN".

> Nota de terminología: Snipe-IT llama **EULA** (*End User License Agreement*, un término heredado del software) a su función de **texto de aceptación con firma**. En este proyecto esa función se usa para implementar las **responsivas**. Donde se lea "función EULA de Snipe-IT", entiéndase "el mecanismo de Snipe-IT para mostrar el texto de la responsiva y capturar la firma".

| Artefacto | Cuándo | Quién firma | Naturaleza |
|---|---|---|---|
| **Responsiva individual** | Asignación a empleado | Empleado (resp. patrimonial) | Función EULA de Snipe-IT, por evento/folio, inmutable |
| **Carta de resguardo de área** | Asignación a espacio/área | Responsable de área (SIN resp. patrimonial) | Función EULA, variante de categoría. **Artefacto nuevo, por diseñar** |
| **Acuse de instalación (cliente)** | Asignación a cliente | Contacto del cliente | **Artefacto nuevo, por diseñar** |
| **Acuse de devolución** | Devolución (por activo) | Quien entrega + quien recibe (TI) | Ampara solo lo devuelto; responsiva original intacta. **Artefacto nuevo, por diseñar** |
| **Evidencia de borrado seguro** | Check-in de equipo con datos | (adjunto técnico) | Obligatorio si categoría lo requiere; formato según herramienta de wipe (por confirmar) |
| **Pase de salida** | No-laptop que sale de Torre Esmeralda II | Director de Infraestructura | Formato existente (**Word**); ahora se resguarda |
| **Hoja de baja** | Destino baja (obsolescencia/daño) | Director de Infraestructura | Formato existente (**Excel**); candado obligatorio |

Los tres artefactos marcados "por diseñar" (carta de resguardo de área, acuse de instalación de cliente, acuse de devolución) se definen en su bloque de implementación (B3/B4). No existen hoy.

### 10.1 Responsivas en Snipe-IT (ver D-022)

> ⚠️ **REVISADO en B2.7 (D-056) — el mecanismo de abajo YA NO APLICA.** La validación en instancia desmintió que el EULA nativo sirviera para las responsivas de este diseño (variante por custodio no por categoría; se dispara en todo check-out incluido el tránsito; texto no editable al vuelo; firma por activo no por evento). Además **Legal prefiere firma en papel** (M-001 resuelto). **Nuevo mecanismo:** los documentos se generan/firman **en papel**, se **escanean** y se **adjuntan** al activo vía la sección **Files** de Snipe-IT (PDF, autoría y fecha registradas). El folio amarra los activos de un mismo evento. El control de cumplimiento es **detectivo + muestreo** (D-057), no candado nativo. El detalle multi-activo (folio vs. duplicado) se decide en el bloque de rediseño B3+B4 (M-019). El texto original se conserva abajo como registro histórico del diseño B0.

- ~~Se implementan con la **función EULA nativa** de Snipe-IT~~ *(reemplazado, ver nota)*: logo (branding), texto legal de la responsiva, datos del activo autocompletados (asset tag, serie, modelo, fecha, custodio), y **firma digital** capturada en pantalla/táctil, guardada como PDF firmado.
- **Dos variantes:** responsiva individual (con responsabilidad patrimonial) y carta de resguardo de área (sin responsabilidad patrimonial). ⚠️ **CORREGIDO en B2.7 (D-056):** el diseño original decía "Snipe-IT permite EULA por categoría, lo que soporta las dos variantes" — **esto es falso**: la variante depende del **custodio** (empleado→individual, área→resguardo), no de la categoría; una misma categoría (p. ej. laptop) puede ir a ambos. El EULA nativo se ata a categoría y **no** puede distinguir por custodio. Por esto y otros tres motivos (ver D-056), las responsivas **ya no se implementan con el EULA nativo**.
- La responsiva actual de CENCOR (validada) encaja: título + tabla de equipos + 3 párrafos de compromiso + firma. El "No. Inv. CENCOR" = asset tag nativo.
- **Documentos multi-activo:** el check-out masivo asigna varios activos en una operación; el folio común los amarra al mismo documento. Granularidad por activo se conserva.
- **Pendientes con Legal** (ver M-xxx): (1) qué del formato es requisito vs. adaptable; (2) crítico: validez de la firma digital vs. exigencia de firma autógrafa en papel. El editor del texto de EULA es texto plano (markdown), no editor rico; si Legal exige formato corporativo elaborado, se personaliza la plantilla PDF (código, open source) — decisión diferida hasta tener el requisito real.

---

## 11. Roles y RACI

**Actores:** ITAM (IT Asset Manager, rol dedicado nuevo) · Téc (técnico de infraestructura) · DIR (Director de Infraestructura, hoy el propio responsable del proyecto) · Alm (Compras/Activos: almacén + CACEN) · RH · AprA (director del área solicitante) · Cust (custodio).

> El **IT Asset Manager** es el dueño de la disciplina (la "A" en casi todo): rinde cuentas de la integridad del registro. Es la pieza que faltaba (la gestión no era responsabilidad de nadie). Transición: el responsable del proyecto opera/supervisa al inicio; delega al ITAM una vez estabilizado (ver D-023).

### RACI — Asignación

| Actividad | ITAM | Téc | DIR | Alm | RH | AprA | Cust |
|---|---|---|---|---|---|---|---|
| Levantar solicitud (Jira) | I | | | | I | | R |
| Aprobar solicitud | I | | I | | | A/R | |
| Abrir CACEN de salida | I | R | | C | | | |
| Validar CACEN y entregar al técnico | I | C | | A/R | | | |
| Check-out al técnico (tránsito) | A | C | | R | | | |
| Vigilar aging de tránsito | A/R | I | I | | | | |
| Preparar/configurar equipo | C | R | | | | | |
| Transición a custodio final | A | R | | | | | I |
| Generar responsiva/resguardo/acuse | A | R | | | | | C |
| Firma del custodio (aceptación) | I | C | | | | | R |
| Firmar pase de salida | C | R | A | | | | I |
| Registro de inventario | A | R | | | | | |

### RACI — Devolución

| Actividad | ITAM | Téc | DIR | Alm | RH | AprA | Cust |
|---|---|---|---|---|---|---|---|
| Disparar devolución (entrega) | I | | | | C | | R |
| Notificar baja de empleado | I | | | | A/R | | |
| Recibir equipo · check-in por activo | A | R | | | | | C |
| Generar acuse de devolución | A | R | | | | | C |
| Ejecutar borrado seguro + evidencia | A | R | | | | | |
| Autorizar excepción de borrado (reparación) | A/R | C | I | | | | |
| Enviar a almacén (conservar) | I | R | | A | | | |
| Dar de baja + hoja firmada | R | C | A | I | | | |
| Enviar a reparación | A | R | | | | | |
| Firmar pase de salida (arrendadora/rep. ext.) | C | R | A | I | | | |
| Dictamen técnico de daño/pérdida *(pendiente ratificar)* | A/R | C | I | | | | |
| Resolución patrimonial — empleado *(pendiente)* | C | | I | | A/R | | I |
| Resolución patrimonial — cliente/arrendadora *(pendiente)* | C | | I | A/R | | | |
| Registro contable de baja/pérdida (Oracle) | C | | I | A/R | | | |

---

## 12. Procesos periódicos

Fuera del flujo de cada evento (ver D-005):

| Proceso | Cadencia | Responsable |
|---|---|---|
| Conciliación de custodio Snipe-IT → Oracle | Mensual | ITAM (A/R), Alm (C) |
| Conciliación física antes de devolución a arrendadora | Por evento de devolución de arrendamiento | ITAM (A/R) |
| Auditoría por muestreo de evidencias de borrado | Periódica | ITAM (A/R) |

La auditoría de muestreo existe porque Snipe-IT obliga a adjuntar evidencia de borrado pero no puede validar que sea genuina (P3 tiene un límite: la herramienta fuerza el registro, la verificación de calidad es por muestreo).

---

## 13. Alcance por fases

El proyecto arranca acotado a **cómputo-empleados** (el mayor dolor y volumen), se estabiliza, y luego replica (ver D-024 y BLOCKS.md):

- **Fase 1 (B1–B7):** cómputo-empleados a producción.
- **Fase 2 (F2):** hardware en clientes (reusa lo construido; añade modelo institución+sitio y acuse de cliente).
- **Fase 3 (F3):** servidores y equipos de red (inventario más estático).

Las fases 2 y 3 no se detallan por adelantado (P6): se aterrizan cuando la fase 1 esté estable.

---

*SPECS.md v1.4 — Actualizado en B2.7 (revisiones por hallazgos de instancia: §6 estados D-055, §10 responsivas D-056). Fuente de verdad del diseño. Las justificaciones viven en DECISIONS.md.*
