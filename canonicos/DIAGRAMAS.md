# DIAGRAMAS.md — Diagramas de flujo de negocio

**Versión:** 1.0
**Proyecto:** Gestión de Activos de TI (Infraestructura) sobre Snipe-IT
**Cierre de:** B0-Diseño
**Complementa:** SPECS.md (secciones 7, 8, 9)

> Canónico visual complementario (metodología §4.1, punto 8). Los diagramas están en
> **Mermaid** para que se versionen como texto, se rendericen en GitHub / visores markdown,
> y el próximo chat pueda leerlos y actualizarlos. Son **diagramas de negocio** (el qué y el
> porqué), no de implementación técnica. Ante conflicto, SPECS.md manda; estos diagramas
> son una vista, no la fuente normativa.

---

## 1. Proceso de Asignación

Corresponde a SPECS §7. Flujo desde la solicitud hasta la asignación al custodio final, con la custodia de tránsito del técnico (D-007) y el pase de salida transversal (D-020).

```mermaid
flowchart TD
    A[Solicitud de equipo en Jira HPD<br/>nuevo, prestamo o renovacion] --> B{Aprobacion<br/>director del area}
    B -->|No| FIN1([Fin: no procede])
    B -->|Si| C[Abrir CACEN de salida<br/>proceso Compras/Activos]
    C --> D[Compras/Activos valida CACEN<br/>y entrega al tecnico]
    D --> E[Check-out al tecnico<br/>Estado: pendiente de asignar<br/>custodia de transito]
    E --> F[Vigilar aging de transito]
    E --> G[Tecnico prepara/configura equipo]
    G --> H[Transicion tecnico a custodio final<br/>check-in tecnico + check-out custodio<br/>Estado: asignado]
    H --> I{Tipo de custodio}
    I --> J[Empleado<br/>uso personal]
    I --> K[Cliente<br/>institucion + sitio]
    I --> L[Espacio de trabajo]
    I --> M[Area]
    J --> N[Responsiva individual<br/>con resp. patrimonial]
    K --> O[Acuse de instalacion<br/>firma contacto cliente]
    L --> P[Carta de resguardo de area<br/>sin resp. patrimonial]
    M --> P
    N --> Q{Custodio acepta?}
    O --> Q
    P --> Q
    Q -->|Declina con motivo| E
    Q -->|Acepta y firma| R{Equipo no-laptop<br/>sale de Torre Esmeralda II?}
    R -->|Si| S[Pase de salida<br/>firma Director Infraestructura<br/>se resguarda]
    R -->|No| T[Inventario actualizado<br/>consecuencia del movimiento]
    S --> T
    T --> FIN2([Fin])

    NOTA[Documento por evento con folio<br/>puede amparar varios activos<br/>inmutable: no se modifica despues]
    N -.- NOTA
    O -.- NOTA
    P -.- NOTA
```

**Notas de lectura:**

- La **salida de almacen** (check-out al tecnico) y la **asignacion final** (transicion al custodio) son dos movimientos separados (D-007). El estado intermedio "pendiente de asignar" habilita el reporte de aging.
- El check-out al tecnico lo hace **Compras/Activos en la entrega** (Modelo B, D-012).
- El documento (responsiva / acuse / resguardo) es **por evento, con folio, inmutable** (D-010, D-015).
- El **pase de salida** solo aplica a no-laptop que sale de Torre Esmeralda II (D-020); no a equipo en datacenter externo.
- La **conciliacion con Oracle es mensual**, fuera de este flujo (D-005); por eso no aparece como paso.

---

## 2. Proceso de Devolución

Corresponde a SPECS §8. El **motivo** (por que regresa) y el **destino** (a donde va) son dimensiones independientes (D-014). El borrado seguro es transversal en la recepcion (D-021).

```mermaid
flowchart TD
    M1[Baja de empleado] --> R
    M2[Ya no se requiere<br/>empleado/cliente] --> R
    M3[Baja de servicio<br/>cliente cancela] --> R
    M4[Renovacion] --> R
    M5[Daño / perdida] --> RAMA[Rama especial: dano/perdida]
    R[TI recibe: check-in por cada activo devuelto<br/>Acuse de devolucion folio propio<br/>ampara solo lo devuelto<br/>responsiva original intacta]
    R --> BS{Categoria<br/>requiere borrado?}
    BS -->|Si| BS1[Borrado seguro obligatorio<br/>condicion para cerrar check-in<br/>registrar resultado + evidencia adjunta]
    BS -->|No, ej. monitor| DEST{Cual es el destino?}
    BS1 --> DEST
    DEST --> D1[Almacen conservar<br/>Estado: en almacen]
    DEST --> D2[Almacen baja<br/>obsolescencia/dano]
    DEST --> D3[Reparacion]
    DEST --> D4[Fin de arrendamiento]
    D2 --> CAND[Candado: hoja de baja<br/>firma Director Infraestructura<br/>obligatoria]
    CAND --> D2F[Estado: dado de baja]
    D3 --> D3E[Estado: en reparacion<br/>sistema recuerda origen<br/>puede salir sin borrado: excepcion]
    D3E --> D3R[Regresa reparado<br/>a su origen o a almacen<br/>borrado diferido si aplica]
    D1 --> PASE{No-laptop sale<br/>de Torre Esmeralda II?}
    D2F --> PASE
    PASE -->|Si| PASE1[Pase de salida<br/>firma Director]
    PASE -->|No| INV[Inventario actualizado<br/>consecuencia del check-in]
    PASE1 --> INV
    INV --> FIN([Fin])
```

**Rama especial de daño/pérdida** (SPECS §8.6, D-019):

```mermaid
flowchart TD
    A[Dano o perdida] --> B[Dictamen tecnico de causa<br/>mal uso / falla natural / perdida]
    B --> C{Imputable al custodio?}
    C -->|Si| D[Aplica la responsiva<br/>reparacion o reposicion]
    C -->|No| E[Sin responsabilidad del custodio]
    D --> F{Equipo perdido?}
    E --> F
    F -->|Si| G[Estado: extraviado<br/>no vuelve a almacen<br/>coordinar reposicion/cobro]
    F -->|No, danado recuperable| H[Sigue flujo normal de devolucion]
    NOTA[Reparto de dictamen y resolucion<br/>PENDIENTE de ratificar con areas<br/>ver D-019 y MAINTENANCE]
    B -.- NOTA
```

**Notas de lectura:**

- El **acuse de devolucion** ampara solo lo devuelto; la responsiva original queda intacta (D-015). Resuelve devoluciones parciales.
- El **borrado seguro** se dispara por categoria (D-008), no por destino; es condicion para cerrar el check-in, con evidencia adjunta obligatoria (D-021). Excepcion: equipo que va a reparacion puede salir sin borrado.
- El **candado de baja** (hoja firmada por Director) solo aplica a baja por obsolescencia/dano (D-016), no a devolucion a arrendadora.

---

## 3. Fin de arrendamiento

Corresponde a SPECS §8.7. Tres desenlaces al vencer un contrato (D-033). Todos preceden de check-in y borrado seguro si la categoria lo requiere.

```mermaid
flowchart TD
    A[Vence contrato de arrendamiento] --> B[Check-in del equipo<br/>+ borrado seguro si categoria lo requiere]
    B --> C{Desenlace}
    C --> D[a. Devolucion a arrendadora]
    C --> E[b. Compra por empleado / tercero]
    C --> F[c. Adquisicion por la empresa]

    D --> D1{Donde esta el equipo?}
    D1 -->|Torre Esmeralda II / almacen| D2[Check-out al ALMACEN<br/>custodio de espera<br/>Estado: pendiente devolucion arrendadora]
    D1 -->|Datacenter externo| D3[Custodio de espera:<br/>area de infraestructura responsable<br/>Estado: pendiente devolucion arrendadora]
    D2 --> D4[Salida hacia arrendadora<br/>con pase de salida]
    D3 --> D5[Salida directa del datacenter<br/>SIN pase de Torre Esmeralda II]
    D4 --> D6[Estado: devuelto a arrendadora]
    D5 --> D6
    D2 -.->|Equipo no aparece| DNO[Registrar no devolucion / faltante<br/>visible para busqueda<br/>antes de pagar a arrendadora]

    E --> E1[Borrado seguro si aplica por categoria<br/>Estado: vendido al custodio<br/>activo archivado<br/>historial de contrato conservado]

    F --> F1[Cambio de modalidad arrendamiento a compra<br/>registrado como EVENTO con fecha/responsable/motivo<br/>contrato vigente vaciado<br/>historial de contrato conservado<br/>activo NO sale del parque]
```

**Notas de lectura:**

- **Nunca hay hueco de custodio** durante la espera de devolucion: es el almacen (equipo en edificio, D-029) o el area responsable (datacenter externo, D-030).
- El estado "pendiente de devolucion a arrendadora" habilita el **reporte de lo que esta por devolver** — lo que hoy obliga a "correr a investigar".
- La devolucion a arrendadora **no requiere hoja del Director** (es lo normal, no una baja por obsolescencia).
- La **adquisicion por la empresa** no saca el activo del parque; cambia la modalidad, registrada como evento (D-038), conservando el historial de contrato.
- El alcance de TI en venta/compra se limita a **registrar la transicion** (D-034); el proceso administrativo es de Compras/Activos.

---

## 4. Reubicación directa entre clientes

Corresponde a SPECS §8.5 (D-018). Traslado cliente A a cliente B sin pasar por almacen.

```mermaid
flowchart LR
    A[Equipo con cliente A] --> B[Check-in del cliente A]
    B --> C[Borrado seguro con evidencia<br/>si categoria lo requiere]
    C --> D[Check-out al cliente B]
    D --> E[Acuse de instalacion<br/>firma contacto de B]
    E --> F[Registrado: los eventos<br/>quedan en orden<br/>aunque no toque almacen]
```

---

*DIAGRAMAS.md v1.0 — Cierre de B0-Diseño. Vista complementaria a SPECS.md. Ante conflicto, SPECS manda.*
