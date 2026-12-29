# TramoOps — Warehouse Operations Management

**Project showcase · Python · Flask · SQLite**

TramoOps is a warehouse management prototype developed as my CS50x final project, inspired by three years of experience in warehouse and e-commerce operations in Argentina.

> **Resumen en español:** TramoOps centraliza inventario, preparación de pedidos, despachos e incidencias. El objetivo es representar problemas reales de operación logística mediante una aplicación web con una base de datos relacional.

![Dashboard running with demonstration data](01-dashboard.png)

## The problem

Warehouse teams often need to coordinate incoming orders, stock availability, preparation priorities and exceptions at the same time. A stock discrepancy or a damaged item can interrupt the preparation process and create communication problems between the warehouse and after-sales staff.

I designed TramoOps to model those workflows in one system.

## Core workflows

| Module | Function |
|---|---|
| Inventory | Tracks physical, reserved and available units by storage location. |
| Order intake | Receives simulated marketplace orders through an API and allocates available stock. |
| Preparation | Organizes Flex and Colecta queues, dispatch dates and item-level picking. |
| Dispatch | Updates the order status and inventory through database transactions. |
| After-sales | Records and resolves incidents, with stock adjustments or replacement when needed. |

### Inventory and stock reservation

![Inventory screen with physical, reserved and available stock](02-inventory.png)

### Preparation and dispatch scheduling

![Preparation queues grouped by shipping method](03-preparation-queues.png)

### Order preparation

![Order details and picking checklist with sample products](04-order-picking.png)

### Incident management

![After-sales queue with a demonstration incident](05-incident-management.png)

All screenshots show the actual application running locally with fictional products and orders. No customer or employer data is shown.

## Technical overview

- **Backend:** Python and Flask, with session-based authentication and API-key validation.
- **Database:** SQLite, relational tables, constraints, foreign keys and parameterized queries.
- **Business logic:** atomic stock reservation and release, partial-failure rollback, order-state transitions and dispatch scheduling.
- **Frontend:** Jinja templates, HTML, CSS, JavaScript and Bootstrap.
- **Testing:** the reviewed post-submission version passed 19 integration tests and seven scheduling checks on Linux/Python 3.12. The integration tests cover authentication, API validation, inventory consistency, dispatch, cancellation and incident resolution.

## Project scope

This is a functional prototype, not a production-ready warehouse management system. Marketplace orders are simulated; live marketplace integrations, official shipping labels, account isolation, role-based permissions and multi-operator production validation remain outside the current scope.

The source code and database are maintained separately in a private repository. This public repository contains documentation and screenshots only.

## My contribution

I defined the operational requirements and workflow from my previous professional experience, implemented and tested the project during CS50x, and worked with ChatGPT for technical guidance, code assistance, troubleshooting and documentation. The post-submission revision added AI-assisted integration testing, validation improvements and installation documentation.
