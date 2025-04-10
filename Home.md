Welcome to the SenseTek wiki!

https://fullstackenergy.com/mqtt-into-influx/

https://sandyjmacdonald.github.io/2021/12/29/setting-up-influxdb-and-grafana-on-the-raspberry-pi-4/


Sensoren-Messwerte Tabelle:
https://docs.google.com/spreadsheets/d/1APd9xFHSFE-sPqcCv1dzCQKTY29lACQAdeP25rI-HYg/edit?usp=sharing

Diagram

Link: https://www.plantuml.com/plantuml/png/TP7FJW8n6CJlVOe9PpOcweaOWu0n73RX3-Y1SEZkVa13QTUltmQ9yQLy19_CxWe94hr-cTzqPjeDebcgdLLYn1Acv89d3BHeZ4n9rZY2TvZeK6R4V8XNt69lP8DqF9krCIDBQzQhDePkPQktGQyDxGeynPjsMYcTItIS1sAbIfrlzPhGIatEFlTEs5jBtCAx0XQFqz7DDQwGzkTB9Caz5iElp_unL5YYWmdf0aLCfpxEt7wdQypK8lNXjJ8Y7ZtsM-8bxfBauerExLs4fWfs54Aq2mhu3pwLnSEQd4J-XvnMMSZPPAHmgJdsE6rJ8oziX9eIABrn4bID7VVwGp-kY0yndR39ct3rbetkZEhWsT0UXGwRp6ikGXoe6xl5h_q6

Code: 
@startuml
title Sensor Data Pipeline on Raspberry Pi 4 with MQTT, Telegraf, InfluxDB, and Grafana

actor User

package "Microcontroller" {
  [ESP32 / MCU] --> [I²C Sensors] : Read data
}

package "Raspberry Pi 4" {
 
[Mosquitto Broker] <-- [ESP32 / MCU] : Sends MQTT messages
  [Mosquitto Broker] <-- [Telegraf Agent] : MQTT Subscribe
  [Telegraf Agent] --> [InfluxDB] : Write data points

  [Grafana] --> [InfluxDB] : Query metrics
  [User] --> [Grafana] : View dashboards
}
@enduml

