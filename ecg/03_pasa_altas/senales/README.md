# Acondicionamiento y filtrado de señales

Circuitos de adquisición y filtrado de señal, con las placas fabricadas, su diseño en KiCad, la simulación en Proteus y los videos de las pruebas en el osciloscopio.

> Las partes entre `[corchetes]` son datos que solo tú sabes. Complétalas o bórralas antes de subir.

## Simulación

Esquemático en Proteus (ISIS): [proyecto_final_bio.pdsprj](simulacion/proyecto_final_bio.pdsprj). Se abre con Proteus 8 o superior. `[Describe las etapas: amplificación, filtro de 40 Hz, rechaza banda de 60 Hz, etc.]`

## Diseño de las placas (KiCad)

Placa con TL072, un integrado de 14 pines y un diodo 1N4148:

![PCB TL072, 2D](imagenes/pcb_tl072_2d.jpg)
![PCB TL072, 3D](imagenes/pcb_tl072_3d.jpg)

## Placas fabricadas

| Foto | Descripción |
|---|---|
| ![INST](imagenes/placa_inst.jpg) | Placa marcada "INST" `[etapa de instrumentación]` |
| ![40 Hz](imagenes/placa_40hz.jpg) | Placa marcada "40 Hz" `[filtro]` |
| ![60 Hz](imagenes/placa_60hz.jpg) | Placa marcada "60 Hz" `[rechaza banda]` |
| ![LM324 y bornes](imagenes/placa_lm324_bornes.jpg) | Placa con LM324 y bornes de conexión `[función]` |
| ![Integrado y condensador](imagenes/placa_integrado_condensador.jpg) | Placa con un integrado y un condensador `[función]` |
| ![DIP switch](imagenes/placa_dip_switch.jpg) | Placa con DIP switch, conectores y alimentación VCC/GND/VEE `[función]` |

## Videos de funcionamiento

En orden de la prueba:

| Video | Qué muestra |
|---|---|
| [Señal antes de filtrar](videos/senal_antes_de_filtrar.mp4) | Señal en el osciloscopio sin filtrar, con mucho ruido. |
| [Señal sin rechaza banda](videos/senal_sin_rechaza_banda.mp4) | Señal con las demás etapas pero sin el rechaza banda. `[Confirma si es el de 60 Hz.]` |
| [Señal final 1](videos/senal_final_1.mp4) | `[Condición de la prueba]` |
| [Señal final 2](videos/senal_final_2.mp4) | `[Condición de la prueba]` |
| [Señal final 3](videos/senal_final_3.mp4) | `[Condición de la prueba]` |

[⬅ Volver al inicio](../README.md)
