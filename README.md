<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset=".github/assets/banner-light.svg">
    <img src=".github/assets/banner-dark.svg" width="100%" alt="Skillora: a network of connected people appears node by node.">
  </picture>
</p>

Skillora is a LinkedIn-style professional network built as Spring Boot microservices. People sign up, publish posts, like posts and connect with each other, and a new post raises a Kafka event that the notification service consumes.

![Java](https://img.shields.io/badge/Java-21-2D1B5E?logo=openjdk&logoColor=FACC15)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.3_to_4.0-2D1B5E?logo=springboot&logoColor=FACC15)
![Kafka](https://img.shields.io/badge/Kafka-2D1B5E?logo=apachekafka&logoColor=5EEAD4)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-2D1B5E?logo=postgresql&logoColor=5EEAD4)
![Neo4j](https://img.shields.io/badge/Neo4j-2D1B5E?logo=neo4j&logoColor=5EEAD4)
![Status](https://img.shields.io/badge/status-work_in_progress-FACC15?labelColor=2D1B5E)

> **Status: work in progress.** The six services below run and talk to each other. The tracing, centralised logging and circuit-breaker pieces in the original design diagram are not built yet. See [Built and not built](#built-and-not-built).

## Architecture

What the code does today:

```mermaid
flowchart LR
    C["Client"] -->|"/api/v1/*"| GW["API Gateway :8080<br/>JWT check, adds X-User-Id"]
    GW -->|"/users (open)"| US["user-service :9020"]
    GW -->|"/posts"| PS["posts-service :9010"]
    GW -->|"/connections"| CS["connections-service :9030"]
    NS["notification-service :9040"]

    US --- UDB[("usersDB<br/>PostgreSQL")]
    PS --- PDB[("postsDB<br/>PostgreSQL")]
    NS --- NDB[("notificationDB<br/>PostgreSQL")]
    CS --- N4J[("Neo4j<br/>people and connections")]

    PS -.->|OpenFeign| CS
    NS -.->|OpenFeign: first-degree connections| CS

    PS -->|post-created-topic| K{{"Kafka"}}
    PS -->|"post-liked-event (nothing listens)"| K
    K --> NS
    CS -->|send-connection-request-topic<br/>accept-connection-request-topic| K
    K -->|user-created-topic| CS

    EU["Eureka :8761"] -.- GW
```

Every service registers with Eureka. Solid arrows are requests or events, dotted arrows are service-to-service calls.

The original design, drawn before the build, is kept as a target:

<details>
<summary>Target design (includes parts that are not built)</summary>

![System design](System_Design.png)

![Database design](DataBase_Design.png)

![API list](APIs.png)

</details>

## Services

| Service | Port | Store | Endpoints (through the gateway) |
|---|---|---|---|
| discovery-server | 8761 | none | Eureka dashboard |
| api-gateway | 8080 | none | Routes the three prefixes below and strips `/api/v1`; each service has its own context path (`/users`, `/posts`, `/connections`, `/notifications`) |
| user-service | 9020 | `usersDB` (PostgreSQL) | `POST /api/v1/users/auth/signup`, `POST /api/v1/users/auth/login` |
| posts-service | 9010 | `postsDB` (PostgreSQL) | `POST /api/v1/posts/core`, `GET /api/v1/posts/core/{postId}`, `GET /api/v1/posts/core/users/{userId}/allPosts`, `POST` and `DELETE /api/v1/posts/likes/{postId}` |
| connections-service | 9030 | Neo4j | `GET /api/v1/connections/core/first-degree`, `POST /api/v1/connections/core/request/{userId}`, `/accept/{userId}`, `/reject/{userId}` |
| notification-service | 9040 | `notificationDB` (PostgreSQL) | Consumes events and stores notifications |

The gateway checks the `Authorization: Bearer` token on the posts and connections routes, then forwards the user id in an `X-User-Id` header. Downstream services read that header.

## Kafka topics

| Topic | Published by | Consumed by |
|---|---|---|
| `post-created-topic` | posts-service | notification-service (meant to notify the creator's connections, see Known bugs) |
| `post-liked-event` | posts-service, when a post is liked | nothing |
| `post-liked-topic` | nothing (declared as a topic) | notification-service |
| `send-connection-request-topic` | connections-service | not consumed yet |
| `accept-connection-request-topic` | connections-service | not consumed yet |
| `user-created-topic` | not published by any service in this repo yet | connections-service (creates the person node) |

## Built and not built

| Built | Not built yet |
|---|---|
| Eureka discovery and gateway routing | Distributed tracing (Zipkin) and centralised logging (ELK) |
| JWT sign-up, login and gateway check | Resilience4j circuit breakers |
| Posts and likes, with a Kafka event for each | Config server |
| Connections as a Neo4j graph | A Kafka publisher for `user-created-topic` and consumers for the connection events |
| Notification storage and a consumer for new-post events | Role-based access, Redis caching, search, a frontend |

## Known bugs

- **Likes never notify anyone.** `PostLikeService` publishes to `post-liked-event`, while the notification service listens on `post-liked-topic`. The same event also sets `postId` to the liker's user id.
- **Connections are always looked up for user 1.** `ConnectionsService.getFirstDegreeConnections` queries `1L` instead of the caller. The notification service also does not send the post creator's id with that request.

## Run it locally

You need JDK 21, Maven (each service has `mvnw`), PostgreSQL, Neo4j and Kafka.

1. Create the PostgreSQL databases `usersDB`, `postsDB` and `notificationDB`, then check the connection settings in each service's `application.properties` or `application.yml`.
2. Start Neo4j (the connections service expects `bolt://localhost:7687`) and Kafka.
3. Kafka's address in the service configs is `kafka:9092`. Point it at your broker, for example `localhost:9092`.
4. Start the services in this order, each in its own terminal:

```bash
cd discovery-server       && ./mvnw spring-boot:run   # 1
cd user-service           && ./mvnw spring-boot:run   # 2
cd posts-service          && ./mvnw spring-boot:run   # 3
cd connections-service    && ./mvnw spring-boot:run   # 4
cd notification-service   && ./mvnw spring-boot:run   # 5
cd api-gateway            && ./mvnw spring-boot:run   # 6
```

Then sign up through the gateway:

```bash
curl -X POST localhost:8080/api/v1/users/auth/signup -H 'Content-Type: application/json' \
  -d '{"name":"Test User","email":"test@example.com","password":"change-me-123"}'
```

The request fields come from `SignupRequestDto`. I have not run this stack end to end.

## Security notes

- Development secrets are committed in `api-gateway/src/main/resources/application.yml` and `user-service/src/main/resources/application.properties` (the JWT signing key), and the Neo4j password in the connections config is a placeholder. Move them to environment variables before any real use, and rotate the JWT key because it is in the git history.
- Only the users route is open. Posts and connections routes require a valid token.

## Project structure

```
api-gateway/            Spring Cloud Gateway with the JWT filter
discovery-server/       Eureka server
user-service/           accounts and login
posts-service/          posts, likes, Kafka producer
connections-service/    Neo4j graph, connection requests
notification-service/   Kafka consumer, notification storage
System_Design.png  DataBase_Design.png  APIs.png   original design drawings
```

## Author

**Shaik Nayeem Basha**, Associate Software Engineer.
[GitHub](https://github.com/Nayeemshaik29) · [LinkedIn](https://www.linkedin.com/in/nayeem-shaik29/)
