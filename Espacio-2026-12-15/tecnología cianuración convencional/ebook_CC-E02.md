# Capítulo 02 — Trituración y cribado

Proyecto doctoral conceptual | CC-MASTER-001 | R00 | 10-12-2026 | 500 t/d de sólidos secos (referencia heredada). No apto para construcción.

## Función y fundamento
Reducción de tamaño y clasificación para limitar variabilidad de la molienda.

## Interfaces
Mineral dosificado → triturado; retorno de criba. Los retornos son ramales sujetos a validación, no etapas en serie.

## Investigación y criterios de selección
Dureza, abrasividad, distribución de tamaños y disponibilidad. Comparar dominios con replicación, control de sesgos, incertidumbre y reconciliación de inventarios. No extrapolar parámetros de otros minerales.

## Instrumentación y automatización
Estado de accionamientos, pesaje y detección de metales. La ingeniería habilitada define rangos, alarmas, interbloqueos y pruebas de aceptación.

## Mantenimiento y seguridad
Proyección de partículas, polvo y partes móviles. Exigir inspección, aislamiento de energía, gestión de riesgos y procedimientos autorizados. No se fijan recetas químicas, consignas ni secuencias de operación.

## CC-E02 — Trituración y cribado

| TAG | Activo | Origen | Ficha requerida |
|---|---|---|---|
| CC-E02-01 | Trituradora primaria | T09-E02-01 | FT-CC-E02-01 |
| CC-E02-02 | trituradora secundaria | T09-E02-02 | FT-CC-E02-02 |
| CC-E02-03 | criba | T09-E02-03 | FT-CC-E02-03 |
| CC-E02-04 | transportador | T09-E02-04 | FT-CC-E02-04 |
| CC-E02-05 | detector de metales | T09-E02-05 | FT-CC-E02-05 |

## Fichas técnicas requeridas
Solicitar al fabricante modelo, capacidad, materiales, potencia, dimensiones, conexiones, protecciones, manual IOM, repuestos, planos GA y FAT/SAT. Cada TAG es posición documental, no cantidad instalada.

## CC-E02 — Trituración y cribado

- `INF-CC-E02-01` — Layout funcional: Trituración y cribado
- `INF-CC-E02-02` — Diagrama de interfaces: Trituración y cribado
- `INF-CC-E02-03` — Inventario y ubicación de activos: Trituración y cribado
- `INF-CC-E02-04` — Control y seguridad: Trituración y cribado
- `INF-CC-E02-05` — Balance y puntos de muestreo: Trituración y cribado
- `INF-A-CC-E02-01` — Infografía técnica de Trituradora primaria
- `INF-A-CC-E02-02` — Infografía técnica de trituradora secundaria
- `INF-A-CC-E02-03` — Infografía técnica de criba
- `INF-A-CC-E02-04` — Infografía técnica de transportador
- `INF-A-CC-E02-05` — Infografía técnica de detector de metales

## CC-E02 — Trituración y cribado

- `PL-CC-E02-BFD` — Diagrama de bloques: Trituración y cribado
- `PL-CC-E02-PFD` — Flujo y corrientes: Trituración y cribado
- `PL-CC-E02-LAY` — Arreglo general: Trituración y cribado
- `PL-CC-E02-PID` — Tuberías e instrumentación (si aplica): Trituración y cribado
- `PL-CC-E02-MEC` — Montaje mecánico: Trituración y cribado
- `PL-CC-E02-CIV` — Implantación civil: Trituración y cribado
- `PL-CC-E02-ELE` — Distribución eléctrica: Trituración y cribado
- `PL-CC-E02-ICA` — Arquitectura de control: Trituración y cribado
- `PL-CC-E02-HSE` — Seguridad y evacuación: Trituración y cribado
- `PL-CC-E02-01-GA` — Trituradora primaria: Arreglo general
- `PL-CC-E02-01-INT` — Trituradora primaria: Interfaces y envolvente
- `PL-CC-E02-02-GA` — trituradora secundaria: Arreglo general
- `PL-CC-E02-02-INT` — trituradora secundaria: Interfaces y envolvente
- `PL-CC-E02-03-GA` — criba: Arreglo general
- `PL-CC-E02-03-INT` — criba: Interfaces y envolvente
- `PL-CC-E02-04-GA` — transportador: Arreglo general
- `PL-CC-E02-04-INT` — transportador: Interfaces y envolvente
- `PL-CC-E02-05-GA` — detector de metales: Arreglo general
- `PL-CC-E02-05-INT` — detector de metales: Interfaces y envolvente

## CC-E02 — Trituración y cribado

Frontera: Mineral dosificado → triturado; retorno de criba.

- `BAL-CC-E02-01` — Masa seca y húmeda. Aplicabilidad por confirmar.
- `BAL-CC-E02-02` — Inventario y flujo de Au/Ag. Aplicabilidad por confirmar.
- `BAL-CC-E02-03` — Agua y recirculaciones. Aplicabilidad por confirmar.
- `BAL-CC-E02-04` — Carga circulante de trituración. Aplicabilidad por confirmar.
- `BAL-CC-E02-05` — Distribución granulométrica y rendimiento. Aplicabilidad por confirmar.

## CC-E02 — Trituración y cribado

- `LAB-CC-E02-01` — Alimentación y producto: granulometría, Au/Ag. Método, frecuencia y masa de incremento por validar; registrar lote, hora, matriz y custodia.
- `LAB-CC-E02-02` — Retorno de criba: masa y granulometría. Método, frecuencia y masa de incremento por validar; registrar lote, hora, matriz y custodia.

## Referencias y marco normativo
- [Metso, Gold cyanide leaching process](https://www.metso.com/portfolio/gold-cyanide-leaching-process/): familias de procesos CIP y CIL.
- [Metso, Elution and Goldroom](https://www.metso.com/portfolio/elution-and-goldroom-plant/): integración de recuperación final.
- [Metso, Gold](https://www.metso.com/commodities/gold/): familias de equipos y servicios.
- [International Cyanide Management Code](https://cyanidecode.org/about-the-cyanide-code/the-cyanide-code/): programa voluntario; no sustituye legislación ni permisos.
- [GTMI, GISTM](https://thegtmi.org/gistm-implementation-documents/): gobernanza de relaves.
- Normas candidatas: ISO 9001, ISO 14001, ISO 45001, ISO 55001, ISO/IEC 17025, IEC 61511, IEC 62443; ASME BPVC si se seleccionan recipientes a presión. Verificar edición, aplicabilidad y jurisdicción.
- Bibliografía candidata: Marsden y House, The Chemistry of Gold Extraction; Adams, Gold Ore Processing; Wills y Finch, Wills’ Mineral Processing Technology. Proveedores candidatos del catálogo heredado: Jinpeng, Xinhai, Metso; fichas OEM y manuales pendientes.
