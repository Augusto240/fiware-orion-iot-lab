# fiware-orion-iot-lab

Ambiente FIWARE com Docker: Orion Context Broker, Mosquitto MQTT e Node-RED — criação de entidades NGSI-v2, publicação de sensores e dashboard em tempo real.

## Stack

| Componente | Porta | Função |
|------------|-------|--------|
| Orion Context Broker | 1026 | Armazena e gerencia contexto (NGSI-v2) |
| MongoDB | 27017 | Persistência dos dados do Orion |
| Mosquitto | 1883 | Broker MQTT |
| Node-RED | 1880 | Orquestração de fluxos e dashboard |

## Início rápido

```bash
# Subir o ambiente
docker compose up -d

# Verificar se todos os containers estão rodando
docker compose ps

# Testar o Orion
curl http://localhost:1026/version
```

## Criar entidades

```bash
# Criar sensor de temperatura
curl -X POST http://localhost:1026/v2/entities \
  -H "Content-Type: application/json" \
  -d '{
    "id": "Sensor:001",
    "type": "TemperatureSensor",
    "temperature": {"type": "Number", "value": 25.4},
    "humidity": {"type": "Number", "value": 60.0}
  }'

# Criar sensor de qualidade do ar
curl -X POST http://localhost:1026/v2/entities \
  -H "Content-Type: application/json" \
  -d '{
    "id": "Sensor:002",
    "type": "AirQualitySensor",
    "co2": {"type": "Number", "value": 420},
    "pm25": {"type": "Number", "value": 12.3}
  }'
```

## Publicar dados via MQTT

```bash
pip install paho-mqtt
python publisher.py
```

## Fluxo Node-RED

Acesse http://localhost:1880 e monte:

```
[mqtt in] → [json] → [function] → [http request] → [debug]
```

- **mqtt in**: Server `mosquitto:1883`, tópico `/iot/sensor001`
- **function**: Converte payload para NGSI-v2 PATCH
- **http request**: PATCH `http://orion:1026/v2/entities/Sensor:001/attrs`

Dashboard: http://localhost:1880/ui

## Parar ambiente

```bash
docker compose down -v
```
