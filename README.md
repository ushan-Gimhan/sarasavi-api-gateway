# SARASAVI API Gateway

**Author**: S.K.M Ushan Gimhan  
**Student ID**: 241711098  
**Slack Handle**: Ushan Gimhan  
**Module**: ITS 2130 — Enterprise Cloud Architecture  
**GCP Project ID**: `project-af908f5b-1cbf-40dc-9a7`

## Project Description
Spring Cloud Gateway acting as the single entry point for all SARASAVI backend microservices. Routes incoming requests to the appropriate microservice via Eureka service discovery and provides CORS handling.

## Technology Stack
- Java 25
- Spring Boot 3.5.3
- Spring Cloud Gateway 2025.0.1
- Spring Cloud Netflix Eureka Client
- Spring Cloud Config Client
- Spring Boot Actuator

## Port
`8080`

## Routes
| Path | Target Service |
|------|---------------|
| `/api/books/**` | BOOK-INVENTORY-SERVICE |
| `/api/orders/**` | SALES-ORDER-SERVICE |
| `/api/customers/**` | SALES-ORDER-SERVICE |
| `/api/restock/**` | SALES-ORDER-SERVICE |
| `/api/media/**` | MEDIA-SERVICE |

## Setup / Getting Started

### Prerequisites
- Java 25+
- Maven 3.9+
- Config Server running on port `8888`
- Eureka Server running on port `8761`

### Build
```bash
mvn clean package -DskipTests
```

### Run
```bash
java -jar target/api-gateway-1.0.0.jar
```

### Environment Variables
| Variable | Default | Description |
|----------|---------|-------------|
| `CONFIG_SERVER_URL` | `http://localhost:8888` | Config Server URL |
| `EUREKA_SERVER_URL` | `http://localhost:8761/eureka/` | Eureka Server URL |

### Health Check
```
GET http://localhost:8080/actuator/health
```
