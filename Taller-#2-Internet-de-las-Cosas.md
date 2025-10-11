### María José García, Axel Daniel Bedoya, Sara Nicol Zuluaga
---
## Introducción

Este proyecto tiene como propósito controlar el movimiento de un carro mediante **peticiones HTTP**, reemplazando la comunicación tradicional por **Bluetooth**.  
El sistema se implementa utilizando un **ESP32**, el cual actúa como **servidor web** capaz de recibir instrucciones enviadas por un cliente (por ejemplo, desde Postman o una aplicación web).

El servidor HTTP expone:
- Un **endpoint principal** para recibir las instrucciones de movimiento del carro (adelante, atrás, izquierda, derecha).  
- Un **endpoint de verificación** o *healthcheck* que permite comprobar si el servidor se encuentra funcionando correctamente.

Cada instrucción HTTP incluye los parámetros de:
- Dirección del movimiento.  
- Velocidad.  
- Duración del movimiento (limitada a un máximo de 5 segundos para evitar que el carro quede en movimiento indefinido en caso de pérdida de conexión).

Además, el **ESP32 se conecta a un servidor MQTT** (Message Queuing Telemetry Transport) para **publicar en un tema específico** las instrucciones recibidas a través del endpoint HTTP.  
El mensaje publicado incluye también la **dirección IP del cliente** que realizó la solicitud, lo que permite monitorear las interacciones con el sistema de manera remota.

De esta forma, el proyecto integra la comunicación HTTP y MQTT en un mismo sistema, asegurando control local (HTTP) y supervisión remota (MQTT).

---
## Introducción al diagrama de flujo

El siguiente diagrama de flujo representa el funcionamiento general del sistema de control del carro mediante peticiones HTTP y publicación MQTT.  
En él se muestra el proceso que sigue el ESP32 desde que recibe una solicitud de movimiento a través del endpoint `/move`, hasta la ejecución de la acción correspondiente y la publicación de los datos en el servidor MQTT.

El flujo contempla la validación de los parámetros enviados (dirección, velocidad y duración), la ejecución del movimiento del carro y el envío de la respuesta al cliente, garantizando que las instrucciones sean seguras y que cada acción quede registrada mediante la publicación en el tema MQTT correspondiente.

---
<p align="center">
<img alt="Diagrama de flujo taller2" src="https://github.com/user-attachments/assets/b2c6c666-03c5-4a75-b857-33df25545899" width="250"/>
</p>

---


# Documentación de Endpoints

## Endpoint `/move`

Permite controlar el movimiento del carro enviando los parámetros de dirección (`cmd`), velocidad (`speed`) y duración (`duration`).

### Petición GET (recomendada para MIT App Inventor 2)

```bash
GET http://192.168.0.105/move?cmd=F&speed=150&duration=2
```

---
### Ejemplo cURL equivalente
curl "http://192.168.0.105/move?cmd=F&speed=150&duration=2"


###  Ejemplo de petición POST (formato JSON)

```bash
curl -X POST http://192.168.0.105/move \
  -H "Content-Type: application/json" \
  -d '{"cmd":"F","speed":150,"duration":2}'
```


## Endpoints del servidor HTTP

| Endpoint     | Método | Descripción | Parámetros | Ejemplo |
|---------------|--------|--------------|-------------|----------|
| `/move` | **GET** / **POST** | Controla el movimiento del carro. | `cmd` = dirección (`F`=adelante, `B`=atrás, `L`=izquierda, `R`=derecha), `speed` = velocidad (0–255), `duration` = segundos (1–5) | `/move?cmd=F&speed=150&duration=2` |
| `/status` | **GET** | Devuelve el estado actual del servidor y su IP. | — | `/status` |

---

## Endpoint /status

Permite verificar si el servidor HTTP del ESP32 está activo y conectado a la red.

**Petición:**
```bash
curl http://192.168.0.105/status
```

Respuesta esperada:

{
  "status": "up",
  "ip": "192.168.0.105"
}


# Conexion y publicacion MQTT

El protocolo MQTT (Message Quenuing Telemetry Transport) es un protocolo de mensajeria ligero que sirve para comunicar dispositivos del internet de las cosas.

En este proyecto es utilizado para publicar cada una de las instruccion HTTP que permiten controlar el carro recibida en un tema del broker MQTT, lo que permite monitorear las acciones del carro de forma remota.
* Broker utilizado: test.mosquito.org
* Puerto: 1883
* Tema: carro/instrucciones

cada vez que el ESP32 recibe un instruccion HTTP valida entonces publica un mensaje en formato JSON con el siguiente contenido:
 
```JSON
{
  "cmd": "F",
  "speed": 150,
  "duration": 2,
  "client_ip": "192.168.0.101",
  "timestamp": 1696958300
}
```

Este mensaje puede visualizarse desde un cliente MQTT como MQTT Explorer o el HiveMQ WebSocket Client, permitiendo verificar que las ordenes para el carro se registran correctamente.


# Pruebas realizadas:

**Prueba 1: Movimiento con metodo GET**
* URL: http://192.168.0.105/move?cmd=F&speed=150&duration=2
* Resultado: El carro avanza dos segundos a velocidad media.
* Respuesta recibida: 
```JSON
{
  "status": "ok",
  "cmd": "F",
  "speed": 150,
  "duration": 2
}
```

**Prueba 2: Healthcheck del servidor**
* URL: http://192.168.0.105/status
* Resultado: Confirma que el servidor HTTP esta en ejecucion.
* Respuesta: 
```JSON
{"status":"up","ip":"192.168.0.105"}
```

**Prueba 3: Publicacion en MQTT**
* Broker: test.mosquitto.org
* Topic: carro/instrucciones
* Mensaje recibido:

```JSON
 {
  "cmd":"F",
  "speed":150,
  "duration":2,
  "client_ip":"192.168.0.101",
  "timestamp":1696958300
}
```


# Conclusiones.

- Se logró sustituir exitosamente la comunicación Bluetooth por HTTP, permitiendo un control más flexible y ampliable.

- La integración con MQTT permite registrar y supervisar las acciones del carro desde cualquier cliente remoto.

- La limitación de 5 segundos por instrucción evita movimientos indefinidos, mejorando la seguridad.

- Este enfoque abre la puerta a futuras ampliaciones, como integrar paneles de control web o dashboards IoT en tiempo real.




