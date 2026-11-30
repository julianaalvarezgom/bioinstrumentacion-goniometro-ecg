# Etapa 2 · Bioamplificador con guarda activa

Amplificador de instrumentación de 3 amplificadores operacionales (LM324) con ganancia

`G = 1 + (2 · 36 kΩ) / 1 kΩ = 73`

Incluye la **guarda activa**, implementada con un TL074, que además realiza el **redireccionamiento del tercer electrodo**. Ambas se usan para reducir el ruido de red (60 Hz) en la entrada.

- **Entrada:** derivación seleccionada en la etapa 1.
- **Salida:** señal ECG amplificada (todavía con offset).
- **Integrados:** LM324 (amplificador de instrumentación), TL074 (guarda activa).

## Esquemático
![Esquemático](esquematico.svg)

## PCB
| Vista 3D | Pistas de cobre |
|---|---|
| ![PCB 3D](pcb_3d.png) | ![PCB cobre](pcb_cobre.png) |

[⬅ Volver al ECG](../README.md)
