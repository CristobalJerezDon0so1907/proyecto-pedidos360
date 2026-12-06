# Pedidos360

Proyecto del ramo **Desarrollo Cloud Native (DSY1107)** – Duoc UC, sección 007D.

Pedidos360 es un sistema de gestión de pedidos construido con una arquitectura de **microservicios**. Un cliente hace un pedido desde el frontend y el sistema valida el stock, registra la orden, el pago y el despacho. Los servicios se comunican por HTTP (orquestados por un BFF) y de forma asíncrona mediante **RabbitMQ**.

## Arquitectura

```
Frontend (Angular + MSAL / Azure AD)
        │
        ▼
API Gateway (AWS)  ──►  BFF (Spring Boot, puerto 8080)
                          │  valida JWT de Azure AD
                          │  orquesta el checkout
        ┌─────────────────┼──────────────────┬──────────────────┐
        ▼                 ▼                  ▼                  ▼
  order-service     inventory-service  shipment-service   payment-service
     (8081)             (8082)             (8083)              (8084)
        │                 │                  │                  │
     MySQL             MySQL              MySQL              MySQL
   db_orders        db_inventory       db_shipment        db_payment
        │                 ▲                  ▲
        └──── RabbitMQ (clúster de 2 nodos) ─┘
              exchange de órdenes + DLX / DLQ
```

### Flujo de un checkout

1. El usuario inicia sesión en el frontend con su cuenta de **Microsoft (Azure AD)**.
2. El frontend envía el pedido al **BFF** con el token JWT.
3. El BFF consulta a **inventory-service** si hay stock.
4. Si hay stock, crea la orden en **order-service**.
5. Con el id de la orden, crea el despacho en **shipment-service**.
6. **order-service** publica eventos en RabbitMQ, que consumen inventario y despacho. Los mensajes que fallan después de 3 reintentos se envían a la **Dead Letter Queue** (`orders.dlq`).

## Tecnologías

| Capa | Tecnología |
|------|------------|
| Frontend | Angular 22, MSAL (Microsoft Authentication Library) |
| BFF | Spring Boot 3.2, Spring WebFlux (WebClient), Spring Security OAuth2 Resource Server |
| Microservicios | Java 17, Spring Boot 3.2, Spring Data JPA, Spring AMQP |
| Mensajería | RabbitMQ 3.12 (clúster de 2 nodos, DLX/DLQ, reintentos con backoff) |
| Bases de datos | MySQL 8.0 (una base por microservicio) |
| Contenedores | Docker, Docker Compose |
| Nube | AWS (EC2, API Gateway) y Azure AD (autenticación) |

## Estructura del repositorio

```
proyecto-pedidos360/
├── backend/
│   ├── order/        # Microservicio de órdenes (productor RabbitMQ)
│   ├── inventory/    # Microservicio de inventario (consumidor)
│   ├── shipment/     # Microservicio de despachos (consumidor)
│   └── payment/      # Microservicio de pagos
├── bff/              # Backend For Frontend: seguridad y orquestación
├── frontend/         # Aplicación Angular
├── docker-compose.yml
└── rabbitmq.conf     # Configuración del clúster RabbitMQ
```
## Requisitos

- Docker y Docker Compose
- Java 17 y Maven (solo para compilar los servicios fuera de Docker)
- Node.js y Angular CLI (para el frontend)

## Cómo ejecutar el proyecto

### 1. Backend (microservicios, bases de datos y RabbitMQ)

Desde la raíz del repositorio:

```bash
docker compose up -d --build
```

Para ver los contenedores levantados:

```bash
docker compose ps
```

Para detener todo:

```bash
docker compose down
```

### 2. Frontend

```bash
cd frontend
npm install
npm start
```

La aplicación queda disponible en `http://localhost:4200`. La URL del backend se configura en `frontend/src/environments/environment.ts` (`apiBaseUrl`).

## Servicios y puertos

| Servicio | Puerto | Descripción |
|----------|--------|-------------|
| bff-service | 8080 | Punto de entrada del backend |
| order-service | 8081 | Órdenes |
| inventory-service | 8082 | Inventario |
| shipment-service | 8083 | Despachos |
| payment-service | 8084 | Pagos |
| rabbitmq-1 | 5672 / 15672 | Nodo 1 (AMQP / panel web) |
| rabbitmq-2 | 5673 / 15673 | Nodo 2 (AMQP / panel web) |
| order-db | 3307 | MySQL `db_orders` |
| inventory-db | 3308 | MySQL `db_inventory` |
| shipment-db | 3309 | MySQL `db_shipment` |
| payment-db | 3310 | MySQL `db_payment` |

Panel de RabbitMQ: `http://localhost:15672` (usuario y contraseña definidos en `docker-compose.yml`).

## Endpoints principales

| Método | Ruta | Servicio |
|--------|------|----------|
| POST | `/api/bff/checkout` | BFF – procesa un pedido completo (requiere token) |
| POST | `/api/orders` | order-service – crea una orden |
| POST | `/api/orders/messages/send` | order-service – publica un mensaje en RabbitMQ |
| POST | `/api/admin/queues` | order-service – crea una cola |
| DELETE | `/api/admin/queues/{queueName}` | order-service – elimina una cola |
| GET | `/api/inventory/{productId}` | inventory-service – consulta stock |
| POST | `/api/shipment` | shipment-service – crea un despacho |
| GET | `/api/shipment/order/{orderId}` | shipment-service – despacho de una orden |
| POST | `/api/payments` | payment-service – registra un pago |

## Despliegue en la nube

- Los microservicios se despliegan con Docker en instancias **AWS EC2** (AWS Academy Learner Lab).
- El acceso desde el frontend pasa por **AWS API Gateway**.
- La autenticación se hace con **Azure AD**: el frontend obtiene el token con MSAL y el BFF lo valida como OAuth2 Resource Server.

## Integrantes

- Andrés Vargas
- Óscar Rocha
- Cristóbal Jerez

Profesor: Claudio Arturo Gálvez Contreras
