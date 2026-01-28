# 1. Arquitectura implementada

![05](https://github.com/user-attachments/assets/bf84b1b4-5f3f-46b4-a36c-44434c1889a4)

# 2. Fog Computing: Rasperry Pi 5
## 1. Mosquitto

Instalación y pruebas de Mosquitto en la Rasperry Pi con IP: 192.168.1.90:

![00](https://github.com/user-attachments/assets/d990994c-9fa2-4097-addb-9f449ae4d99b)

![01](https://github.com/user-attachments/assets/65d3765a-18f2-47ad-bc70-bcf1d9c4a8a0)

![02](https://github.com/user-attachments/assets/442b1125-0402-46a7-b918-27c75f394ea5)

Configuración de Mosquitto para aplicar replicación entre brokers (Fog -> Cloudlet) y así mantener los dashboards actualizados aunque solamente se publique en el broker MQTT del Fog, así se evita una sobrecarga de envíos en los ESP32-S3.
Se podría la misma técnica entre el broker del Cloudlet y el broker del Cloud (FlowFuse). 


## 2. Node-RED

Esquema implementado en Node-RED para la recogida de datos desde los sensores y gestión de los actuadores desde Node-RED:

![node_red_final](https://github.com/user-attachments/assets/c1b762e3-d423-4961-a9e9-97686a557447)

Detalle del actuador del relé del ventilador:

![detalle_rele_ventilador](https://github.com/user-attachments/assets/b385c12b-eb07-43a1-bc2b-32f89b0d7fd9)

Comunicación de los sensores con el Fog (192.168.1.74) y replicación de la información en el Cloudlet (192.168.1.90):


![04](https://github.com/user-attachments/assets/d1af8657-455d-43d8-a2e4-83d3e096da43)


## 3. Comunicación

Se establecen 2 topics para la comunicación entre los nodos IoT y Node-RED:
* NAPIoT/P3_01 para la comunicación de los valores registrados por los sensores en los nodos IoT hacia Node-RED: Nodo IoT -> Node-RED.
* NAPIoT/P3_02 para la gestión de los actuadores entre Node-RED y los nodos IoT: Node-RED -> Nodo IoT.

![comunicacion](https://github.com/user-attachments/assets/5e48b7d5-9964-4199-ba3c-d4d105ab4678)

![comunicacion2](https://github.com/user-attachments/assets/f6bf9b5b-cffe-474e-9bcf-55e6c2c7c330)


# 3. Dashboard

Dashboard para el control de los actuadores de los nodos IoT desde Node-RED, así como visualización de los parámetros registrados y parte de sus registros históricos.


![dashboard](https://github.com/user-attachments/assets/17c25e08-455e-4d28-9626-4c0b6ec2ad90)


![dashboard2](https://github.com/user-attachments/assets/57b081f4-8710-482f-8186-67d20b626910)

# 4. Arduino

En los directorios JCHR, PLB y JGA de GitHub se encuentra el código de Arduino con la implementación de la intercomunicación nodo IoT <-> Fog <-> Cloudlet de cada uno de los nodos IoT diseñados para la arquitectura de Edge Computing.

# 5. Video 


https://github.com/user-attachments/assets/35d4cff7-e6ea-47ff-b771-3a7d0c11ed9d



