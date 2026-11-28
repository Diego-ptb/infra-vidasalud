# infra-vidasalud

Infraestructura como código del caso **VidaSalud** · DSY1107 Desarrollo Cloud Native I.

No contiene código de aplicación: solo los archivos que describen cómo se despliega el
sistema.

```
infra/
├─ apps/     → compose de las aplicaciones: RabbitMQ en clúster + BFF + microservicios
├─ mq/       → configuración del broker (definiciones, política HA, script de clúster)
└─ kafka/    → compose de la plataforma de streaming: Zookeeper + brokers + Kafka UI
```

Son **dos composes** para poder levantar y apagar el streaming por separado: son 7
contenedores con bastante memoria y, mientras se trabaja en el dominio, no hacen falta.
El de Kafka se engancha a la red que crea el de aplicaciones, así que ese va primero.

## apps/ — las aplicaciones

Un solo `docker compose up -d --build` levanta ocho contenedores en una red privada:

| Servicio | Puerto | Expuesto al exterior | Rol |
|---|---|---|---|
| `rabbit1` | 5672 / 15672 | Solo para la demo | Nodo 1 del clúster |
| `rabbit2` | 5673 / 15673 | Solo para la demo | Nodo 2 del clúster |
| `bff` | 8080 | **Sí**, único punto de entrada | Valida el JWT y enruta |
| `appointments` | 8081 | No | Atenciones, tickets, reportería y auditoría |
| `catalog` | 8082 | No | Prestaciones, boxes y cupos |
| `notifications` | 8091 | No | Redacta y envía los avisos al paciente |
| `rabbit-admin` | 8090 | No | Mensajería: topología, productor, consumidores y API |
| `kafka-svc` | 8092 | No | Streaming: tópicos, productor, consumidores y API |

Que los microservicios no publiquen puerto es intencional: obliga a que todo el tráfico
pase por el BFF, que es quien valida el JWT. Además exigen la cabecera
`X-Internal-Key`, así que tampoco sirve alcanzarlos desde dentro de la red sin la clave.

### Uso

Los repositorios de código se clonan aparte:

```bash
git clone https://github.com/Diego-ptb/ms-vidasalud-bff.git
git clone https://github.com/Diego-ptb/ms-vidasalud-appointments.git
git clone https://github.com/Diego-ptb/ms-vidasalud-catalog.git
git clone https://github.com/Diego-ptb/ms-vidasalud-notifications.git
git clone https://github.com/Diego-ptb/ms-vidasalud-rabbit-admin.git
git clone https://github.com/Diego-ptb/ms-vidasalud-kafka.git
git clone https://github.com/Diego-ptb/infra-vidasalud.git
```

Luego:

```bash
cd infra-vidasalud/apps
cp .env.example .env
nano .env                    # completa credenciales y REPOS_PATH
docker compose up -d --build
../mq/unir-cluster.sh        # una sola vez: une rabbit2 al clúster

cd ../kafka
docker compose up -d         # Zookeeper, brokers y Kafka UI
```

`REPOS_PATH` indica dónde están los repos de código:

| Dónde | Valor |
|---|---|
| Tu PC, con los repos hermanos de `infra/` | déjalo sin definir (usa `../..`) |
| EC2, con los repos en el home | `REPOS_PATH=/home/ec2-user` |

### Memoria

Las aplicaciones son 8 contenedores, 6 de ellos JVM: no caben en una `t2.micro` de 1 GB.
Usa al menos **t3.small (2 GB)**; con 4 GB (`t3.medium`) van holgadas.

**Kafka no cabe encima de eso.** Sus 7 contenedores, aun con el heap acotado, piden unos
2,5 GB más. Levántalo en una EC2 aparte como propone el caso, usa una instancia mayor, o
durante la demostración apaga RabbitMQ mientras muestras Kafka y al revés. El detalle
está en [`kafka/LEEME.md`](kafka/LEEME.md).

Si la instancia es pequeña, limita cada JVM añadiendo al servicio:

```yaml
    environment:
      JAVA_TOOL_OPTIONS: -XX:MaxRAMPercentage=50
```

### Verificar

```bash
docker compose ps
curl http://localhost:8080/actuator/health          # {"status":"UP"}
curl -o /dev/null -w "%{http_code}\n" \
     http://localhost:8080/api/me                   # 401, sin token
docker exec rabbit1 rabbitmqctl cluster_status      # dos nodos en Running Nodes
docker exec kafka1 kafka-topics --bootstrap-server kafka1:29092 --list
```

## mq/ — configuración del broker

Los nodos se definen en `apps/compose.yml`; esta carpeta tiene lo que montan:

| Archivo | Para qué |
|---|---|
| `rabbitmq.conf` | Carga `definitions.json` al arrancar |
| `definitions.json` | Usuario `admin`, permisos y la política de alta disponibilidad |
| `unir-cluster.sh` | Une `rabbit2` al clúster de `rabbit1` |
| `LEEME.md` | Topología de colas y cómo comprobar el clúster |

Las colas, exchanges y bindings **no** están en `definitions.json`: los declara
`ms-vidasalud-rabbit-admin` como beans de Spring AMQP. El detalle del por qué está en
[`mq/LEEME.md`](mq/LEEME.md).

## kafka/ — la plataforma de streaming

3 Zookeeper, 3 brokers y Kafka UI. Los tópicos **no** se crean aquí: los declara
`ms-vidasalud-kafka` como beans al arrancar, igual que el servicio de mensajería declara
las colas. Definirlos en los dos sitios sería tener dos verdades.

El detalle —memoria, puertos, por qué 3 particiones y 3 réplicas— está en
[`kafka/LEEME.md`](kafka/LEEME.md).

## Credenciales

Nunca se versionan. `apps/.env` está ignorado por git; `apps/.env.example` es la
plantilla con placeholders.

## Despliegue en AWS

El paso a paso completo —EC2, Security Groups, API Gateway con JWT Authorizer y CORS—
está en la guía `docs/DESPLIEGUE-AWS.md` del workspace.
