<h1 align="center">SGRest</h1>

<p align="center">
  <img src="https://img.shields.io/badge/NestJS-E0234E?logo=nestjs&logoColor=white&style=plastic" alt="NestJS" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=white&style=plastic" alt="JavaScript" />
  <img src="https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=white&style=plastic" alt="React" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?logo=css&logoColor=white&style=plastic" alt="CSS3" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white&style=plastic" alt="TypeScript" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white&style=plastic" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Prisma-2D3748?logo=prisma&logoColor=white&style=plastic" alt="Prisma" />
  <img src="https://img.shields.io/badge/Railway-0B0D0E?logo=railway&logoColor=white&style=plastic" alt="Railway" />
  <img src="https://img.shields.io/badge/Socket.IO-010101?logo=socketdotio&logoColor=white&style=plastic" alt="Socket.IO" />
</p>

<p align="center">SaaS para coordinar la operación diaria de un restaurante desde la web.
  <br />
  <a href="https://www.sgrest.app/">Ver SGRest</a>
</p>

<br />

<h2 align="center">Overview</h2>

<p align="center">SGRest reúne el menú digital, las mesas, los pedidos, la cocina, el inventario y los cobros en una plataforma web. Está pensado para que el cliente pueda consultar el menú de su mesa y para que el personal sepa qué se pidió y en qué etapa va, sin tener que pasar la información de una estación a otra.</p>

<p align="center">El proyecto tiene una interfaz web y una API separadas. Esta ficha muestra el producto y su arquitectura general; el código de ambos servicios se mantiene en repositorios privados.</p>

<br />

<h2 align="center">Features</h2>

- **Menú por QR:** consulta del menú y pedidos desde la mesa.
- **Operación de mesas y cocina:** sesiones por mesa, seguimiento de pedidos y temporizadores de preparación y servicio.
- **Inventario y caja:** control de existencias, cuentas y cobros durante la operación.
- **Acceso por rol:** vistas y permisos diferenciados para el personal y los responsables del restaurante.
- **Actualizaciones en tiempo real:** la interfaz recibe eventos del servidor para reflejar cambios operativos.
- **Suscripciones:** flujo de contratación del SaaS con Mercado Pago.

<br />

<h2 align="center">Tech Stack</h2>

<div align="center">

| Capa | Tecnología | Propósito |
|---|---|---|
| Interfaz | React, JavaScript (módulos nativos) y CSS | Pantallas para clientes y personal |
| Servidor | NestJS y TypeScript | API y lógica de operación |
| Tiempo real | Socket.IO | Actualizaciones entre servidor e interfaz |
| Datos | PostgreSQL y Prisma | Persistencia y migraciones |
| Integraciones | Brevo y Mercado Pago | Correo transaccional y cobro del SaaS |
| Producción | Railway | Alojamiento de servicios y datos |

</div>

<br />

<h2 align="center">Architecture</h2>

La interfaz React consume la API NestJS por HTTP y recibe actualizaciones con Socket.IO. El backend está dividido **horizontalmente** por áreas del negocio (por ejemplo, autenticación, mesas e inventario). **Dentro de cada módulo**, las capas de dominio, aplicación e infraestructura separan las reglas del negocio de la persistencia y las integraciones externas.

<h2 align="center">Project Structure</h2>

```
SGRest/
│
├── backend/
│   ├── prisma/
│   │   └── migrations/
│   ├── .github/
│   │   └── workflows/
│   └── src/
│      ├── shared/
│      │   ├── guards/
│      │   ├── decorators/
│      │   ├── filters/
│      │   ├── interceptors/
│      │   ├── pipes/
│      │   ├── exceptions/
│      │   └── prisma/
│      └── modules/
│         ├── auth/
│         │   ├── application/
│         │   │   └── use-cases/
│         │   ├── domain/
│         │   │   ├── entities/
│         │   │   ├── value-objects/
│         │   │   ├── services/
│         │   │   └── ports/
│         │   └── infrastructure/
│         │       ├── adapters/
│         │       ├── persistence/
│         │       └── controllers/
│         │           └── dto/
│         ├── tables/
│         ├── orders/
│         ├── kitchen/
│         ├── payments/
│         ├── inventory/
│         ├── reservations/
│         ├── analytics/
│         ├── reports/
│         ├── notifications/
│         ├── users/
│         └── feedback/
│
└── frontend/
    ├── .github/
    │   └── workflows/
    └── src/
       ├── app/
       │   └── layouts/
       ├── core/
       │   ├── api/
       │   ├── auth/
       │   ├── socket/
       │   ├── config/
       │   └── errors/
       ├── shared/
       │   ├── components/
       │   ├── hooks/
       │   ├── services/
       │   ├── styles/
       │   ├── types/
       │   ├── utils/
       │   └── constants/
       ├── orders/
       ├── tables/
       ├── kitchen/
       ├── payments/
       ├── reservations/
       ├── analytics/
       ├── reports/
       ├── inventory/
       └── admin/
           ├── pages/
           ├── components/
           ├── hooks/
           ├── services/
           └── styles/
 
```

<br />

<h2 align="center">Learnings</h2>

- Aprendí a **conectar dos servicios independientes**, del frontend al backend, usando una API para las solicitudes y eventos para las actualizaciones en vivo.
- Apliqué **arquitectura modular en dos direcciones**: por funciones del restaurante y, dentro de cada función, por responsabilidades. Eso me ayudó a ubicar qué reglas van en el dominio, qué acciones coordina la aplicación y qué integraciones quedan en infraestructura.
- Aprendí a **desplegar en producción** con frontend y backend separados y a distinguir su configuración de la que uso en desarrollo.

<br />

<h2 align="center">Screenshot</h2>

<p align="center">
  <img width="960" alt="Página principal de SGRest" src="https://github.com/user-attachments/assets/c2e48dfb-33d9-4d67-8430-117d8e49dac3" />
</p>
