# Infra Compose

Colección de configuraciones Docker Compose para servicios de infraestructura en desarrollo local.

## Servicios Disponibles

### Base de Datos
- **PostgreSQL**: `database/postgresql/dev/`
- **MySQL**: `database/mysql/dev/`
- **MongoDB**: `database/mongodb/dev/`
- **Redis**: `cache/redis/dev/`
- **Elasticsearch**: `search/elasticsearch/dev/`
- **Cassandra**: `database/cassandra/dev/`
- **TimescaleDB**: `database/timescaledb/dev/`
- **EventStore**: `database/eventstore/dev/`
- **Milvus**: `database/milvus/dev/`

### Colas de Mensajes
- **RabbitMQ**: `queue/rabbitmq/dev/`
- **Kafka**: `queue/kafka/dev/` (con AKHQ para gestión)

### Monitoreo y Observabilidad
- **Prometheus**: `monitoring/prometheus/dev/`
- **Grafana**: `monitoring/grafana/dev/`
- **OpenTelemetry Collector**: `monitoring/opentelemetry/dev/`
- **Jaeger**: `monitoring/jaeger/dev/`
- **Zipkin**: `monitoring/zipkin/dev/`
- **Alertmanager**: `monitoring/alertmanager/dev/`
- **Statuspage**: `monitoring/statuspage/dev/`

### Email
- **Mailpit**: `email/mailpit/dev/`

## Uso

### Iniciar un servicio
```bash
cd [categoria]/[servicio]/dev/
docker-compose up -d
```

### Ejemplos

#### Iniciar PostgreSQL
```bash
cd database/postgresql/dev/
docker-compose up -d
```

#### Iniciar Kafka con AKHQ
```bash
cd queue/kafka/dev/
docker-compose up -d
```

#### Iniciar stack de monitoreo
```bash
# Prometheus
cd monitoring/prometheus/dev/
docker-compose up -d

# Grafana
cd monitoring/grafana/dev/
docker-compose up -d

# OpenTelemetry
cd monitoring/opentelemetry/dev/
docker-compose up -d
```

## Puertos por Servicio

### Base de Datos
- PostgreSQL: `5432`
- MySQL: `3306`
- MongoDB: `27017`
- Redis: `6379`
- Elasticsearch: `9200` (HTTP), `9300` (Transport)
- Kibana: `5601`

### Colas
- RabbitMQ: `5672` (AMQP), `15672` (Management)
- Kafka: `9092` (External), `19092` (Internal)
- AKHQ: `3000`

### Monitoreo
- Prometheus: `9090`
- Grafana: `3001`
- OpenTelemetry: `4317` (gRPC), `4318` (HTTP), `8888` (Metrics)
- Jaeger: `16686` (UI), `14268` (HTTP), `14250` (gRPC), `6831` (UDP)
- Zipkin: `9411`
- Alertmanager: `9093`
- Statuspage: `8000`

### Email
- Mailpit: `1025` (SMTP), `8025` (Web UI)

## Características

- **Sin networks**: Todos los servicios están configurados para uso local sin networks personalizadas
- **Health checks**: Cada servicio incluye health checks para monitoreo
- **Volúmenes persistentes**: Los datos se mantienen entre reinicios
- **Configuraciones de desarrollo**: Optimizadas para desarrollo local
- **Puertos estándar**: Usa los puertos estándar de cada servicio

## Notas

- Los servicios están configurados para desarrollo local
- No se incluyen configuraciones de seguridad para producción
- Los volúmenes usan `driver: local` para persistencia
- Todos los servicios incluyen `restart: unless-stopped` 