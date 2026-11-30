# Etapa 1 · Latiguillos y selección de derivación

Entrada de la señal. Los latiguillos (cables de paciente) llevan cada electrodo a un **buffer** (LM324), con un condensador de 100 pF y diodos en cada entrada. Las tres señales buffereadas llegan a un **multiplexor analógico CD4052B**, que permite elegir una de las tres derivaciones para las que se diseñó el equipo; la selección se hace con un interruptor DIP (SW1) y resistencias de 10 kΩ.

- **Entradas:** 3 electrodos (LL, LA, RA).
- **Salidas:** las dos señales (V1, V2) de la derivación elegida, que pasan a la etapa 2.
- **Integrados:** LM324, CD4052B.

## Esquemático
![Esquemático](esquematico.svg)

## PCB
| Vista 3D | Pistas de cobre |
|---|---|
| ![PCB 3D](pcb_3d.png) | ![PCB cobre](pcb_cobre.png) |

[⬅ Volver al ECG](../README.md)
