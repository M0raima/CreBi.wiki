# CReBI : **C**ontenedor de **Re**siduos **B**iológicos **I**nteligente

<div align="center">
  <img src="https://github.com/user-attachments/assets/00ab8b4e-2131-4aa3-9f30-56d5f1d9239a" alt="CReBI IoT" width="300">
</div>

***
## Nombre del grupo: Uvigo 1
## Nombre de la solución IoT: CReBI
## Miembros del grupo:
* CEO: JGA
* PBL
* JCHR
***
## Idea V1.0 (23/11/2025):
<div style="text-align: justify;">
CReBI es un contenedor inteligente para residuos biológicos pensado para reforzar la seguridad y la trazabilidad en centros sanitarios. Su tapa se abre sola al detectar proximidad y autorización mediante RFID, con opción de apertura por pulsador y verificación de cierre. Controla la ocupación por niveles y la señala con indicadores LED, avisando al llegar al 100% y cuando se excede el tiempo máximo de almacenamiento según requerimientos. Además, registra la temperatura y humedad tanto interior como exterior al contenedor, detecta desplazamientos del contenedor y envía datos a ThingSpeak para su procesamiento. Podría crearse una red de CReBis de respaldo que se comuniquen entre sí para asegurar la continuidad del servicio ante imprevistos.
</div>

***
## Previsión de sensores/actuadores:

| Nº FUNC. | FUNCIONALIDAD                                                                  | SENSOR                                                                 | UNIDADES |
|:------:|----------------------------------------------------------------------------------|------------------------------------------------------------------------|:--------:|
| 1 | Aviso visual de ocupación 100% | LED RGB | 1 |
| 2 | Apertura automática de tapa por proximidad | Sensor ultrasonidos o infrarrojos para medir distancias (~0,5 m) | 1 |
| 2 | Apertura automática de tapa por proximidad | Módulo de relé | 1 |
| 2 | Apertura automática de tapa por proximidad | Micro servo | 1 |
| 2 | Apertura automática de tapa por proximidad | Lector RFID | 1 |
| 3 | Detección de tapa cerrada | Sensor Collision | 1 |
| 4 | Apertura alternativa mediante pulsador | Sensor Digital Push Button | 1 |
| 5 | Nivel de ocupación [25% - 50% - 75%] | 8x8 LED | 1 |
| 5 | Nivel de ocupación [25% - 50% - 75%] | Sensor de ultrasonidos | 1 |
| 6 | Aviso de tiempo máximo de almacenamiento superado desde la primera inserción | LED blanco | 1 |
| 7 | Medida de temperatura exterior | Sensor de temperatura | 2 |
| 8 | Medida de temperatura interior | — | — |
| 9 | Medida de humedad exterior | Sensor de humedad | 2 |
| 10 | Medida de humedad interior | — | — |
| 11 | Detección del desplazamiento del contenedor | Sensor Triaxial Digital Acceleration Tilt | 1 |
| 12 | Habilitación de contenedor de backup | Receptor Digital IR | 1 |
| 12 | Habilitación de contenedor de backup | Transmisor Digital IR | 1 |
| 13 | Estadísticas de uso por franja horaria (ocupación, apertura de tapa,detección de cierre, Tª, humedad, desplazamiento) a servidor | Conexión a ThingSpeak | — |

***
