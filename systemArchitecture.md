# SystemArchitecture.md


## 1. Frontend Stack

### Framework & Tools
- **Next.js (React)** – Provides a modern, responsive interface with server-side rendering and progressive web app (PWA) capabilities.  
- **Tailwind CSS** – For fast, consistent, and mobile-first UI design.  
- **React Query / TanStack Query** – Handles server state, caching, and synchronization efficiently.  
- **IndexedDB (via Dexie or idb)** – Supports offline-first behavior for recording sales when internet connectivity is unavailable.  
- **Socket.IO client** – Enables real-time inventory and sales updates.  



## 2. Backend Stack

### Framework & Services
- **Node.js + NestJS (TypeScript)** – Handles REST API requests and real-time communication through WebSockets.  
- **RESTful API + WebSocket (Socket.IO)** – Provides both standard CRUD operations and real-time updates for inventory and sales.  
- **Redis** – Used for caching, pub/sub messaging between backend instances, and background job queues (via BullMQ).  
- **S3-compatible Object Storage** – Stores product images and generated reports.  





## 3. Database Stack

Core Database
- **PostgreSQL** – Chosen for its ACID compliance, strong relational modeling, and transactional reliability for sales and stock operations.  

### Schema Highlights
Core tables include:
- **users**, **shops**, **products**, **stock_levels**, **sales**, and **sale_items**  
Each sale transaction runs inside a database transaction to prevent race conditions and maintain inventory accuracy.

### Supporting Systems
- **Redis** (in-memory) – For fast caching, distributed locks, and real-time event publishing.  
- **S3 (Object Storage)** – For images, exports, and report files.



## 4. Component Communication

| Interaction | Communication Type | Description |
|--------------|--------------------|--------------|
| **Frontend → Backend (HTTP)** | REST API | CRUD operations for authentication, product, sales, and reports. |
| **Frontend ↔ Backend (Realtime)** | WebSocket / Socket.IO | Live updates for stock changes, alerts, and multi-user synchronization. |
| **Backend → Database** | SQL via ORM (Prisma or TypeORM) | Transactional operations for data consistency. |
| **Backend ↔ Redis** | Pub/Sub & Job Queue | Event notifications, cache management, and background task dispatch. |
| **Backend → S3 Storage** | API Calls | Upload and retrieval of images and generated reports. |

---

## 5. Technical Feasibility

This architecture is **technically feasible** and scalable for several reasons:

1. **Cost-Efficient & Simple to Deploy**  
   - Uses open-source technologies (React, Node.js, PostgreSQL).  
   - Supports containerized deployment (Docker) on AWS, GCP, or DigitalOcean.  

2. **Scalable and Maintainable**  
   - Clear separation of concerns between frontend, backend, and database.  
   - Horizontal scalability supported by Redis pub/sub and stateless API design.  

3. **Reliable for Real-Time Use**  
   - WebSockets + Redis ensure low-latency updates for multi-user environments.  
   - Postgres transactions maintain data integrity during concurrent sales.  

4. **Offline Capability for Business Continuity**  
   - IndexedDB allows uninterrupted sales during internet downtime.  
   - Sync mechanisms ensure eventual consistency when reconnected.  

5. **Security and Extensibility** 
   - JWT-based authentication and role-based access control.  
   - Easily extendable to integrate external services (payments, accounting, or analytics).




