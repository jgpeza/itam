# BLOCKS.md — Plan de bloques

**Versión:** 1.1
**Proyecto:** Gestión de Activos de TI (Infraestructura) sobre Snipe-IT
**Cierre de:** B1-Puesta en marcha

> Plan de bloques de alcance acotado (metodología §5). Cada bloque cierra con entregable
> validado o configuración funcional, y con el ritual de canónicos (§10). El orden respeta:
> cimientos antes que datos, flujos antes que carga masiva (D-027), sin PoC (D-026).

---

## Estado global

- **Fase 1** (B1–B7): cómputo-empleados a producción.
- **Fase 2** (F2): hardware en clientes.
- **Fase 3** (F3): servidores y equipos de red.

| Bloque | Nombre | Estado |
|---|---|---|
| B0 | Diseño | **Cerrado** |
| B1 | Puesta en marcha y modelo de datos | **Cerrado** |
| B2 | Roles, permisos y usuarios | **Cerrado** |
| B3 | Flujo de asignación | Pendiente |
| B4 | Flujo de devolución | Pendiente |
| B5 | Carga masiva y reconciliación física | Pendiente |
| B5.5 | Campaña de regularización de responsivas | Pendiente |
| B6 | Amarre CACEN y conciliación Oracle | Pendiente |
| B7 | Reportes, controles y producción | Pendiente |
| F2 | Fase clientes | Futuro |
| F3 | Fase servidores/red | Futuro |

---

## B0 — Diseño ✓ CERRADO

**Alcance:** diagnóstico, elección de herramienta, diseño de procesos (asignación, devolución, fin de arrendamiento, controles), modelo de datos, RACI, artefactos, principios, plan de bloques.

**Entregables:** SPECS.md, DECISIONS.md (39 decisiones), DIAGRAMAS.md, CLAUDE.md, BLOCKS.md, MAINTENANCE.md (11 pendientes). Metodología corregida a v1.5. Template de HANDOFF adaptado.

**Validación:** el diseño se validará implementando de forma incremental (sin PoC, D-026).

---

## B1 — Puesta en marcha y modelo de datos

**Alcance:** Contratar/habilitar Snipe-IT hospedado. Construir "el universo" antes de cargar activos: categorías (con propiedad "requiere borrado" por categoría, D-008), catálogo de estados, empresas propietarias (~4), catálogos de ubicaciones (internas y sitios de cliente, separados, D-031), catálogo de áreas jerárquico (bajo demanda, empezando por TI Infraestructura, D-035/D-036), catálogo de contratos de arrendamiento (D-037/M-011), fabricantes y modelos.

**Depende de:** nada (primer bloque de implementación).
**Entrega a B2/B3/B5:** el modelo base sobre el que se configura todo lo demás.
**Cierre cuando:** el modelo está cargado y validado con unos activos de prueba. Definir cómo se modela el contrato en Snipe-IT (M-011).

**✓ CERRADO (B1).** Universo construido y validado en Snipe-IT v8.7.0 (Basic Hosting mensual, D-040):
- Empresas propietarias (5); categorías (4, con propiedad "requiere borrado" por diseño, D-008); estados (8 status labels, SPECS §6); fabricantes (Fase 1); arrendadoras como Suppliers (3; solo Dell Leasing Mexico en Fase 1).
- Arrendamiento (M-011 resuelto, D-042/D-043): Supplier nativo + fieldset "Arrendamiento" (Modalidad, Contrato lista de 39 contratos DLM, Vencimiento).
- Modelos específicos (31, D-045) por import CSV con fieldset colgado (D-046).
- Ubicaciones internas (9, D-048); áreas/Departments (15, planas con jerarquía en el nombre, D-049).
- **Validado con evidencia:** activo de prueba con contrato; búsqueda/filtro por contrato funcionando (requisito central del arrendamiento demostrado).
- Empresa como atributo sin FMCS (M-005 resuelto, D-041). Nomenclatura Title Case (D-047).
**Pendientes que pasan a otros bloques:** Manager de áreas → B2 (requiere usuarios); reporte de vencimientos por rango → B7; carga de ~2000 activos → B5. Deudas nuevas: M-012, M-013, M-014, M-015.

---

## B2 — Roles, permisos y usuarios

**Alcance:** Configurar grupos con permisos acotados (D-025): Administrador (responsable + ITAM), Técnicos de infraestructura (~20), Almacén (Compras/Activos, check-out/in + lectura). Reservar la baja al grupo Administrador (candado D-016). Alta de las personas. Decidir segmentación de vista por empresa (M-005).

**Depende de:** B1 (empresas y estructura).
**Entrega a B3/B4:** los actores pueden operar en su carril.
**Cierre cuando:** cada rol hace solo lo que le toca, probado con una cuenta de cada tipo.

**✓ CERRADO (B2).** Roles, permisos y usuarios configurados y validados en Snipe-IT v8.7.0:
- **3 grupos de permisos (D-053):** Administrador (Superadmin), Operación de Activos (renombrado desde "Técnicos", D-051), Almacén. Candado de baja (D-016) implementado quitando Assets:delete a los dos grupos operativos.
- **25 usuarios** dados de alta: la cuenta del Director (jgarcia@cencor.com, D-054) + 24 personas (23 por import CSV + 2 responsables creados manualmente). Reparto: 3 Administrador / 12 Operación de Activos / 3 Almacén / 8 responsables sin grupo (login deshabilitado).
- **Department nuevo "Administración - Compras Activos" (D-052):** catálogo de áreas de 15 → **16**, todas con **Manager asignado** (salda la deuda que B1 heredó: responsable titular por área para el resguardo, D-036).
- **Validado con prueba funcional (evidencia real):** una cuenta de cada grupo probada. Operación de Activos y Almacén ven "This item cannot be deleted" (candado demostrado); solo Administrador puede borrar; cada rol hace solo lo suyo. Activo y logins de prueba revertidos tras validar.
**Deudas nuevas:** M-016 (el importador no lleva grupo ni Manager → regla operativa del ITAM en 3 pasos), M-017 (verificar a futuro que los responsables sin grupo no puedan iniciar sesión).

---

## B3 — Flujo de asignación

**Alcance:** Configurar check-out; custodia de tránsito del técnico (dos movimientos, D-007/D-012); aging de tránsito; responsivas vía función EULA (dos variantes: individual y resguardo de área, D-022); acuse de instalación de cliente. **Diseñar los artefactos nuevos**: carta de resguardo de área, acuse de instalación de cliente (SPECS §10). Aceptación/rechazo. Pase de salida (condición Torre Esmeralda II, D-020).

**Depende de:** B1, B2. **Bloqueo parcial:** el formato de responsiva depende de M-001/M-002 (Legal) para su forma final; se puede avanzar la mecánica y ajustar el texto.
**Entrega a B4/B5.5:** el mecanismo de responsiva funcionando.
**Cierre cuando:** se puede asignar un equipo de punta a punta con su responsiva.

---

## B4 — Flujo de devolución

**Alcance:** Configurar check-in por activo; acuse de devolución (**artefacto nuevo por diseñar**, D-015); borrado seguro con evidencia adjunta obligatoria (condicionado por categoría, D-021); estados de destino (almacén, baja con candado, reparación); rama de daño/pérdida; fin de arrendamiento con sus tres desenlaces y custodio de espera (D-029/D-030/D-033); reubicación cliente-cliente (D-018); registro de cambio de modalidad como evento (D-038).

**Depende de:** B1, B2, B3. Requiere M-003 (formato de evidencia de borrado) para cerrar bien la parte de borrado.
**Entrega a B5.5/B7:** el ciclo de devolución completo.
**Cierre cuando:** se puede devolver un equipo con todo su rastro (check-in, acuse, borrado con evidencia, destino).

---

## B5 — Carga masiva y reconciliación física

**Alcance:** Limpiar y reconciliar los Excel actuales (no confiables). Cargar usuarios (primero). Cargar los ~2000 activos vía **import CSV** con su custodio actual, empresa propietaria, ubicación, y datos de arrendamiento (modalidad, contrato, vencimiento). **Reconciliación física** de arranque: confirmar equipo por equipo quién lo tiene realmente. El importador CSV hace checkout a personas/ubicaciones; para no-personas, checkout masivo.

**Depende de:** B1 (universo construido), B3, B4 (flujos validados sobre el modelo). D-027: carga después de flujos.
**Entrega a B5.5/B7:** el inventario real cargado.
**Cierre cuando:** los ~2000 activos están en Snipe-IT con custodio reconciliado contra la realidad física.
**Nota:** la reconciliación física y la regularización de responsivas (B5.5) se hacen en el **mismo pase** para no visitar dos veces al empleado.

---

## B5.5 — Campaña de regularización de responsivas

**Alcance:** Lograr que **todo equipo con usuario tenga su responsiva** (regla dura de saneamiento). Para responsivas existentes: recuperar, digitalizar, adjuntar al activo. Para faltantes: **generar** una nueva (el empleado firma), regularizando. Se ejecuta en el mismo pase que la reconciliación física de B5. La firma de la responsiva valida de paso que el custodio efectivamente tiene el equipo y sigue en la empresa.

**Depende de:** B5 (activos cargados). **BLOQUEANTE: M-001** (validez de firma digital, Legal) debe resolverse **antes** de arrancar, para no generar cientos de responsivas de una forma que Legal rechace. Ver M-007 (esfuerzo de rescate).
**Cierre cuando:** reporte "equipos con usuario sin responsiva = 0".

---

## B6 — Amarre CACEN y conciliación Oracle

**Alcance:** Establecer la disciplina operativa que conecta cada movimiento CACEN con su check-out/check-in en Snipe-IT (por proceso, no técnico, D-006). Definir formato y cadencia de la conciliación mensual del custodio hacia Oracle (D-005). Coordinación ligera de concurrencia entre instaladores (D-013/M-010).

**Depende de:** B3, B4 (flujos operando).
**Cierre cuando:** el proceso convive de forma estable con Compras/Activos y se produce la primera conciliación mensual a Oracle.

---

## B7 — Reportes, controles y producción

**Alcance:** Configurar los reportes que hoy no existen: asignaciones por persona/empresa, aging de tránsito, equipos por devolver a arrendadora (estado "pendiente de devolución"), vencimientos de contrato próximos (D-032), no devoluciones/faltantes. Auditoría por muestreo de evidencias de borrado (SPECS §12). Corte a producción de cómputo-empleados.

**Depende de:** todos los anteriores.
**Cierre cuando:** el área opera sobre Snipe-IT y se generan los listados confiables que hoy faltan. Fin de Fase 1.

---

## F2 — Fase clientes (futuro)

Replica lo construido para hardware en clientes. Añade uso pleno del modelo institución+sitio (D-009) y el acuse de instalación de cliente. No se detalla hasta que Fase 1 esté estable (P6).

## F3 — Fase servidores/red (futuro)

Replica para servidores y equipos de red (inventario más estático). Disparo de devolución por fin de ciclo de arrendamiento (48 meses) o proyecto. No se detalla hasta que Fase 1 esté estable.

---

*BLOCKS.md v1.2 — Actualizado al cierre de B2. Se actualiza al cerrar cada bloque.*
