# 🐾 Ecosistema Veterinaria & Tienda de Mascotas

> Solución empresarial en **C# .NET 8** que demuestra la aplicación práctica de **Clean Architecture**, **DDD**, **Event-Driven Architecture** y **Patrones de Diseño GoF**.

---

## 📁 Estructura del Repositorio

```text
Evaluacion_2/
├── TiendaMascotas/          # Consola interactiva — OOP, Patrones GoF y DDD
│   ├── Business/            # Dominio (Entidades, Value Objects, Agregados, Eventos)
│   ├── Application/         # Casos de uso desacoplados
│   ├── Presentation/        # Interfaz de consola
│   ├── Technology/          # Repositorios en memoria y adaptadores
│   └── Program.cs
│
└── Veterinaria/             # Ecosistema de 11 microservicios
    ├── SharedKernel/        # Contratos compartidos (Caché, Event Bus)
    ├── ms-clientes/         # Puerto 8081 · PostgreSQL
    ├── ms-mascotas/         # Puerto 8082 · PostgreSQL
    ├── ms-citas/            # Puerto 8083 · PostgreSQL
    ├── ms-veterinaria/      # Puerto 8084 · PostgreSQL
    ├── ms-bano/             # Puerto 8085 · PostgreSQL
    ├── ms-productos/        # Puerto 8086 · MongoDB
    ├── ms-ventas/           # Puerto 8087 · PostgreSQL
    ├── ms-pagos/            # Puerto 8088 · PostgreSQL
    ├── ms-facturacion/      # Puerto 8089 · PostgreSQL
    ├── ms-notificaciones/   # Puerto 8090 · Redis + Kafka
    ├── ms-historial/        # Puerto 8091 · PostgreSQL
    └── infrastructure/
        └── docker-compose.yml
```

---

## 🏛️ Proyecto 1 — Microservicios (`Veterinaria`)

Arquitectura distribuida orientada a eventos (**EDA**). Cada microservicio vive en su propio **Bounded Context** con base de datos aislada (*Database-per-Service*).

### Topología del sistema

| Microservicio | Puerto | Base de datos | Responsabilidad | Patrón destacado |
|---|---|---|---|---|
| `ms-clientes` | `8081` | PostgreSQL | Registro de dueños y datos de contacto | **Abstract Factory** |
| `ms-mascotas` | `8082` | PostgreSQL | Ciclo de vida y datos de mascotas | Entidades de dominio ricas |
| `ms-citas` | `8083` | PostgreSQL | Agendamiento de consultas médicas | Eventos de integración asíncronos |
| `ms-veterinaria` | `8084` | PostgreSQL | Personal médico, especialidades y horarios | Validación de reglas en el dominio |
| `ms-bano` | `8085` | PostgreSQL | Citas estéticas y tratamientos | **State Machine** |
| `ms-productos` | `8086` | MongoDB | Inventario y catálogo de productos | Base de datos documental NoSQL |
| `ms-ventas` | `8087` | PostgreSQL | Registro de ventas y transacciones | Use Cases desacoplados |
| `ms-pagos` | `8088` | PostgreSQL | Procesamiento de cobros | **Strategy** para métodos de pago |
| `ms-facturacion` | `8089` | PostgreSQL | Documentos fiscales y recibos | Publicación de eventos de dominio |
| `ms-notificaciones` | `8090` | Redis | Alertas a clientes por eventos | Consumidor Kafka |
| `ms-historial` | `8091` | PostgreSQL | Fichas médicas e intervenciones | **Memento** — historial inmutable |

### Infraestructura Docker

| Componente | Rol |
|---|---|
| **Apache Kafka + Zookeeper** | Mensajería asíncrona entre microservicios |
| **PostgreSQL** | 9 bases de datos aisladas (una por servicio) |
| **MongoDB** | Almacenamiento flexible para catálogo de productos |
| **Redis** | Caché de sesiones y estados temporales |

---

## 🎨 Proyecto 2 — Demo OOP & Patrones (`TiendaMascotas`)

Aplicación de consola interactiva que funciona como laboratorio de patrones de diseño GoF, modelada con DDD y Clean Architecture.

### Patrones implementados

| # | Patrón | Dónde se aplica |
|---|---|---|
| 1 | **Factory Method** | `CreadorMascota` → `CreadorPerro`, `CreadorGato`, etc. |
| 2 | **Abstract Factory** | `IFactoryCliente` para distintos perfiles de usuario |
| 3 | **Builder** | `IServicioBuilder` para construir servicios de estética paso a paso |
| 4 | **Observer** | Clientes suscritos que reciben notificaciones del `GestorServicios` |
| 5 | **State** | Ciclo `Pendiente → En Proceso → Finalizado` sin condicionales |
| 6 | **Memento** | Capturas de estado en `ServicioMemento` para auditoría y restauración |
| 7 | **Strategy** | `PagoTarjeta`, `PagoEfectivo`, `PagoTransferencia` intercambiables en runtime |

---

## 🚀 Guía de inicio rápido

### Requisitos

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- [Docker & Docker Compose](https://www.docker.com/)

---

### 🐳 Levantar los microservicios

```bash
# 1. Ir al directorio de infraestructura
cd Veterinaria/infrastructure

# 2. Construir y levantar todos los contenedores
docker-compose up -d --build

# 3. Verificar que todos los servicios estén corriendo
docker-compose ps

# 4. Probar el health check de un servicio
curl http://localhost:8081/health

# 5. Bajar el entorno
docker-compose down
```

#### Documentación Swagger por servicio

Una vez levantados los contenedores, cada microservicio expone su propia UI de Swagger:

| Servicio | URL |
|---|---|
| Clientes | http://localhost:8081/swagger |
| Mascotas | http://localhost:8082/swagger |
| Citas | http://localhost:8083/swagger |
| Veterinaria | http://localhost:8084/swagger |
| Baño | http://localhost:8085/swagger |
| Productos | http://localhost:8086/swagger |
| Ventas | http://localhost:8087/swagger |
| Pagos | http://localhost:8088/swagger |
| Facturación | http://localhost:8089/swagger |
| Notificaciones | http://localhost:8090/swagger |
| Historial | http://localhost:8091/swagger |

---

### 💻 Ejecutar la consola interactiva

```bash
cd TiendaMascotas
dotnet build
dotnet run
```

Desde la consola podrás: registrar clientes, crear mascotas con fábricas, construir servicios con el Builder, avanzar estados (State), y observar en tiempo real los Mementos y notificaciones del sistema.

---

## 📐 Principios arquitectónicos

- **Dominio aislado** — el core de dominio no tiene referencias a frameworks de persistencia, bases de datos ni librerías HTTP.
- **Inversión de dependencias (DIP)** — todas las interfaces son declaradas por el dominio y resueltas por el contenedor de DI de ASP.NET Core.
- **Casos de uso atómicos (SRP)** — cada acción del sistema tiene su propia clase `UseCase` dedicada (`RegistrarClienteUseCase`, etc.).
- **DTOs y mapeadores** — las entidades del dominio nunca se exponen directamente en la API; se usan objetos de transferencia específicos.
