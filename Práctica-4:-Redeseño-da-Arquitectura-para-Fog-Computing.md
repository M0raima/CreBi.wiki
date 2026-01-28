# 1. Arquitectura implementada

![05](https://github.com/user-attachments/assets/bf84b1b4-5f3f-46b4-a36c-44434c1889a4)

# 2. Fog Computing: Rasperry Pi 5
## 1. Mosquitto

Instalación y pruebas de Mosquitto en la Rasperry Pi con IP: 192.168.1.90:

![00](https://github.com/user-attachments/assets/d990994c-9fa2-4097-addb-9f449ae4d99b)

![01](https://github.com/user-attachments/assets/65d3765a-18f2-47ad-bc70-bcf1d9c4a8a0)

![02](https://github.com/user-attachments/assets/442b1125-0402-46a7-b918-27c75f394ea5)

Configuración de Mosquitto para aplicar replicación entre brokers (Fog (192.168.1.90) -> Cloudlet (192.168.1.74)) y así mantener los dashboards actualizados aunque solamente se publique en el broker MQTT del Fog, así se evita una sobrecarga de envíos en los ESP32-S3.
Se podría la misma técnica entre el broker del Cloudlet y el broker del Cloud (FlowFuse). 


## 2. Node-RED

Esquema implementado en Node-RED del Fog y Cloudlet para la recogida de datos desde los sensores y gestión de los actuadores desde Node-RED:

![06](https://github.com/user-attachments/assets/b4da02e2-8a37-4d3c-9ab8-2df24ad3dd7a)


Detalle del actuador del relé del ventilador:

![detalle_rele_ventilador](https://github.com/user-attachments/assets/b385c12b-eb07-43a1-bc2b-32f89b0d7fd9)

Comunicación de los sensores con el Fog (192.168.1.74) y replicación de la información en el Cloudlet (192.168.1.90):


![04](https://github.com/user-attachments/assets/d1af8657-455d-43d8-a2e4-83d3e096da43)


## 3. Comunicación

Se establecen 2 topics para la comunicación entre los nodos IoT y Node-RED:
* NAPIoT/P3_01 para la comunicación de los valores registrados por los sensores en los nodos IoT hacia Node-RED: Nodo IoT -> Node-RED Fog.
* NAPIoT/P3_02 para la gestión de los actuadores entre Node-RED y los nodos IoT: Node-RED -> Nodo IoT así como para la comunicación de los nodos IoT entre sí para la activación de actuadores de los que no disponen. Se implementan técnicas básicas de identificación del paquete de origen para evitar realimentaciones de mensajes MQTT.

Ejemplo de activación desde el dashboard:

_{ "type":"cmd", "cmd_id":"123", "src":"dashboard", "dst":"esp32_01", "act":"servo", "value":1 }_

Activación del servo (1 = true) en el esp32_01 solicitada desde dashboard.

Ejemplo de respuesta a la ejecución:

_{ "type":"ack", "cmd_id":"123", "src":"esp32_01", "dst":"dashboard", "act":"servo", "value":1 }_

Confirmación de la activación del servo en esp32_01 enviada desde esp32_01 con destino al dashboard.

Ejemplo de activación del actuador servo de esp32_01 desde esp32_03:

_{ "type":"cmd", "cmd_id":"125", "src":"esp32_02", "dst":"esp32_01", "act":"servo", "value":1 }_

Activación del servo (1 = true) en el esp32_01 a solicitada desde esp32_02.

# 3. Dashboard

Dashboard para el control de los actuadores de los nodos IoT desde Node-RED, así como visualización de los parámetros registrados y sus registros históricos.

Además se visualiza la ubicación física de los contenedores y posibles alertas sobre ellos.


![07](https://github.com/user-attachments/assets/bc98cda0-5ca9-4daa-b7f6-36a73ffb750c)


![08](https://github.com/user-attachments/assets/4de46b05-fd83-414a-ba8b-0584e8416795)


![09](https://github.com/user-attachments/assets/b3df2331-01a3-4f4c-8b7b-b31b4dba9769)







# 4. Arduino

En los directorios JCHR, PLB y JGA de GitHub se encuentra el código de Arduino con la implementación de la intercomunicación nodo IoT <-> Fog <-> Cloudlet de cada uno de los nodos IoT diseñados para la arquitectura de Edge Computing.

# 5. Video 


https://github.com/user-attachments/assets/35d4cff7-e6ea-47ff-b771-3a7d0c11ed9d



