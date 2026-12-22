<p align="center">
  <img src="assets/banner.svg" alt="Facundo Soria · Backend Developer · Java, Spring Boot, IA aplicada · Córdoba, Argentina" width="100%">
</p>

<p align="center">
  <a href="mailto:facundo.cba2@gmail.com">facundo.cba2@gmail.com</a> ·
  <a href="https://www.linkedin.com/in/fsoria-molina">LinkedIn</a>
</p>

## Sobre mí

Soy Facundo, programador backend de Córdoba. Estoy terminando la Tecnicatura Universitaria en Programación en la UTN FRC.

Programo sobre todo en Java con Spring Boot. En 2026 lideré técnicamente al equipo que construyó el servicio de IA de AulaQuest, una plataforma educativa de la facultad: la única puerta de la plataforma a los modelos de lenguaje, con un modelo por función, claves de los proveedores en Vault y control del costo de cada llamada. También armé Skill Hub, el catálogo de convenciones que usaban sus equipos y sus agentes de IA.

Además me ocupo de lo que viene después de escribir el código, que es armar los contenedores, desplegar y dejar métricas y trazas para poder ver qué pasa cuando algo falla. Esa parte la hice en AulaQuest, en Codemon, con el equipo de la facultad, y en MU Dynasty, un proyecto mío.

## Proyectos

### [AulaQuest · servicio de IA](https://github.com/facundosoria/aulaquest)

<p>
  <a href="https://github.com/facundosoria/aulaquest"><img src="assets/aulaquest-modelos.gif" alt="AI Gateway de AulaQuest: el admin elige el modelo del tutor, lo prueba contra el proveedor y suma un modelo de respaldo" width="640"></a>
  <br>
  <sub>Modelos por función con respaldo, en un entorno local. La prueba contra el proveedor es real; los demás datos son de demo.</sub>
</p>

Es el servicio de IA de AulaQuest, una plataforma educativa de la facultad hecha por varios equipos. Todas las funciones de IA de la plataforma pasan por este servicio, que decide qué modelo usar, con qué clave, cuánto cuesta y qué hacer si el proveedor no responde.

Cada función (tutor, evaluadores, generadores, agente, moderación, búsqueda en el material) tiene su propio modelo, que la organización define y un curso puede reemplazar, con modelos de respaldo. Las claves de los proveedores se cargan desde la web y se guardan en Vault: la base solo tiene la referencia y se rotan sin cortar el servicio.

Lideré técnicamente al equipo que lo construyó. Diseñé e implementé el generador de evaluaciones; el evaluador, el tutor con RAG, el cuaderno del alumno, el agente del curso y la moderación los construimos en equipo. También estuve a cargo de la infraestructura y los despliegues de todo el proyecto. Nos organizamos con Scrum y Taiga.

`Java 21` `Spring Boot` `Arquitectura hexagonal` `Kafka` `PostgreSQL` `pgvector` `Vault` `LangChain4j` `OpenAPI` `AsyncAPI` `Docker Compose` `Prometheus` `Angular`

[Ver el repositorio](https://github.com/facundosoria/aulaquest)

### [Skill Hub](https://github.com/facundosoria/skillhub)

<p>
  <a href="https://github.com/facundosoria/skillhub"><img src="assets/skillhub-catalogo.gif" alt="El catálogo de Skill Hub con las convenciones cargadas: se busca ProblemDetail y se abre la convención de Java con la regla, el motivo y el código de ejemplo" width="640"></a>
  <br>
  <sub>El catálogo con las convenciones cargadas: búsqueda y detalle de una regla. Instancia local con datos de demo.</sub>
</p>

Es un catálogo de convenciones de ingeniería para equipos que programan con agentes de IA, y lo usaron los equipos de AulaQuest. Tiene dos caras sobre los mismos datos: una web para buscar, escribir y revisar las convenciones, y un servidor MCP al que se conecta el agente del IDE para consultarlas antes de escribir código y proponer cambios.

Lo empecé yo en Next.js y lo migré a Spring Boot y Angular. Escribí el servidor MCP, la búsqueda full-text, las sesiones y las API keys, la API, el front y las salas donde los agentes de distintos equipos acuerdan contratos. Después tres compañeros sumaron OAuth con Ory Hydra, el mapa de dependencias y el monitoreo de infraestructura.

`Java 21` `Spring Boot 3.4` `MCP (JSON-RPC)` `PostgreSQL 16` `Full-text search` `Flyway` `Ory Hydra` `OAuth 2.1` `SSE` `Angular 22` `Tailwind CSS` `Caddy` `Docker Compose` `Testcontainers` `Vitest`

[Ver el repositorio](https://github.com/facundosoria/skillhub)

### [Codemon TCG](https://github.com/facundosoria/codemon-tcg)

<p>
  <a href="https://github.com/facundosoria/codemon-tcg"><img src="assets/codemon-jugabilidad.gif" alt="Partida de Codemon TCG contra el bot: el jugador baja una carta, asigna energía y ataca; el rival queda KO y contraataca" width="640"></a>
</p>

Es un juego de cartas coleccionables online. Lo hicimos en equipo para Programación III, en la UTN FRC, durante 2026.

Las partidas son en tiempo real. Cada jugada entra por REST, el servidor la valida con el motor de reglas y el cambio les llega a los dos jugadores por WebSocket. Se puede jugar contra un bot, en una sala privada con código o en la clasificatoria, que empareja por ELO.

Yo trabajé sobre todo en backend e infraestructura. Armé la observabilidad con Prometheus, Grafana, Tempo y cAdvisor. También hice las sesiones y la autenticación (JWT, login con Google, verificación por correo, doble factor ante una IP nueva y recuperación de contraseña), los pagos con Mercado Pago en modo de prueba y el despliegue en el servidor del equipo.

También apoyé al equipo con las pruebas de punta a punta y la documentación, y me ocupé de las correcciones posteriores a la entrega.

`Java 21` `Spring Boot 3.3` `Spring Security` `OAuth2` `JWT` `WebSocket + STOMP` `PostgreSQL 16` `Flyway` `Redis 7` `MinIO` `Mercado Pago` `Angular 21` `TypeScript` `Tailwind CSS` `Nginx` `Docker Compose` `Prometheus` `Grafana` `Tempo` `OpenTelemetry` `cAdvisor` `JUnit 5` `Mockito` `JaCoCo` `Karma` `Jasmine` `Playwright`

[Ver el repositorio](https://github.com/facundosoria/codemon-tcg)

### [MU Dynasty](https://github.com/facundosoria/mu-dynasty)

<p>
  <a href="https://github.com/facundosoria/mu-dynasty"><img src="assets/mu-juego.gif" alt="Un personaje de nivel 400 pelea en el servidor local de MU Dynasty" width="640"></a>
  <br>
  <sub>En el juego, sobre mi servidor local. Captura del cliente original de MU Online, © Webzen. Sin afiliación.</sub>
</p>

Es un proyecto personal. Me gustan los videojuegos y elegí MU Online porque me recordaba a mi infancia: quería levantar mi propio servidor y administrarlo. Es un juego con muchos problemas de seguridad, y eso me llevó a investigar hasta llegar a OpenMU y MuMain, dos proyectos de código abierto.

Me encargo de la infraestructura y del servidor: todo corre en Docker Compose y se opera desde MuControl, una consola con dry-run, auditoría y un mapa en vivo. También tiene un launcher con manifiestos firmados y el balance de clases medido con tests.

`.NET 10` `C#` `PostgreSQL` `Entity Framework Core` `Docker Compose` `nginx` `WPF` `Ed25519` `PowerShell` `Angular`

[Ver el repositorio](https://github.com/facundosoria/mu-dynasty)

### [Bedu Shop](https://github.com/facundosoria/bedu-shop)

<p>
  <a href="https://github.com/facundosoria/bedu-shop"><img src="assets/bedu-shop.png" alt="Tres pantallas de Bedu Shop: catálogo, detalle de producto y carrito" width="640"></a>
</p>

App de tienda online para Android en Kotlin, el proyecto final del bootcamp de Bedu en 2021, hecho en equipo. Mi parte fue el login, el registro y las animaciones.

`Kotlin` `Android` `Retrofit` `Realm` `Firebase`

[Ver el repositorio](https://github.com/facundosoria/bedu-shop)

## Con qué trabajo

| Área | Herramientas |
|---|---|
| **Backend** | ![Java](https://img.shields.io/badge/Java-3b4252?style=flat&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3b4252?style=flat&logo=springboot&logoColor=white) ![Spring Security](https://img.shields.io/badge/Spring%20Security-3b4252?style=flat&logo=springsecurity&logoColor=white)<br>También: Maven, .NET y C#, OAuth2, JWT, WebSocket con STOMP, Eureka, Resilience4j, LangChain4j, OpenAPI, AsyncAPI, MCP, Ory Hydra |
| **Datos y mensajería** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-3b4252?style=flat&logo=postgresql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-3b4252?style=flat&logo=redis&logoColor=white) ![Kafka](https://img.shields.io/badge/Kafka-3b4252?style=flat&logo=apachekafka&logoColor=white) ![Flyway](https://img.shields.io/badge/Flyway-3b4252?style=flat&logo=flyway&logoColor=white)<br>También: pgvector, MinIO |
| **Tests y calidad** | ![JUnit 5](https://img.shields.io/badge/JUnit%205-3b4252?style=flat&logo=junit5&logoColor=white) ![Mockito](https://img.shields.io/badge/Mockito-3b4252?style=flat) ![Testcontainers](https://img.shields.io/badge/Testcontainers-3b4252?style=flat) ![Playwright](https://img.shields.io/badge/Playwright-3b4252?style=flat)<br>También: JaCoCo, Checkstyle, PMD, WireMock, Karma, Jasmine |
| **Infraestructura** | ![Docker](https://img.shields.io/badge/Docker-3b4252?style=flat&logo=docker&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-3b4252?style=flat&logo=linux&logoColor=white) ![Nginx](https://img.shields.io/badge/Nginx-3b4252?style=flat&logo=nginx&logoColor=white) ![Vault](https://img.shields.io/badge/Vault-3b4252?style=flat&logo=vault&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-3b4252?style=flat&logo=githubactions&logoColor=white) |
| **Observabilidad** | ![Prometheus](https://img.shields.io/badge/Prometheus-3b4252?style=flat&logo=prometheus&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-3b4252?style=flat&logo=grafana&logoColor=white) ![Tempo](https://img.shields.io/badge/Tempo-3b4252?style=flat) ![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-3b4252?style=flat&logo=opentelemetry&logoColor=white)<br>También: Micrometer, cAdvisor |
| **Front** | ![Angular](https://img.shields.io/badge/Angular-3b4252?style=flat&logo=angular&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3b4252?style=flat&logo=typescript&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-3b4252?style=flat&logo=tailwindcss&logoColor=white)<br>También: Node.js |
| **Mobile** | ![Kotlin](https://img.shields.io/badge/Kotlin-3b4252?style=flat&logo=kotlin&logoColor=white) ![Android](https://img.shields.io/badge/Android-3b4252?style=flat&logo=android&logoColor=white) |

## Qué busco

Busco trabajo de backend (Java y Spring Boot, APIs REST, integración de modelos de lenguaje), DevOps o infraestructura. Puede ser presencial, híbrido o remoto.

## Contacto

[facundo.cba2@gmail.com](mailto:facundo.cba2@gmail.com) · [LinkedIn](https://www.linkedin.com/in/fsoria-molina)
