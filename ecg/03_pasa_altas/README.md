# Etapa 3 · Filtro pasa-altas de 0,05 Hz

Filtro pasa-altas RC (C = 1 µF, R = 3,3 MΩ, `fc ≈ 0,05 Hz`) con un TL074.

**Por qué va antes de amplificar:** aunque la recomendación habitual es amplificar primero, la señal ya llegaba con tanto offset que amplificarla saturaba la etapa siguiente. Colocar este filtro primero eliminó el offset y evitó la saturación.

- **Integrado:** TL074 (con condensadores de desacople de 0,1 µF en la alimentación).

## Esquemático
![Esquemático](esquematico.svg)

## PCB
| Vista 3D | Pistas de cobre |
|---|---|
| ![PCB 3D](pcb_3d.png) | ![PCB cobre](pcb_cobre.png) |

[⬅ Volver al ECG](../README.md)
