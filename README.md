# infra-vidasalud

Infraestructura como código del caso **VidaSalud** · DSY1107 Desarrollo Cloud Native I.

No contiene código de aplicación: solo los archivos que describen cómo se despliega el
sistema, **un compose por instancia**, como define la sección 7 del caso.

```
infra/
├─ apps/     → ec2-apps    · BFF + los cinco microservicios
├─ mq/       → ec2-mq      · clúster RabbitMQ de 2 nodos
└─ kafka/    → ec2-kafka   · 3 Zookeeper + 3 brokers + Kafka UI
```

## Las tres instancias

| Instancia | Qué corre | Contenedores | Tamaño sugerido |
|---|---|---|---|
| `ec2-apps` | BFF, appointments, catalog, notifications, rabbit-admin, kafka-svc | 6 | t3.medium |
| `ec2-mq` | rabbit1, rabbit2 | 2 | t3.small |
| `ec2-kafka` | zk1-3, kafka1-3, kafka-ui | 7 | t3.medium |

Separarlas no es solo cumplir el enunciado: aísla fallos y permite escalar cada parte por
su cuenta. Si el clúster de Kafka se queda sin memoria, las atenciones siguen
agendándose.

## Lo que hay que entender antes de desplegar

Los tres grupos están en **máquinas distintas**, así que **no se alcanzan por nombre de
contenedor**. Docker solo resuelve nombres dentro de un mismo host.

Por eso las conexiones van por **IP privada** (la `172.31.x.x` de la consola de EC2), no
por la pública: el tráfico entre instancias no tiene por qué salir a internet, y así es
más rápido y gratuito.

```
ec2-apps ──AMQP 5672/5673──→ ec2-mq
         ──Kafka 9092-9094─→ ec2-kafka
```

### El detalle que más confunde de Kafka

Cada broker **anuncia** una dirección a sus clientes, y el cliente se reconecta a la que
le anuncien, no a la que usó para el primer contacto.

Si `KAFKA_HOST` queda en `localhost`, un microservicio de `ec2-apps` conecta al 9092,
recibe *"usa localhost:9092"* y a partir de ahí se habla a sí mismo. El síntoma es un
cliente que conecta y después no encuentra ningún broker.

Por eso `kafka/compose.yml` **se niega a arrancar** sin esa variable, en vez de levantar
un clúster roto.

---

## Orden de despliegue

Los brokers primero: las aplicaciones los necesitan al arrancar.

### 1. ec2-mq

```bash
git clone https://github.com/Diego-ptb/infra-vidasalud.git
cd infra-vidasalud/mq
cp .env.example .env          # cookie y credenciales
docker compose up -d
./unir-cluster.sh             # una sola vez: une rabbit2 al clúster
```

Comprueba y anota la IP privada:

```bash
docker exec rabbit1 rabbitmqctl cluster_status   # dos nodos en Running Nodes
hostname -I | awk '{print $1}'                   # → este valor es MQ_HOST
```

### 2. ec2-kafka

```bash
cd infra-vidasalud/kafka
echo "KAFKA_HOST=$(hostname -I | awk '{print $1}')" > .env
docker compose up -d
```

```bash
cat .env                                         # → este valor es KAFKA_HOST
docker exec kafka1 kafka-topics --bootstrap-server kafka1:29092 --list
```

Los tópicos aún no existen: los crea `ms-vidasalud-kafka` al arrancar, en el paso
siguiente.

### 3. ec2-apps

Clona los seis repositorios de código más este:

```bash
cd ~
for r in bff appointments catalog notifications rabbit-admin kafka; do
  git clone https://github.com/Diego-ptb/ms-vidasalud-$r.git
done
git clone https://github.com/Diego-ptb/infra-vidasalud.git
```

```bash
cd infra-vidasalud/apps
cp .env.example .env
nano .env     # credenciales, REPOS_PATH, y MQ_HOST / KAFKA_HOST de los pasos 1 y 2
docker compose up -d --build
```

## Security Groups

El tráfico entre instancias se permite **por grupo de seguridad**, no por IP: así sigue
funcionando aunque una instancia cambie de dirección.

| Instancia | Puerto | Origen |
|---|---|---|
| ec2-apps | 8080 | `0.0.0.0/0` (lo llama API Gateway) |
| ec2-apps | 22 | tu IP |
| ec2-mq | 5672, 5673 | **sg de ec2-apps** |
| ec2-mq | 15672, 15673 | tu IP, solo para la demostración |
| ec2-kafka | 9092-9094 | **sg de ec2-apps** |
| ec2-kafka | 8090 | tu IP, solo para la demostración |

Las consolas de administración (15672, 15673, 8090) no deberían quedar abiertas: no
tienen autenticación fuerte y Kafka UI permite borrar tópicos.

## Verificar

```bash
# en ec2-apps
docker compose ps                                   # 6 contenedores Up
curl http://localhost:8080/actuator/health          # {"status":"UP"}
docker logs vidasalud-rabbit-admin | grep "Created new connection"
docker logs vidasalud-kafka | grep "Cluster ID"
```

```bash
# en ec2-kafka
docker exec kafka1 kafka-topics --bootstrap-server kafka1:29092 \
  --describe --topic appointments.events
```

Debe mostrar **3 particiones** y **3 réplicas** con `Isr` completo. Si los tópicos
aparecen, `ms-vidasalud-kafka` llegó desde la otra instancia y declaró la topología.

## Memoria

Cada JVM necesita techo explícito: `MaxRAMPercentage` se calcula sobre la RAM del host,
y en una instancia de 4 GB eso da 1,4 GB de heap por servicio. En `ec2-apps`:

```yaml
# compose.override.yml
services:
  bff:
    environment: { JAVA_TOOL_OPTIONS: -Xmx256m }
  appointments:
    environment: { JAVA_TOOL_OPTIONS: -Xmx320m }
  catalog:
    environment: { JAVA_TOOL_OPTIONS: -Xmx320m }
  notifications:
    environment: { JAVA_TOOL_OPTIONS: -Xmx200m }
  rabbit-admin:
    environment: { JAVA_TOOL_OPTIONS: -Xmx256m }
  kafka-svc:
    environment: { JAVA_TOOL_OPTIONS: -Xmx300m }
```

Zookeeper y los brokers ya vienen acotados en `kafka/compose.yml`.

Si una instancia va justa, 2 GB de swap resuelven:

```bash
sudo dd if=/dev/zero of=/swapfile bs=1M count=2048
sudo chmod 600 /swapfile && sudo mkswap /swapfile && sudo swapon /swapfile
echo '/swapfile swap swap defaults 0 0' | sudo tee -a /etc/fstab
```

## Reinicios

Todos los contenedores llevan `restart: unless-stopped` y Docker arranca con la máquina,
así que las tres instancias se recuperan solas. Dales 4-5 minutos antes de dar nada por
roto: son muchas JVM arrancando a la vez.

## La topología no se define aquí

Ni las colas ni los tópicos. Los declaran los microservicios como beans de Spring al
arrancar:

- `ms-vidasalud-rabbit-admin` → 3 colas, 3 DLQ, 3 exchanges y sus bindings
- `ms-vidasalud-kafka` → 2 tópicos con 3 particiones y 3 réplicas, más sus DLT

Definirlos también en `definitions.json` o en un script sería tener dos verdades: si un
argumento no coincidiera, el resultado dependería de quién llegó primero. Los detalles
están en [`mq/LEEME.md`](mq/LEEME.md) y [`kafka/LEEME.md`](kafka/LEEME.md).

## Credenciales

Nunca se versionan. Cada carpeta tiene su `.env` ignorado por git y su `.env.example`
con placeholders.

## Despliegue en AWS

El paso a paso —instancias, Security Groups, API Gateway con JWT Authorizer y CORS— está
en la guía del workspace.
