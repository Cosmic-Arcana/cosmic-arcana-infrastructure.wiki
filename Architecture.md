# Architecture

A Next.js frontend and BFF in front of NestJS microservices. Writes and reads are separated: the
service that owns a fact announces it through a transactional outbox, and every read model is built
by the service that owns it. A database per service, one Redis as the broker, and an MCP server as
the agent's only doorway into the application.

## Who calls whom

```mermaid
flowchart LR
  ai_service_api[ai-service-api]
  api_nasa_gov(api.nasa.gov):::external
  cosmic_arcana_storefront[cosmic-arcana-storefront]
  history_db[(history-db)]:::store
  history_service_api[history-service-api]
  mcp_service_api[mcp-service-api]
  nasa_service_api[nasa-service-api]
  redis[(redis)]:::store
  tarot_db[(tarot-db)]:::store
  tarot_service_api[tarot-service-api]
  ai_service_api -->|TCP| nasa_service_api
  cosmic_arcana_storefront -->|HTTP| history_service_api
  cosmic_arcana_storefront -->|HTTP| mcp_service_api
  cosmic_arcana_storefront -->|HTTP| tarot_service_api
  history_service_api -->|SQL| history_db
  history_service_api -->|Redis| redis
  history_service_api -->|HTTP| tarot_service_api
  nasa_service_api -->|HTTP| api_nasa_gov
  tarot_service_api -->|TCP| ai_service_api
  tarot_service_api -->|Redis| redis
  tarot_service_api -->|SQL| tarot_db
  classDef store fill:#eef2ff,stroke:#6366f1;
  classDef external stroke-dasharray: 4 3;
```

## Who depends on our contracts

```mermaid
flowchart LR
  cosmic_arcana_sdk[cosmic-arcana-sdk]:::contract
  cosmic_arcana_mobile[cosmic-arcana-mobile]
  cosmic_arcana_storefront[cosmic-arcana-storefront]
  history_service_api[history-service-api]
  mcp_service_api[mcp-service-api]
  tarot_service_api[tarot-service-api]
  cosmic_arcana_mobile -->|^0.1.0| cosmic_arcana_sdk
  cosmic_arcana_storefront -->|^0.1.0| cosmic_arcana_sdk
  history_service_api -->|^0.1.0| cosmic_arcana_sdk
  mcp_service_api -->|^0.1.0| cosmic_arcana_sdk
  tarot_service_api -->|^0.1.0| cosmic_arcana_sdk
  classDef contract fill:#fef3c7,stroke:#d97706;
```
