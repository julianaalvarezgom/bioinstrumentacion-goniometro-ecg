# Etapa 5 · Filtro rechaza-banda de 60 Hz

Para eliminar el ruido de red que aún quedaba, se implementó un rechaza-banda de 60 Hz combinando un **filtro de banda angosta** (TL074) con un **restador**: a la señal original se le resta la banda estrecha de 60 Hz. Un potenciómetro trimmer (RV1) permite ajustar la frecuencia de rechazo.

- **Componentes principales:** resistencias de 82 kΩ, condensadores de 1 µF, trimmer, TL074.

## Esquemático
![Esquemático](esquematico.svg)

## PCB
| Vista 3D | Pistas de cobre |
|---|---|
| ![PCB 3D](pcb_3d.png) | ![PCB cobre](pcb_cobre.png) |

[⬅ Volver al ECG](../README.md)
