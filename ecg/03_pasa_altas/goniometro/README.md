# Goniómetro con acelerómetros MEMS

Goniómetro analógico para medir el ángulo de flexión del codo usando **dos acelerómetros MEMS de tres ejes**: uno en el brazo y otro en el antebrazo.

## Principio de funcionamiento

- La salida de los acelerómetros es un voltaje por eje (x, y, z). Solo se usan los ejes **x** e **y**.
- Se **resta** la señal del acelerómetro del brazo con la del antebrazo, obteniendo un voltaje de **0 a 3,3 V**: 0 V equivale a 180° (extensión total) y 3,3 V a ≈ 30°, que es casi lo máximo que una persona puede flexionar el antebrazo.
- Con el sujeto en **posición anatómica** se trabaja con el eje **x**; con el brazo a **90° al frente** se trabaja con el eje **y**. Esta combinación salió de caracterizar ambos sensores y probar cambios de posición: era la que hacía que la resta fuera más parecida en ambas posiciones, es decir, la que daba menor diferencia entre umbrales.

## Etapas del circuito

1. **Recepción** de los voltajes de ambos sensores, para ambos ejes.
2. **Selección del eje** con un multiplexor analógico 4053, según la posición del brazo.
3. **Resta y amplificación**, para obtener una salida casi lineal respecto al ángulo entre brazo y antebrazo.
4. **Comparación con tres umbrales** (comparadores LM339), cada uno con un LED:

| Rango | Estado | LED |
|---|---|---|
| 180° – 150° | Extensión total | 🔴 Rojo |
| ~150° – 50° | Rango dinámico de uso normal | 🟢 Verde |
| ~50° – 30° | Flexión total | 🔵 Azul |

## Simulación

![Simulación del goniómetro](simulacion/simulacion_goniometro.png)

## Esquemáticos y PCB

Diseño de las placas en KiCad (vista 2D y 3D).

**Placa de comparación con LEDs** (LM339 y los tres LEDs rojo, verde y azul):

![PCB comparadores y LEDs, 2D](imagenes/pcb_lm339_leds_2d.jpg)
![PCB comparadores y LEDs, 3D](imagenes/pcb_lm339_leds_3d.jpg)

**Placa con CD4053, LM324 y LM339:**

![PCB CD4053, LM324 y LM339, 2D](imagenes/pcb_cd4053_lm324_lm339_2d.jpg)
![PCB CD4053, LM324 y LM339, 3D](imagenes/pcb_cd4053_lm324_lm339_3d.jpg)

<!-- Cuando tengas el resto del material, descomenta y ajusta:
## Caracterización
[Excel de caracterización](caracterizacion/caracterizacion_goniometro.xlsx)
-->

## Videos de funcionamiento

- [Funcionamiento del goniómetro](videos/funcionamiento_goniometro.mp4)
- [Goniómetro con los sensores en el brazo y el antebrazo](videos/goniometro_en_brazo.mp4)

[⬅ Volver al inicio](../README.md)
