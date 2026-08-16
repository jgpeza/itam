# BLOCKS.md — Plan de bloques

**Versión:** 1.3
**Proyecto:** Gestión de Activos de TI (Infraestructura) sobre Snipe-IT
**Cierre de:** B1 · **Actualizado:** B2.7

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
| B2.7 | Auditoría de viabilidad y evaluación de herramienta | **Cerrado** |
| B3+B4 | Rediseño integral de asignación y devolución sobre capacidades reales de Snipe-IT | Pendiente (siguiente) |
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

## B2.7 — Auditoría de viabilidad y evaluación de herramienta ✓ CERRADO

**Origen:** mini-bloque que emergió al arrancar B3. Al validar en instancia las primeras piezas del flujo de asignación, se detectó que el diseño de B0 asumió capacidades que Snipe-IT no tiene. En lugar de descubrir los choques de a uno bloque por bloque, se hizo un barrido consciente de supuestos (B3+B4) y una evaluación de herramienta contra alternativas — la validación que faltó en B0 (que saltó la PoC, D-026).

**Alcance ejecutado:**
- **Inventario de supuestos B3+B4** contra la instancia real, clasificados en verificado / desmentido / sin verificar.
- **Cuatro hallazgos sobre el EULA nativo** (desmienten D-022): variante por categoría y no por custodio; disparo en todo check-out incluido el tránsito; texto no editable al vuelo; firma por activo y no por evento.
- **Candados de cumplimiento no nativos** (D-057): el check-out se completa sin firma, el check-in sin evidencia, y no hay acuse de devolución nativo.
- **Patrón documental validado**: la sección Files de Snipe-IT adjunta PDF (25 MB) con autoría y fecha → habilita "papel + escaneo + adjunto" (D-056).
- **Fricción de estados** confirmada (D-055/M-018) y **custodio-área** resuelto (D-058).
- **Evaluación de herramienta en instancia** (D-059): EZOffice y GLPI descartadas; **Snipe-IT ratificada** (D-002).

**Decisiones producidas:** D-055 (mapeo de estados), D-056 (documental por fuera, revisa D-022), D-057 (candados → detectivo + muestreo), D-058 (custodio-área = Manager), D-059 (ratificación de herramienta). **Deudas nuevas:** M-018 a M-022. **Resuelta:** M-001 (Legal prefiere papel).

**Resultado / veredicto:** Snipe-IT se queda. Cubre el **core de custodia** (lo validado en B1/B2 y aquí); sus huecos están en la **capa documental, reportes, custodios múltiples y fricción de estados**, todos **rodeables** y ahora mapeados. Ninguna alternativa evaluada en instancia lo supera en el core. El camino es **rediseñar los procesos a las capacidades reales de Snipe-IT** (bloque siguiente).

**Cierre:** veredicto entregado y canónicos actualizados. No se configuró nada definitivo en la instancia (solo pruebas con activos desechables, revertidas).

---

## B3+B4 — Rediseño integral de asignación y devolución sobre capacidades reales de Snipe-IT

**Por qué integral (B3 y B4 juntos):** asignación y devolución **comparten los mismos huecos core** (estado de tránsito, patrón documental, candados por proceso, fricción del estado "asignado"). Diseñarlos por separado arriesga resolver el mismo problema de formas incompatibles y poner el proyecto en riesgo si B4 no funciona tras invertir en B3. Se diseñan juntos para que ambos queden bien y coherentes. **Reemplaza a los antiguos B3 (Flujo de asignación) y B4 (Flujo de devolución)**, replanteados a la luz de lo aprendido en B2.7.

**Alcance:** Rediseñar, ya conociendo a fondo Snipe-IT, los procesos de SPECS §7 (asignación) y §8 (devolución) a lo que la herramienta **sí** puede hacer, resolviendo del mejor modo posible los huecos core:
- **Estados**: implementar el mapeo de D-055 (En tránsito único, meta-estado Deployed, aging por custodio) y decidir la mejor convención para el hueco del estado "asignado" que se atora (M-018).
- **Asignación**: dos movimientos (D-007/D-012), custodia de tránsito, aceptación/declinación (por proceso, ya que el candado no es nativo), pase de salida (D-020).
- **Devolución**: check-in por activo, destinos, rama daño/pérdida, fin de arrendamiento con sus tres desenlaces y custodio de espera (D-029/D-030/D-033), reubicación cliente-cliente (D-018), cambio de modalidad como evento (D-038).
- **Manejo documental** (D-056): diseñar el patrón papel+escaneo+adjunto para los artefactos (responsiva individual, resguardo de área, acuse de devolución, entrega de obsoletos a almacén, pase de salida), incluyendo la decisión multi-activo (folio vs. duplicado, M-019). Diseñar los artefactos nuevos (carta de resguardo de área, acuse de devolución, acuse de instalación de cliente — este último se diseña pero su modelo de custodio-cliente es Fase 2).
- **Control detectivo** (D-057): diseñar los reportes que cazan incumplimientos (sin responsiva, sin evidencia de borrado, sin folio, pendientes de devolución) para configurar en B7.
- **Custodio-área** (D-058): check-out al Manager; convención para distinguir variante de documento.

**Depende de:** B1, B2, B2.7. **Ya NO bloqueado por Legal** (M-001 resuelto: papel).
**Decisiones abiertas a consensuar al inicio** (antes de configurar): (1) convención para el estado "asignado" (M-018); (2) patrón multi-activo documental (M-019); (3) mecánica de los dos movimientos y de la declinación por proceso; (4) diseño de los artefactos documentales; (5) lista de reportes detectivos. Recordar invariantes: registro consecuencia del trabajo (P2), un solo lugar por cosa (P5), documento por evento con folio inmutable (D-010/D-015), sin PoC (D-026), flujos antes que carga (D-027).
**Entrega a B5/B5.5/B7:** asignación y devolución diseñadas y validadas end-to-end; artefactos definidos; reportes detectivos especificados.
**Cierre cuando:** se puede asignar Y devolver un equipo de punta a punta, con su documento y su rastro, usando solo lo que Snipe-IT sí hace — probado con activos de prueba.

---

## B5 — Carga masiva y reconciliación física

**Alcance:** Limpiar y reconciliar los Excel actuales (no confiables). Cargar usuarios (primero). Cargar los ~2000 activos vía **import CSV** con su custodio actual, empresa propietaria, ubicación, y datos de arrendamiento (modalidad, contrato, vencimiento). **Reconciliación física** de arranque: confirmar equipo por equipo quién lo tiene realmente. El importador CSV hace checkout a personas/ubicaciones; para no-personas, checkout masivo.

**Depende de:** B1 (universo construido), B3+B4 (flujos validados sobre el modelo). D-027: carga después de flujos.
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

**Depende de:** B3+B4 (flujos operando).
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

*BLOCKS.md v1.3 — Actualizado al cierre de B2.7 (auditoría y evaluación de herramienta; B3+B4 fusionados en rediseño integral). Se actualiza al cerrar cada bloque.*
