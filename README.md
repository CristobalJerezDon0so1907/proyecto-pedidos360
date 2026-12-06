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
