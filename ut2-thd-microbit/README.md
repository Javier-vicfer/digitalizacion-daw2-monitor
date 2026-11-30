🍇 Bodega Inteligente – UT2

Descripción

Proyecto IoT para una bodega de vinos de la D.O. Rueda, utilizando una placa Micro:bit v2 para controlar las condiciones ambientales.

Funcionamiento

El sistema mide la temperatura y la luminosidad y comprueba los siguientes valores:

Temperatura: entre 10 y 15 °C.

Luminosidad: entre 100 y 150.

Si se detectan valores fuera de estos intervalos, la Micro:bit muestra una señal de advertencia y reproduce una alarma sonora.

Transmisión de datos

Los datos se envían mediante conexión USB y puerto serie a 115200 baudios, utilizando tramas JSON cada 2 segundos.

Ejemplo:
{"temp": 12, "luz": 120}

Tecnologías utilizadas

IoT y sensórica.

Edge Computing.

Conectividad USB.

Fabricación aditiva (impresión 3D).

Ciberseguridad y trazabilidad.

Archivos

.hex: programa de Micro:bit.

.stl: diseño carcasa.
Módulo: Digitalización Aplicada II – 2.º DAW.
