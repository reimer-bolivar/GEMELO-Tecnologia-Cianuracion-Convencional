# Capítulo 01 — Recepción y alimentación

Proyecto doctoral conceptual | CC-MASTER-001 | R00 | 10-12-2026 | 500 t/d de sólidos secos (referencia heredada). No apto para construcción.

## Función y fundamento
Recepción segregada por dominio mineralógico y alimentación estable.

## Interfaces
ROM → mineral dosificado. Los retornos son ramales sujetos a validación, no etapas en serie.

## Investigación y criterios de selección
Variabilidad de ley, humedad, granulometría y efecto pepita. Comparar dominios con replicación, control de sesgos, incertidumbre y reconciliación de inventarios. No extrapolar parámetros de otros minerales.

## Instrumentación y automatización
Pesaje, nivel y seguimiento de lote. La ingeniería habilitada define rangos, alarmas, interbloqueos y pruebas de aceptación.

## Mantenimiento y seguridad
Tránsito, polvo, atrapamiento. Exigir inspección, aislamiento de energía, gestión de riesgos y procedimientos autorizados. No se fijan recetas químicas, consignas ni secuencias de operación.

## CC-E01 — Recepción y alimentación

| TAG | Activo | Origen | Ficha requerida |
|---|---|---|---|
| CC-E01-01 | Patio ROM | T09-E01-01 | FT-CC-E01-01 |
| CC-E01-02 | tolva | T09-E01-02 | FT-CC-E01-02 |
| CC-E01-03 | alimentador | T09-E01-03 | FT-CC-E01-03 |
| CC-E01-04 | báscula | T09-E01-04 | FT-CC-E01-04 |

## Fichas técnicas requeridas
Solicitar al fabricante modelo, capacidad, materiales, potencia, dimensiones, conexiones, protecciones, manual IOM, repuestos, planos GA y FAT/SAT. Cada TAG es posición documental, no cantidad instalada.

## CC-E01 — Recepción y alimentación

- `INF-CC-E01-01` — Layout funcional: Recepción y alimentación
- `INF-CC-E01-02` — Diagrama de interfaces: Recepción y alimentación
- `INF-CC-E01-03` — Inventario y ubicación de activos: Recepción y alimentación
- `INF-CC-E01-04` — Control y seguridad: Recepción y alimentación
- `INF-CC-E01-05` — Balance y puntos de muestreo: Recepción y alimentación
- `INF-A-CC-E01-01` — Infografía técnica de Patio ROM
- `INF-A-CC-E01-02` — Infografía técnica de tolva
- `INF-A-CC-E01-03` — Infografía técnica de alimentador
- `INF-A-CC-E01-04` — Infografía técnica de báscula

## CC-E01 — Recepción y alimentación

- `PL-CC-E01-BFD` — Diagrama de bloques: Recepción y alimentación
- `PL-CC-E01-PFD` — Flujo y corrientes: Recepción y alimentación
- `PL-CC-E01-LAY` — Arreglo general: Recepción y alimentación
- `PL-CC-E01-PID` — Tuberías e instrumentación (si aplica): Recepción y alimentación
- `PL-CC-E01-MEC` — Montaje mecánico: Recepción y alimentación
- `PL-CC-E01-CIV` — Implantación civil: Recepción y alimentación
- `PL-CC-E01-ELE` — Distribución eléctrica: Recepción y alimentación
- `PL-CC-E01-ICA` — Arquitectura de control: Recepción y alimentación
- `PL-CC-E01-HSE` — Seguridad y evacuación: Recepción y alimentación
- `PL-CC-E01-01-GA` — Patio ROM: Arreglo general
- `PL-CC-E01-01-INT` — Patio ROM: Interfaces y envolvente
- `PL-CC-E01-02-GA` — tolva: Arreglo general
- `PL-CC-E01-02-INT` — tolva: Interfaces y envolvente
- `PL-CC-E01-03-GA` — alimentador: Arreglo general
- `PL-CC-E01-03-INT` — alimentador: Interfaces y envolvente
- `PL-CC-E01-04-GA` — báscula: Arreglo general
- `PL-CC-E01-04-INT` — báscula: Interfaces y envolvente

## CC-E01 — Recepción y alimentación

Frontera: ROM → mineral dosificado.

- `BAL-CC-E01-01` — Masa seca y húmeda. Aplicabilidad por confirmar.
- `BAL-CC-E01-02` — Inventario y flujo de Au/Ag. Aplicabilidad por confirmar.
- `BAL-CC-E01-03` — Agua y recirculaciones. Aplicabilidad por confirmar.
- `BAL-CC-E01-04` — Inventario de acopio y humedad. Aplicabilidad por confirmar.
- `BAL-CC-E01-05` — Homogeneidad de alimentación. Aplicabilidad por confirmar.

## CC-E01 — Recepción y alimentación

- `LAB-CC-E01-01` — ROM por lote: Au/Ag, humedad, granulometría. Método, frecuencia y masa de incremento por validar; registrar lote, hora, matriz y custodia.
- `LAB-CC-E01-02` — Mineral dosificado: Au/Ag y masa. Método, frecuencia y masa de incremento por validar; registrar lote, hora, matriz y custodia.

## Referencias y marco normativo
- [Metso, Gold cyanide leaching process](https://www.metso.com/portfolio/gold-cyanide-leaching-process/): familias de procesos CIP y CIL.
- [Metso, Elution and Goldroom](https://www.metso.com/portfolio/elution-and-goldroom-plant/): integración de recuperación final.
- [Metso, Gold](https://www.metso.com/commodities/gold/): familias de equipos y servicios.
- [International Cyanide Management Code](https://cyanidecode.org/about-the-cyanide-code/the-cyanide-code/): programa voluntario; no sustituye legislación ni permisos.
- [GTMI, GISTM](https://thegtmi.org/gistm-implementation-documents/): gobernanza de relaves.
- Normas candidatas: ISO 9001, ISO 14001, ISO 45001, ISO 55001, ISO/IEC 17025, IEC 61511, IEC 62443; ASME BPVC si se seleccionan recipientes a presión. Verificar edición, aplicabilidad y jurisdicción.
- Bibliografía candidata: Marsden y House, The Chemistry of Gold Extraction; Adams, Gold Ore Processing; Wills y Finch, Wills’ Mineral Processing Technology. Proveedores candidatos del catálogo heredado: Jinpeng, Xinhai, Metso; fichas OEM y manuales pendientes.
