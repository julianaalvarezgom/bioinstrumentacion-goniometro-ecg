# Etapa 4 · Amplificación ×10 y filtro pasa-bajas de 40 Hz

Etapa de amplificación (ganancia total variable, pues se colocaron borneras para ir ajustando, al final se colocaron 330k en la retroalimentación y 39k a tierra, para una ganancia de x9.46) con un LM324, seguida de un **filtro pasa-bajas activo de segundo orden** con frecuencia de corte de ≈ 40 Hz (R = 27 kΩ, C = 100 nF y 220 nF). Se eligió 40 Hz porque ahí se concentra el espectro útil del ECG.

- **Integrado:** LM324.

## Esquemático
![Esquemático](esquematico.svg)

## PCB
| Vista 3D | Pistas de cobre |
|---|---|
| ![PCB 3D](pcb_3d.png) | ![PCB cobre](pcb_cobre.png) |

[⬅ Volver al ECG](../README.md)
