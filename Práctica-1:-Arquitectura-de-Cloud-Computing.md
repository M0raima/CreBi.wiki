# **1. Diseño de la arquitectura de Cloud Computing**

<img width="1053" height="811" alt="Arquitectura_CReBI drawio" src="https://github.com/user-attachments/assets/706345d3-3490-44f2-aeda-a95efe9595b5" />

* **Capa de dispositivos:**
Son los propios contenedores CReBI con sus sensores y actuadores: infrarrojos, RFID, relés, micro-servo, ultrasonidos, LEDs, sensores de temperatura y humedad, acelerómetro, etc.
Se encargan de medir lo que pasa (si hay alguien, si la tapa está abierta, nivel de llenado, temperatura, movimientos…) y de hacer acciones (abrir/cerrar tapa, encender luces de aviso).

* **Capa Edge:**
Centro de gestión local al que se conectan los contenedores. En esta capa se pueden filtrar y resumir los datos antes de mandarlos a la nube y también tomar decisiones automáticas prefijadas independientemente de Internet.

* **Capa de red:**
Une la parte Edge con Internet a través del router.
Su función es transportar los datos entre los contenedores y la nube usando la red disponible (Wi-Fi, cable, etc.).

* **Capa Cloud:**
Es la parte que está en la nube. Aquí funciona el software de gestión y los servicios IoT.
En esta capa se recogen, guardan y analizan los datos. Se gestionan los dispositivos y se podrían usar servicios de terceros.

* **Capa de aplicación y usuarios:**
Los usuarios entran desde el ordenador, tablet o móvil a las aplicaciones web (paneles, dashboards, informes) que están en la nube. Desde ahí pueden ver el estado de los contenedores, cambiar configuraciones y tomar decisiones.

***

# **2. Implementación de la arquitectura**

Se implementan en FlowFuse los 10 dispositivos de entrada con ID: 1, 2, 5, 6, 8, 10, 11, 12, 13 y 14.
Para la implementación de los mismos se sigue el método alternativo a MyDevices.

![P1_Tarea02_Implementacion](https://github.com/user-attachments/assets/d7d09002-d59a-4dc5-a852-eb40e59fcacc)

![P1_Tarea02_Implementacion_2](https://github.com/user-attachments/assets/119728f6-dd1b-4274-af5a-4603ad8c5689)

***

# **3. Integración de un dashboard**

Se integra un dashboard a modo de ejemplo para la monitorización de la temperatura de la sala y la monitorización de la temperatura interna del CReBI.


![P1_Tarea03_Dashboard](https://github.com/user-attachments/assets/4ffd1d93-9240-48ed-aaa4-b23cf655a321)

![P1_Tarea03_Dashboard_2](https://github.com/user-attachments/assets/c5eadf54-d824-4b02-bf20-b875668a2056)


***

# **4. Integración de Open Weather Map**

Añadimos el nodo "Open Weather Map In" [1] y lo configuramos con los datos de Vigo y la API Key asignada durante el registro [2].
Posteriormente añadimos un nodo Debug y comprobamos que se reciben correctamente los datos desde la plataforma Open Weather.


![P1_Integracion_Open_Weather](https://github.com/user-attachments/assets/0447db28-7474-4a27-9195-d3621cacd3ce)

***

# **5. Previsión de sensores/actuadores (30/11/2025)**

![Sensores_actuadores_definitivos](https://github.com/user-attachments/assets/2611019c-89a0-4405-a26a-101202a262e4)
