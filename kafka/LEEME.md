# Plataforma de streaming de VidaSalud

3 Zookeeper + 3 brokers Kafka + Kafka UI, definidos en [`compose.yml`](compose.yml).

Va en un compose aparte del de las aplicaciones para poder levantarlo y apagarlo por
separado: son 7 contenedores con bastante memoria y, mientras se trabaja en el dominio,
no hacen falta.

## Levantar

El orden importa: el compose de Kafka se engancha a la red que crea el de aplicaciones.

```bash
cd infra/apps
docker compose up -d          # crea la red vidasalud-stack
cd ../kafka
docker compose up -d
```

## Comprobar

```bash
docker compose ps
docker exec kafka1 kafka-topics --bootstrap-server kafka1:29092 --list
docker exec kafka1 kafka-topics --bootstrap-server kafka1:29092 \
  --describe --topic appointments.events
```

El `describe` debe mostrar **3 particiones** y, en cada una, **3 réplicas** con las tres
en `Isr` (in-sync replicas).

Kafka UI en **http://localhost:8090** (en la nube, la IP de la EC2).

## Los tópicos no se crean aquí

Los declara `ms-vidasalud-kafka` como beans `NewTopic` al arrancar, igual que el
microservicio de mensajería declara las colas. Spring los crea en el clúster de forma
idempotente.

[`crear-topicos.sh`](crear-topicos.sh) queda como alternativa manual, por si hace falta
crearlos sin levantar el servicio.

Definirlos en los dos sitios sería tener dos verdades: si un parámetro no coincidiera,
el resultado dependería de quién llegó primero.

## Memoria

Por defecto cada Zookeeper y cada broker piden **1 GB de heap**. Seis nodos son 6 GB
solo de JVMs, que no caben junto a los demás servicios. En el compose están acotados:

| Componente | Heap |
|---|---|
| Zookeeper (×3) | 256 MB |
| Broker (×3) | 512 MB |

Aun así, **el sistema completo no cabe en una `t3.medium` de 4 GB**: son 7 contenedores
de aplicaciones más 7 de streaming. Opciones:

- Levantar Kafka en una EC2 aparte, como propone el caso (`ec2-kafka`)
- Usar una instancia mayor
- Para la demostración, apagar RabbitMQ mientras se muestra Kafka y al revés

## Por qué 3 particiones y 3 réplicas

**Particiones** = paralelismo. Dentro de un grupo, cada partición la atiende un solo
consumidor; con una sola partición el consumo es secuencial por mucho que se escale el
servicio.

**Réplicas** = tolerancia. Con 3, el clúster sobrevive a la caída de un broker sin
perder datos. Es lo que justifica tener tres y no uno.

Los brokers están configurados con `min.insync.replicas=2` y el productor con
`acks=all`: un evento confirmado está en al menos dos brokers.

## Puertos

| Servicio | Interno | Host |
|---|---|---|
| kafka1 | 29092 | 9092 |
| kafka2 | 29092 | 9093 |
| kafka3 | 29092 | 9094 |
| Kafka UI | 8080 | 8090 |

Los servicios de la red usan los puertos **internos** (`kafka1:29092`). Los externos
solo sirven para conectarse desde fuera de Docker.

> En la nube, abre el **8090** solo durante la demostración y restringido a tu IP.
> Kafka UI tiene `DYNAMIC_CONFIG_ENABLED` activado: quien llegue puede administrar el
> clúster.
