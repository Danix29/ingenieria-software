# Software Engineering — UAH (`ingenieria-software`)

**Requirements engineering, UML modeling & tested Java OOP** (*Ingeniería del Software · Universidad de Alcalá, GII · 2025–26*) — covering an **IEEE 830 SRS + 7 Draw.io UML models** for a national network of mechanic workshops (`PECL1`) and a **Maven + JUnit 5 digital agenda** (`PECL2`, **35/35 tests passing in CI**).

[![CI](https://github.com/Danix29/ingenieria-software/actions/workflows/ci.yml/badge.svg)](https://github.com/Danix29/ingenieria-software/actions/workflows/ci.yml)
![Java 21](https://img.shields.io/badge/Java-21-312E81?style=flat-square&logo=openjdk&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-Surefire_3.2.5-C71A36?style=flat-square&logo=apachemaven&logoColor=white)
![JUnit 5](https://img.shields.io/badge/JUnit_5-35%2F35_passing-166534?style=flat-square)
![UML](https://img.shields.io/badge/UML-7_Draw.io_models-D97706?style=flat-square)
[![License: MIT](https://img.shields.io/badge/License-MIT-334155?style=flat-square)](LICENSE)

---

## Architecture overview (PECL1 deployment & PECL2 hierarchy)

Visualized directly from the 7 source `.drawio` diagrams in `pecl1-talleres-mecanicos/` and the 9 Java source classes in `pecl2-agenda-digital/AgendaDigital/`:

![PECL1 Deployment Topology and PECL2 AgendaDigital Class Hierarchy](docs/assets/uml-architecture-overview.png)

---

## PECL2 — Real Maven + JUnit 5 execution (`35/35` passing)

![Real Maven Surefire output and Main.java execution](docs/assets/junit-execution.png)

### Test suite breakdown (verified in GitHub Actions CI)

| Test Class | Tests Executed | Failures | Errors | Elapsed | Focus |
|---|--:|--:|--:|--:|---|
| [`ContactoTest.java`](pecl2-agenda-digital/AgendaDigital/src/test/java/es/uah/agenda/modelo/ContactoTest.java) | 10 | 0 | 0 | 0.111 s | Valid creation, parameterized invalid emails (4) & phones (3), null/blank names, email-based `equals`/`hashCode` |
| [`CitaTest.java`](pecl2-agenda-digital/AgendaDigital/src/test/java/es/uah/agenda/modelo/CitaTest.java) | 8 | 0 | 0 | 0.022 s | Time overlap detection (`tieneConflictoCon`), participants list, `Comparable` ordering |
| [`TareaSeguimientoTest.java`](pecl2-agenda-digital/AgendaDigital/src/test/java/es/uah/agenda/modelo/TareaSeguimientoTest.java) | 6 | 0 | 0 | 0.033 s | Deadlines, overdue status (`estaVencida`), responsible contact assignment |
| [`TareaTest.java`](pecl2-agenda-digital/AgendaDigital/src/test/java/es/uah/agenda/modelo/TareaTest.java) | 5 | 0 | 0 | 0.011 s | Priority/state transitions, `completar()`, `Comparable` ordering |
| [`ContactoProfesionalTest.java`](pecl2-agenda-digital/AgendaDigital/src/test/java/es/uah/agenda/modelo/ContactoProfesionalTest.java) | 3 | 0 | 0 | 0.005 s | Subclass fields (`empresa`, `cargo`) & inherited validation |
| [`CitaTrabajoTest.java`](pecl2-agenda-digital/AgendaDigital/src/test/java/es/uah/agenda/modelo/CitaTrabajoTest.java) | 3 | 0 | 0 | 0.010 s | Agenda topics management & estimated duration |
| **Total** | **35** | **0** | **0** | **~0.19 s** | **`BUILD SUCCESS`** |

---

## PECL1 — *Talleres Mecánicos* UML suite (7 `.drawio` diagrams)

National chain of 11 automotive workshops coordinated by a Madrid central HQ (`10.0.0.1`) with nightly backup replication (30-day retention) and per-workshop LAN servers (`192.168.1.1`).

| Artifact | Scope & Real Content |
|---|---|
| [`DiagramaCasosDeUso.drawio`](pecl1-talleres-mecanicos/DiagramasDraw.io/DiagramaCasosDeUso.drawio) | 4 actors (`Comercial`, `Mecánico`, `Cajero`, `Gestor`), `«include»`/`«extend»` flows (customer history, quotes, repair sign-off, billing, productivity) |
| [`DiagramaClase.drawio`](pecl1-talleres-mecanicos/DiagramasDraw.io/DiagramaClase.drawio) | Complete domain model (`Oficina Central`, `Taller`, `Servidor`, `Gestor`, `Mecánico`, `Presupuesto`, `Historial`, `Factura`, `FichaProductividad`) |
| [`DiagramaDespliegue.drawio`](pecl1-talleres-mecanicos/DiagramasDraw.io/DiagramaDespliegue.drawio) | Central HQ (`10.0.0.1`) + 11 workshop nodes (`192.168.1.1`), role workstations, Java server & Oracle/PostgreSQL/MySQL tiers |
| [`DiagramaSecuenciaCajero.drawio`](pecl1-talleres-mecanicos/DiagramasDraw.io/DiagramaSecuenciaCajero.drawio) | Billing workflow with `[Estado == PENDIENTE]` / `alt` guard & invoice generation |
| [`DiagramaSecuenciaComercial.drawio`](pecl1-talleres-mecanicos/DiagramasDraw.io/DiagramaSecuenciaComercial.drawio) | Customer lookup & history creation (`alt [Cliente no existe]`) |
| [`DiagramaSecuenciaGestor.drawio`](pecl1-talleres-mecanicos/DiagramasDraw.io/DiagramaSecuenciaGestor.drawio) | Annual employee productivity calculation (`alt [Ficha existe / no existe]`) |
| [`DiagramaSecuenciaMecanico.drawio`](pecl1-talleres-mecanicos/DiagramasDraw.io/DiagramaSecuenciaMecanico.drawio) | Repair completion, status update & cashier notification |

### Representative sequence flow (`DiagramaSecuenciaCajero.drawio`)

```mermaid
sequenceDiagram
    actor Cajero
    participant V as VistaCobro
    participant C as ControladorCobro
    participant P as Presupuesto
    participant H as Historial
    participant F as Factura
    Cajero->>V: cobrarPresupuesto(idPresupuesto)
    V->>C: solicitarCobro(idPresupuesto)
    C->>P: buscarPorId(idPresupuesto)
    alt Estado == PENDIENTE
        C->>P: setEstado(COBRADO)
        C->>H: actualizarEstado(idHistorial, COBRADO)
        C->>F: generarFactura(presupuesto)
        C-->>V: mostrarFactura(factura)
    else Estado != PENDIENTE
        C-->>V: mostrarError("Presupuesto no pendiente")
    end
```

---

## Build & run (PECL2)

```bash
# Run all 35 JUnit 5 tests with Maven (JDK 21)
mvn -B -f pecl2-agenda-digital/AgendaDigital/pom.xml test

# Run the sample main program
java -cp pecl2-agenda-digital/AgendaDigital/target/classes es.uah.agenda.Main
```

---

## Project structure

```text
ingenieria-software/
├── .github/workflows/ci.yml                  # Temurin JDK 21 + Maven CI
├── docs/assets/                              # Architectural & Surefire visuals
├── pecl1-talleres-mecanicos/
│   ├── RodríguezPaisDelNogal-2-43.pdf        # IEEE 830 SRS & design report
│   └── DiagramasDraw.io/                     # 7 editable UML source diagrams
└── pecl2-agenda-digital/
    ├── PaisDelNogalRodriguez-2-38.pdf        # Testing & cyclomatic complexity report
    └── AgendaDigital/
        ├── pom.xml                           # Java 21 · JUnit 5.10.2 · Surefire 3.2.5
        └── src/
            ├── main/java/es/uah/agenda/      # Main, ValidadorEmail & 8 model classes
            └── test/java/es/uah/agenda/      # 6 JUnit 5 test suites (35 executions)
```

---

<sub>Ingeniería del Software · Grado en Ingeniería Informática · Universidad de Alcalá (2025–26) · [MIT License](LICENSE)</sub>
