# 🚀 Plantilla Base para Proyecto Arduino

Este proyecto contiene la estructura inicial y básica de un programa para microcontroladores compatible con el framework de Arduino. Es el clásico código "boilerplate" o plantilla que generan automáticamente entornos de desarrollo como **PlatformIO**, ideal como punto de partida para tu código.

## 📌 Descripción General

El código no realiza ninguna acción en hardware (como encender un LED o leer un sensor), sino que establece la anatomía correcta de un programa en C++ para Arduino, demostrando cómo declarar, usar y definir funciones personalizadas.

## 🧠 Estructura del Código

El archivo principal (`src/main.cpp`) se divide en las siguientes partes:

* **Declaración de funciones:** Arriba del todo se declara `int myFunction(int, int);`. Esto le dice al compilador que la función existe antes de usarla.
* **`setup()`:** La función que se ejecuta una sola vez al arrancar la placa. Actualmente contiene una llamada de ejemplo que suma 2 + 3 usando la función personalizada.
* **`loop()`:** El bucle principal del programa, que se repetirá infinitamente. Actualmente está vacío y esperando tu código.
* **Definición de funciones:** Al final del archivo se encuentra la lógica de `myFunction`, que simplemente toma dos números enteros y devuelve su suma.

## ⚙️ Cómo empezar a usarlo

Este código está pensado para que lo modifiques y lo adaptes a tus necesidades. Sigue estos pasos:

1. **Abre el proyecto** en tu entorno de desarrollo (por ejemplo, Visual Studio Code con la extensión PlatformIO).
2. **Elimina o modifica** `myFunction` y su llamada en el `setup()` si no necesitas sumar números.
3. **Escribe tu configuración:** Añade instrucciones como `Serial.begin(115200);` o `pinMode(LED_BUILTIN, OUTPUT);` dentro del bloque `setup()`.
4. **Escribe tu lógica principal:** Añade el comportamiento continuo de tu placa dentro del bloque `loop()`.
5. **Compila y sube** el código a tu placa (Arduino UNO, ESP32, ESP8266, etc.).

## 🛠️ Tecnologías

* **Framework:** Arduino
* **Lenguaje:** C++
