# Proyecto final de Bioinstrumentación I

<!-- Agrega aquí: Universidad Autónoma de Occidente · integrantes del grupo · fecha -->

Repositorio con el desarrollo completo de dos dispositivos de instrumentación biomédica: un **goniómetro** para medir el ángulo del codo y un **electrocardiógrafo de 3 derivaciones**. Cada parte incluye la descripción de sus etapas, esquemáticos, diseño de PCB y simulaciones.

## Contenido

| Proyecto | Descripción | Carpeta |
|---|---|---|
| 📐 Goniómetro | Dos acelerómetros MEMS de 3 ejes, resta y amplificación, y tres umbrales con LEDs (extensión / rango normal / flexión) | [goniometro/](goniometro/) |
| 💓 Electrocardiógrafo | Cadena de 6 etapas: latiguillos, bioamplificador con guarda activa, pasa-altas, pasa-bajas, rechaza-banda e inversor | [ecg/](ecg/) |

## Estructura

```
├── goniometro/
│   ├── README.md
│   └── simulacion/
└── ecg/
    ├── README.md
    ├── 01_latiguillos/
    ├── 02_bioamplificador_guarda/
    ├── 03_pasa_altas/
    ├── 04_amplificacion_pasa_bajas/
    ├── 05_rechaza_banda/
    └── 06_inversor/
```

Los esquemáticos y las PCB se diseñaron en KiCad.
