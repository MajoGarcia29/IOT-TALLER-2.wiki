# Variables de Preprocesador y Mock del Sensor Ultrasonido

En esta etapa del proyecto se implementaron variables de preprocesador para mejorar la organización y modularidad del código.
Estas variables permiten definir fácilmente los pines de conexión de los motores (ENA, ENB, IN1–IN4), los pines del sensor ultrasónico (TRIG y ECHO), así como la configuración del sistema (credenciales WiFi, URLs, puertos y temas MQTT).
De esta manera, cualquier modificación futura en la conexión o configuración puede realizarse de forma sencilla y centralizada desde el archivo de cabecera .h.

Además, se desarrolló una función de simulación (mock) del sensor HC-SR04, la cual genera valores de distancia aleatorios que imitan el comportamiento real del sensor.
Esta función se ejecuta periódicamente y publica las lecturas en un tema MQTT independiente al de las instrucciones de movimiento, cumpliendo con los requerimientos de la práctica.

Esta implementación facilita la prueba y validación del sistema sin necesidad de tener el sensor físico conectado, garantizando al mismo tiempo una estructura de código limpia y bien organizada.