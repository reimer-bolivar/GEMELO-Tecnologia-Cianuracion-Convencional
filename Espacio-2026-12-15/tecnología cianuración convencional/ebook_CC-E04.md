# Capítulo 04 — Acondicionamiento de pulpa

Proyecto doctoral conceptual | CC-MASTER-001 | R00 | 10-12-2026 | 500 t/d de sólidos secos (referencia heredada). No apto para construcción.

## Función y fundamento
Homogeneización de la pulpa y evaluación de compatibilidad de insumos y agua.

## Interfaces
Pulpa clasificada → pulpa acondicionada. Los retornos son ramales sujetos a validación, no etapas en serie.

## Investigación y criterios de selección
Variabilidad de pulpa, compatibilidad de agua y consumo específico. Comparar dominios con replicación, control de sesgos, incertidumbre y reconciliación de inventarios. No extrapolar parámetros de otros minerales.

## Instrumentación y automatización
Monitoreo de condición de pulpa y disponibilidad de equipos. La ingeniería habilitada define rangos, alarmas, interbloqueos y pruebas de aceptación.

## Mantenimiento y seguridad
Exposición química, derrames y energía mecánica. Exigir inspección, aislamiento de energía, gestión de riesgos y procedimientos autorizados. No se fijan recetas químicas, consignas ni secuencias de operación.

## CC-E04 — Acondicionamiento de pulpa

| TAG | Activo | Origen | Ficha requerida |
|---|---|---|---|
| CC-E04-01 | Tanque agitado | T09-E04-01 | FT-CC-E04-01 |
| CC-E04-02 | bombas dosificadoras | T09-E04-02 | FT-CC-E04-02 |
| CC-E04-03 | instrumentos | T09-E04-03 | FT-CC-E04-03 |
| CC-E04-04 | contención | T09-E04-04 | FT-CC-E04-04 |

## Fichas técnicas requeridas
Solicitar al fabricante modelo, capacidad, materiales, potencia, dimensiones, conexiones, protecciones, manual IOM, repuestos, planos GA y FAT/SAT. Cada TAG es posición documental, no cantidad instalada.

## CC-E04 — Acondicionamiento de pulpa

- `INF-CC-E04-01` — Layout funcional: Acondicionamiento de pulpa
- `INF-CC-E04-02` — Diagrama de interfaces: Acondicionamiento de pulpa
- `INF-CC-E04-03` — Inventario y ubicación de activos: Acondicionamiento de pulpa
- `INF-CC-E04-04` — Control y seguridad: Acondicionamiento de pulpa
- `INF-CC-E04-05` — Balance y puntos de muestreo: Acondicionamiento de pulpa
- `INF-A-CC-E04-01` — Infografía técnica de Tanque agitado
- `INF-A-CC-E04-02` — Infografía técnica de bombas dosificadoras
- `INF-A-CC-E04-03` — Infografía técnica de instrumentos
- `INF-A-CC-E04-04` — Infografía técnica de contención

## CC-E04 — Acondicionamiento de pulpa

- `PL-CC-E04-BFD` — Diagrama de bloques: Acondicionamiento de pulpa
- `PL-CC-E04-PFD` — Flujo y corrientes: Acondicionamiento de pulpa
- `PL-CC-E04-LAY` — Arreglo general: Acondicionamiento de pulpa
- `PL-CC-E04-PID` — Tuberías e instrumentación (si aplica): Acondicionamiento de pulpa
- `PL-CC-E04-MEC` — Montaje mecánico: Acondicionamiento de pulpa
- `PL-CC-E04-CIV` — Implantación civil: Acondicionamiento de pulpa
- `PL-CC-E04-ELE` — Distribución eléctrica: Acondicionamiento de pulpa
- `PL-CC-E04-ICA` — Arquitectura de control: Acondicionamiento de pulpa
- `PL-CC-E04-HSE` — Seguridad y evacuación: Acondicionamiento de pulpa
- `PL-CC-E04-01-GA` — Tanque agitado: Arreglo general
- `PL-CC-E04-01-INT` — Tanque agitado: Interfaces y envolvente
- `PL-CC-E04-02-GA` — bombas dosificadoras: Arreglo general
- `PL-CC-E04-02-INT` — bombas dosificadoras: Interfaces y envolvente
- `PL-CC-E04-03-GA` — instrumentos: Arreglo general
- `PL-CC-E04-03-INT` — instrumentos: Interfaces y envolvente
- `PL-CC-E04-04-GA` — contención: Arreglo general
- `PL-CC-E04-04-INT` — contención: Interfaces y envolvente

## CC-E04 — Acondicionamiento de pulpa

Frontera: Pulpa clasificada → pulpa acondicionada.

- `BAL-CC-E04-01` — Masa seca y húmeda. Aplicabilidad por confirmar.
- `BAL-CC-E04-02` — Inventario y flujo de Au/Ag. Aplicabilidad por confirmar.
- `BAL-CC-E04-03` — Agua y recirculaciones. Aplicabilidad por confirmar.
- `BAL-CC-E04-04` — Inventario de insumos. Aplicabilidad por confirmar.
- `BAL-CC-E04-05` — Agua de acondicionamiento. Aplicabilidad por confirmar.

## CC-E04 — Acondicionamiento de pulpa

- `LAB-CC-E04-01` — Pulpa entrada/salida: sólidos y Au/Ag. Método, frecuencia y masa de incremento por validar; registrar lote, hora, matriz y custodia.
- `LAB-CC-E04-02` — Agua de proceso: calidad y compatibilidad. Método, frecuencia y masa de incremento por validar; registrar lote, hora, matriz y custodia.

## Referencias y marco normativo
- [Metso, Gold cyanide leaching process](https://www.metso.com/portfolio/gold-cyanide-leaching-process/): familias de procesos CIP y CIL.
- [Metso, Elution and Goldroom](https://www.metso.com/portfolio/elution-and-goldroom-plant/): integración de recuperación final.
- [Metso, Gold](https://www.metso.com/commodities/gold/): familias de equipos y servicios.
- [International Cyanide Management Code](https://cyanidecode.org/about-the-cyanide-code/the-cyanide-code/): programa voluntario; no sustituye legislación ni permisos.
- [GTMI, GISTM](https://thegtmi.org/gistm-implementation-documents/): gobernanza de relaves.
- Normas candidatas: ISO 9001, ISO 14001, ISO 45001, ISO 55001, ISO/IEC 17025, IEC 61511, IEC 62443; ASME BPVC si se seleccionan recipientes a presión. Verificar edición, aplicabilidad y jurisdicción.
- Bibliografía candidata: Marsden y House, The Chemistry of Gold Extraction; Adams, Gold Ore Processing; Wills y Finch, Wills’ Mineral Processing Technology. Proveedores candidatos del catálogo heredado: Jinpeng, Xinhai, Metso; fichas OEM y manuales pendientes.
