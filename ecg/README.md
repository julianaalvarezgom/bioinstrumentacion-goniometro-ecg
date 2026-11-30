# Electrocardiógrafo de 3 derivaciones

Cadena analógica de adquisición de ECG, diseñada y simulada por etapas. Cada etapa tiene su propia carpeta con la descripción, el esquemático (KiCad) y el diseño de la PCB.

```mermaid
flowchart LR
    E[Electrodos] --> A[1 · Latiguillos<br/>buffers + mux]
    A --> B[2 · Bioamplificador<br/>+ guarda activa]
    B --> C[3 · Pasa-altas<br/>0,05 Hz]
    C --> D[4 · Ganancia ×10<br/>+ pasa-bajas 40 Hz]
    D --> F[5 · Rechaza-banda<br/>60 Hz]
    F --> G[6 · Inversor ×2]
    G --> S[Salida ECG]
```

## Etapas

| # | Etapa | Función |
|---|---|---|
| 1 | [Latiguillos](01_latiguillos/) | Buffers y selección de una de las 3 derivaciones (CD4052B) |
| 2 | [Bioamplificador y guarda activa](02_bioamplificador_guarda/) | Amplificador de instrumentación (G = 73), guarda activa y tercer electrodo |
| 3 | [Pasa-altas](03_pasa_altas/) | Elimina el offset (0,05 Hz) antes de seguir amplificando |
| 4 | [Amplificación y pasa-bajas](04_amplificacion_pasa_bajas/) | Ganancia ×10 y corte en 40 Hz |
| 5 | [Rechaza-banda](05_rechaza_banda/) | Elimina el ruido de red de 60 Hz |
| 6 | [Inversor](06_inversor/) | Ganancia ×2 y corrección de polaridad |

## Decisiones de diseño

- **Pasa-altas antes de amplificar:** la señal traía tanto offset que amplificarla primero la saturaba.
- **Pasa-bajas en 40 Hz:** allí se concentra el espectro del ECG.
- **Rechaza-banda de 60 Hz:** se agregó al ver que aún había ruido de red tras el filtrado.
- **Inversor final:** la cadena entregaba la señal invertida.

<!-- Cuando tengas la simulación y el video, descomenta y ajusta:
## Simulación (Proteus)
Archivo: [simulacion_proteus/](simulacion_proteus/)

## Video de funcionamiento
[Ver video](ENLACE_O_ARCHIVO)
-->

[⬅ Volver al inicio](../README.md)
