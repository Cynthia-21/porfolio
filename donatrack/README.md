# DonaTrack

Sistema de gestión y trazabilidad de donaciones: conecta donantes con entidades y permite seguir cada donación desde que se carga hasta que se entrega. Está armado como microservicios en Java 21 y Spring Boot, con un front web aparte.

Trabajo Práctico Anual — Diseño de Sistemas de Información, UTN FRBA (2026). Proyecto grupal de 8 integrantes.

**Código:** [Backend](https://github.com/Cynthia-21/TP-ANUAL-DISENIO-BACKEND-2026) · [Frontend](https://github.com/Cynthia-21/TP-ANUAL-DISENIO-FRONTEND-2026)

## Qué hace

- **Donantes**: cargan donaciones, siguen su estado y el recorrido del camión en un mapa en vivo, y suman misiones e insignias.
- **Entidades**: publican campañas y necesidades, y registran las recepciones.
- **Administración**: asigna donaciones a necesidades, importa datos por CSV y gestiona los despachos.
- **Avisos automáticos** por email, SMS, WhatsApp y Discord.

## Mi rol en el proyecto

Me enfoqué en el **servicio de notificaciones** y en el **front**:

- **Notificaciones**
  - Envíos reales por Gmail (SMTP), Discord (webhook) y Twilio (SMS y WhatsApp). Cada canal es una implementación intercambiable, con los patrones Strategy, Factory Method y Template Method.
  - Consumo de pedidos desde una cola de RabbitMQ, además de la API REST.
  - Persistencia del historial en PostgreSQL.
  - Servidor gRPC que transmite los cambios de estado en tiempo real.
  - Observabilidad: métricas, trazas y logs con Prometheus, Grafana, Zipkin y Loki, más alertas y límite de solicitudes.
- **Front**: primera versión de la aplicación web, con el sistema visual, las pantallas de donante y entidad, y el ingreso con Google del lado del cliente.
- **Incentivos**: versión inicial del servicio de misiones, insignias y categorías de donante.

El resto del equipo desarrolló donaciones, logística y autenticación, y continuó la evolución de incentivos y del front.

## Arquitectura

```mermaid
flowchart LR
    F[Front<br/>Spring Boot + Thymeleaf] --> A[Autenticación]
    F --> D[Donaciones]
    F --> I[Incentivos]
    F --> L[Logística]
    F --> N[Notificaciones]
    D --> Q[[RabbitMQ]]
    I --> Q
    Q --> N
    N --> C[Gmail · Discord · Twilio]
```

Cada servicio guarda sus propios datos: Logística usa MongoDB, y Autenticación, Donaciones, Incentivos y Notificaciones usan PostgreSQL. Un broker comunica Logística con un servicio de logística externa.

## Stack

- **Backend:** Java 21, Spring Boot 3, Spring Data JPA, gRPC, RabbitMQ
- **Frontend:** Thymeleaf, HTML, CSS y JavaScript
- **Bases de datos:** PostgreSQL, MongoDB
- **Observabilidad:** Prometheus, Grafana, Zipkin, Loki
- **Infraestructura:** Docker Compose, Azure

## Uso

Los pasos para levantarlo están en el README de cada repositorio. El backend arranca desde la carpeta `donatrack`:

```bash
docker compose up --build
```
