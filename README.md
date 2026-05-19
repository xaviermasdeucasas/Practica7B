# Práctica 7B: Buses de comunicación III - Bus I2S Avanzado (Streaming de Audio / Control)

Este repositorio contiene la resolución y documentación de la **Práctica 7B** de la asignatura. El objetivo principal es profundizar en el uso del protocolo **I2S (Inter-Integrated Circuit Sound)** con el microcontrolador **ESP32**, integrando funciones avanzadas como el streaming de audio digital a través de la red (Radio Online) o el control dinámico del sistema.

## 🛠️ Descripción del Proyecto

El sistema evoluciona el reproductor básico de la práctica anterior para convertirse en un dispositivo de audio conectado y funcional. Utilizando el módulo **MAX98357A** acoplado al bus I2S, el ESP32 realiza las siguientes tareas avanzadas:
1. Conexión a una red Wi-Fi local para establecer un socket de comunicación estable.
2. Decodificación de un flujo de datos (stream) de audio digital en formato MP3/WAV proveniente de una estación de radio online.
3. Gestión dinámica del buffer de memoria para evitar cortes en la reproducción y control del volumen en tiempo real.

### Arquitectura del Bus y Señales
El bus I2S mantiene su estructura de alta fidelidad libre de *jitter*, gestionando el flujo de datos de audio síncrono mediante tres líneas principales compartidas con el DAC:
* **BCLK (Bit Clock):** Reloj de sincronización para cada bit de datos.
* **LRC / WS (Left/Right Clock / Word Select):** Delimitador de canal (Izquierdo/Derecho) y palabra de audio.
* **DOUT / SD (Serial Data Out):** Línea de transmisión del flujo de datos multiplexado.

## 🔌 Conexión de Pines (Pinout)

El conexionado físico del sistema de audio digital utiliza los pines nativos del ESP32 para el bloque I2S:

| Componente (MAX98357A) | Pin del Periférico | Pin del ESP32 | Tipo de Línea |
| :--- | :--- | :--- | :--- |
| **Línea de Datos** | DIN / SD | **GPIO 25** | Salida de datos de audio (Maestro -> DAC) |
| **Reloj de Bits** | BCLK | **GPIO 27** | Reloj de sincronización de bits |
| **Selección de Canal** | LRC / WS | **GPIO 26** | Reloj de selección de palabra (L/R) |
| **Alimentación** | VIN / VCC | 5V / 3V3 | Alimentación eléctrica del módulo |
| **Alimentación** | GND | GND | Tierra de referencia común |

## 💻 Configuración de PlatformIO (`platformio.ini`)

El entorno de desarrollo utilizado es **PlatformIO** sobre Visual Studio Code. A continuación se detalla el archivo `platformio.ini` con la directiva de dependencias configurada con la librería especializada en el procesado de streams de audio para ESP32:

```ini
[env:esp32dev]
platform = espressif32
board = esp32dev
framework = arduino
monitor_speed = 115200
lib_deps = 
    [https://github.com/schreibfaul1/ESP32-audioI2S.git#2.0.0](https://github.com/schreibfaul1/ESP32-audioI2S.git#2.0.0)