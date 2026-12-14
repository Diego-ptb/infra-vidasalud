# Plataforma de streaming de VidaSalud

3 Zookeeper + 3 brokers Kafka + Kafka UI en su propia instancia, `ec2-kafka`, definidos
en [`compose.yml`](compose.yml).

## Levantar

```bash
cd infra/kafka
echo "KAFKA_HOST=$(hostname -I | awk '{print $1}')" > .env
docker compose up -d
```

**`KAFKA_HOST` es obligatorio y es el detalle que más confunde de Kafka.** Cada broker
*anuncia* una dirección a sus clientes, y el cliente se reconecta a la que le anuncien,
no a la que usó para el primer contacto.

Si queda en `localhost`, un microservicio de `ec2-apps` conecta al 9092, recibe *"usa
localhost:9092"* y desde ahí se habla a sí mismo: conecta, pero después no encuentra
ningún broker. Por eso el compose se niega a arrancar sin esa variable.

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

Con esos límites, los 7 contenedores caben en una `t3.medium`. Si va justa, añade 2 GB
de swap.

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

Los brokers se hablan entre sí por los puertos **internos** (`kafka1:29092`), porque
están en el mismo host. Los **externos** (9092-9094) son los que usa
`ms-vidasalud-kafka` desde `ec2-apps`, y por eso el Security Group debe permitirlos
desde el grupo de seguridad de esa instancia.

> En la nube, abre el **8090** solo durante la demostración y restringido a tu IP.
> Kafka UI tiene `DYNAMIC_CONFIG_ENABLED` activado: quien llegue puede administrar el
> clúster.
