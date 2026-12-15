# Capítulo 08 — Servicios transversales

Proyecto doctoral conceptual | CC-MASTER-001 | R00 | 10-12-2026 | 500 t/d de sólidos secos (referencia heredada). No apto para construcción.

## Función y fundamento
Soporte transversal de energía, agua, información, laboratorio y seguridad.

## Interfaces
Agua, energía, insumos y datos → servicios a todas las áreas. Los retornos son ramales sujetos a validación, no etapas en serie.

## Investigación y criterios de selección
Disponibilidad, confiabilidad, competencia y trazabilidad metrológica. Comparar dominios con replicación, control de sesgos, incertidumbre y reconciliación de inventarios. No extrapolar parámetros de otros minerales.

## Instrumentación y automatización
PLC/SCADA, medición de energía, calibración y disponibilidad. La ingeniería habilitada define rangos, alarmas, interbloqueos y pruebas de aceptación.

## Mantenimiento y seguridad
Riesgos eléctricos, químicos, ciberseguridad y emergencias. Exigir inspección, aislamiento de energía, gestión de riesgos y procedimientos autorizados. No se fijan recetas químicas, consignas ni secuencias de operación.

## CC-E08 — Servicios transversales

| TAG | Activo | Origen | Ficha requerida |
|---|---|---|---|
| CC-E08-01 | Subestación | T09-E08-01 | FT-CC-E08-01 |
| CC-E08-02 | MCC | T09-E08-02 | FT-CC-E08-02 |
| CC-E08-03 | PLC/SCADA | T09-E08-03 | FT-CC-E08-03 |
| CC-E08-04 | laboratorio | T09-E08-04 | FT-CC-E08-04 |
| CC-E08-05 | taller | T09-E08-05 | FT-CC-E08-05 |
| CC-E08-06 | sistemas de emergencia | T09-E08-06 | FT-CC-E08-06 |
| CC-E08-07 | Sistema de gestión segregada de reactivos | Propuesto | FT-CC-E08-07 |

## Fichas técnicas requeridas
Solicitar al fabricante modelo, capacidad, materiales, potencia, dimensiones, conexiones, protecciones, manual IOM, repuestos, planos GA y FAT/SAT. Cada TAG es posición documental, no cantidad instalada.

## CC-E08 — Servicios transversales

- `INF-CC-E08-01` — Layout funcional: Servicios transversales
- `INF-CC-E08-02` — Diagrama de interfaces: Servicios transversales
- `INF-CC-E08-03` — Inventario y ubicación de activos: Servicios transversales
- `INF-CC-E08-04` — Control y seguridad: Servicios transversales
- `INF-CC-E08-05` — Balance y puntos de muestreo: Servicios transversales
- `INF-A-CC-E08-01` — Infografía técnica de Subestación
- `INF-A-CC-E08-02` — Infografía técnica de MCC
- `INF-A-CC-E08-03` — Infografía técnica de PLC/SCADA
- `INF-A-CC-E08-04` — Infografía técnica de laboratorio
- `INF-A-CC-E08-05` — Infografía técnica de taller
- `INF-A-CC-E08-06` — Infografía técnica de sistemas de emergencia
- `INF-A-CC-E08-07` — Infografía técnica de Sistema de gestión segregada de reactivos

## CC-E08 — Servicios transversales

- `PL-CC-E08-BFD` — Diagrama de bloques: Servicios transversales
- `PL-CC-E08-PFD` — Flujo y corrientes: Servicios transversales
- `PL-CC-E08-LAY` — Arreglo general: Servicios transversales
- `PL-CC-E08-PID` — Tuberías e instrumentación (si aplica): Servicios transversales
- `PL-CC-E08-MEC` — Montaje mecánico: Servicios transversales
- `PL-CC-E08-CIV` — Implantación civil: Servicios transversales
- `PL-CC-E08-ELE` — Distribución eléctrica: Servicios transversales
- `PL-CC-E08-ICA` — Arquitectura de control: Servicios transversales
- `PL-CC-E08-HSE` — Seguridad y evacuación: Servicios transversales
- `PL-CC-E08-01-GA` — Subestación: Arreglo general
- `PL-CC-E08-01-INT` — Subestación: Interfaces y envolvente
- `PL-CC-E08-02-GA` — MCC: Arreglo general
- `PL-CC-E08-02-INT` — MCC: Interfaces y envolvente
- `PL-CC-E08-03-GA` — PLC/SCADA: Arreglo general
- `PL-CC-E08-03-INT` — PLC/SCADA: Interfaces y envolvente
- `PL-CC-E08-04-GA` — laboratorio: Arreglo general
- `PL-CC-E08-04-INT` — laboratorio: Interfaces y envolvente
- `PL-CC-E08-05-GA` — taller: Arreglo general
- `PL-CC-E08-05-INT` — taller: Interfaces y envolvente
- `PL-CC-E08-06-GA` — sistemas de emergencia: Arreglo general
- `PL-CC-E08-06-INT` — sistemas de emergencia: Interfaces y envolvente
- `PL-CC-E08-07-GA` — Sistema de gestión segregada de reactivos: Arreglo general
- `PL-CC-E08-07-INT` — Sistema de gestión segregada de reactivos: Interfaces y envolvente

## CC-E08 — Servicios transversales

Frontera: Agua, energía, insumos y datos → servicios a todas las áreas.

- `BAL-CC-E08-01` — Masa seca y húmeda. Aplicabilidad por confirmar.
- `BAL-CC-E08-02` — Inventario y flujo de Au/Ag. Aplicabilidad por confirmar.
- `BAL-CC-E08-03` — Agua y recirculaciones. Aplicabilidad por confirmar.
- `BAL-CC-E08-04` — Consumo y distribución de servicios. Aplicabilidad por confirmar.
- `BAL-CC-E08-05` — Disponibilidad e inventarios auxiliares. Aplicabilidad por confirmar.

## CC-E08 — Servicios transversales

- `LAB-CC-E08-01` — Agua de servicio: calidad según uso. Método, frecuencia y masa de incremento por validar; registrar lote, hora, matriz y custodia.
- `LAB-CC-E08-02` — QA/QC: blancos, duplicados y materiales certificados. Método, frecuencia y masa de incremento por validar; registrar lote, hora, matriz y custodia.
- `LAB-CC-E08-03` — Verificación metrológica de instrumentos. Método, frecuencia y masa de incremento por validar; registrar lote, hora, matriz y custodia.

## Referencias y marco normativo
- [Metso, Gold cyanide leaching process](https://www.metso.com/portfolio/gold-cyanide-leaching-process/): familias de procesos CIP y CIL.
- [Metso, Elution and Goldroom](https://www.metso.com/portfolio/elution-and-goldroom-plant/): integración de recuperación final.
- [Metso, Gold](https://www.metso.com/commodities/gold/): familias de equipos y servicios.
- [International Cyanide Management Code](https://cyanidecode.org/about-the-cyanide-code/the-cyanide-code/): programa voluntario; no sustituye legislación ni permisos.
- [GTMI, GISTM](https://thegtmi.org/gistm-implementation-documents/): gobernanza de relaves.
- Normas candidatas: ISO 9001, ISO 14001, ISO 45001, ISO 55001, ISO/IEC 17025, IEC 61511, IEC 62443; ASME BPVC si se seleccionan recipientes a presión. Verificar edición, aplicabilidad y jurisdicción.
- Bibliografía candidata: Marsden y House, The Chemistry of Gold Extraction; Adams, Gold Ore Processing; Wills y Finch, Wills’ Mineral Processing Technology. Proveedores candidatos del catálogo heredado: Jinpeng, Xinhai, Metso; fichas OEM y manuales pendientes.
