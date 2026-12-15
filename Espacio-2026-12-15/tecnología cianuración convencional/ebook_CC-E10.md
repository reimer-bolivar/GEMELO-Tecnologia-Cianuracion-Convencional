# Capítulo 10 — Electroobtención

Proyecto doctoral conceptual | CC-MASTER-001 | R00 | 10-12-2026 | 500 t/d de sólidos secos (referencia heredada). No apto para construcción.

## Función y fundamento
Recuperación electroquímica de metal desde el eluato en instalación industrial.

## Interfaces
Eluato → producto metálico húmedo y solución residual. Los retornos son ramales sujetos a validación, no etapas en serie.

## Investigación y criterios de selección
Distribución de metal, calidad del producto y consumo energético. Comparar dominios con replicación, control de sesgos, incertidumbre y reconciliación de inventarios. No extrapolar parámetros de otros minerales.

## Instrumentación y automatización
Monitoreo eléctrico, inventario de soluciones y ventilación. La ingeniería habilitada define rangos, alarmas, interbloqueos y pruebas de aceptación.

## Mantenimiento y seguridad
Riesgo eléctrico, ventilación y exposición química. Exigir inspección, aislamiento de energía, gestión de riesgos y procedimientos autorizados. No se fijan recetas químicas, consignas ni secuencias de operación.

## CC-E10 — Electroobtención

| TAG | Activo | Origen | Ficha requerida |
|---|---|---|---|
| CC-E10-01 | Celdas | T18-E02-01 | FT-CC-E10-01 |
| CC-E10-02 | rectificador | T18-E02-02 | FT-CC-E10-02 |
| CC-E10-03 | tanque | T18-E02-03 | FT-CC-E10-03 |
| CC-E10-04 | ventilación | T18-E02-04 | FT-CC-E10-04 |
| CC-E10-05 | filtros | T18-E02-05 | FT-CC-E10-05 |

## Fichas técnicas requeridas
Solicitar al fabricante modelo, capacidad, materiales, potencia, dimensiones, conexiones, protecciones, manual IOM, repuestos, planos GA y FAT/SAT. Cada TAG es posición documental, no cantidad instalada.

## CC-E10 — Electroobtención

- `INF-CC-E10-01` — Layout funcional: Electroobtención
- `INF-CC-E10-02` — Diagrama de interfaces: Electroobtención
- `INF-CC-E10-03` — Inventario y ubicación de activos: Electroobtención
- `INF-CC-E10-04` — Control y seguridad: Electroobtención
- `INF-CC-E10-05` — Balance y puntos de muestreo: Electroobtención
- `INF-A-CC-E10-01` — Infografía técnica de Celdas
- `INF-A-CC-E10-02` — Infografía técnica de rectificador
- `INF-A-CC-E10-03` — Infografía técnica de tanque
- `INF-A-CC-E10-04` — Infografía técnica de ventilación
- `INF-A-CC-E10-05` — Infografía técnica de filtros

## CC-E10 — Electroobtención

- `PL-CC-E10-BFD` — Diagrama de bloques: Electroobtención
- `PL-CC-E10-PFD` — Flujo y corrientes: Electroobtención
- `PL-CC-E10-LAY` — Arreglo general: Electroobtención
- `PL-CC-E10-PID` — Tuberías e instrumentación (si aplica): Electroobtención
- `PL-CC-E10-MEC` — Montaje mecánico: Electroobtención
- `PL-CC-E10-CIV` — Implantación civil: Electroobtención
- `PL-CC-E10-ELE` — Distribución eléctrica: Electroobtención
- `PL-CC-E10-ICA` — Arquitectura de control: Electroobtención
- `PL-CC-E10-HSE` — Seguridad y evacuación: Electroobtención
- `PL-CC-E10-01-GA` — Celdas: Arreglo general
- `PL-CC-E10-01-INT` — Celdas: Interfaces y envolvente
- `PL-CC-E10-02-GA` — rectificador: Arreglo general
- `PL-CC-E10-02-INT` — rectificador: Interfaces y envolvente
- `PL-CC-E10-03-GA` — tanque: Arreglo general
- `PL-CC-E10-03-INT` — tanque: Interfaces y envolvente
- `PL-CC-E10-04-GA` — ventilación: Arreglo general
- `PL-CC-E10-04-INT` — ventilación: Interfaces y envolvente
- `PL-CC-E10-05-GA` — filtros: Arreglo general
- `PL-CC-E10-05-INT` — filtros: Interfaces y envolvente

## CC-E10 — Electroobtención

Frontera: Eluato → producto metálico húmedo y solución residual.

- `BAL-CC-E10-01` — Masa seca y húmeda. Aplicabilidad por confirmar.
- `BAL-CC-E10-02` — Inventario y flujo de Au/Ag. Aplicabilidad por confirmar.
- `BAL-CC-E10-03` — Agua y recirculaciones. Aplicabilidad por confirmar.
- `BAL-CC-E10-04` — Inventario metálico en soluciones. Aplicabilidad por confirmar.
- `BAL-CC-E10-05` — Recuperación de metal y energía específica. Aplicabilidad por confirmar.

## CC-E10 — Electroobtención

- `LAB-CC-E10-01` — Soluciones entrada y salida: Au/Ag. Método, frecuencia y masa de incremento por validar; registrar lote, hora, matriz y custodia.
- `LAB-CC-E10-02` — Producto metálico: Au/Ag, humedad e impurezas. Método, frecuencia y masa de incremento por validar; registrar lote, hora, matriz y custodia.

## Referencias y marco normativo
- [Metso, Gold cyanide leaching process](https://www.metso.com/portfolio/gold-cyanide-leaching-process/): familias de procesos CIP y CIL.
- [Metso, Elution and Goldroom](https://www.metso.com/portfolio/elution-and-goldroom-plant/): integración de recuperación final.
- [Metso, Gold](https://www.metso.com/commodities/gold/): familias de equipos y servicios.
- [International Cyanide Management Code](https://cyanidecode.org/about-the-cyanide-code/the-cyanide-code/): programa voluntario; no sustituye legislación ni permisos.
- [GTMI, GISTM](https://thegtmi.org/gistm-implementation-documents/): gobernanza de relaves.
- Normas candidatas: ISO 9001, ISO 14001, ISO 45001, ISO 55001, ISO/IEC 17025, IEC 61511, IEC 62443; ASME BPVC si se seleccionan recipientes a presión. Verificar edición, aplicabilidad y jurisdicción.
- Bibliografía candidata: Marsden y House, The Chemistry of Gold Extraction; Adams, Gold Ore Processing; Wills y Finch, Wills’ Mineral Processing Technology. Proveedores candidatos del catálogo heredado: Jinpeng, Xinhai, Metso; fichas OEM y manuales pendientes.
