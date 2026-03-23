```mermaid
graph TD
    %% Estilização de Segurança e Rede
    classDef edge fill:#f96,stroke:#333,stroke-width:2px,color:#000;
    classDef go fill:#00add8,stroke:#333,stroke-width:2px,color:#fff;
    classDef python fill:#ffd43b,stroke:#333,stroke-width:2px,color:#000;
    classDef data fill:#33a532,stroke:#333,stroke-width:2px,color:#fff;
    classDef external fill:#555,stroke:#333,stroke-width:2px,color:#fff;

    subgraph External [Atores Externos]
        User[Client: Web/WhatsApp]:::external
        TagPlus[API TagPlus & Webhooks]:::external
    end

    subgraph Edge [Borda & WAF - DMZ]
        CF[Cloudflare: WAF, Rate Limit, DNS]:::edge
        Nginx[Nginx Reverse Proxy: TLS 1.3, Real-IP, No-Buffer SSE]:::edge
    end

    subgraph Go_Layer [Camada Golang - Network I/O & Mutação]
        WG[Webhook Gateway: Ingestão HTTP]:::go
        TW[Transaction Worker: Vendas & Mutação]:::go
        OD[OAuth2 Daemon: Gestão de Estado]:::go
    end

    subgraph Python_Layer [Camada Python - Inferência IA]
        LLM[LLM Agent FastAPI: SSE/WS]:::python
    end

    subgraph Data_Layer [Camada de Dados & Mensageria - VPC Interna]
        MQ[(RabbitMQ: Filas Assíncronas)]:::data
        RD[(Redis: Cache de Estoque & Tokens)]:::data
        PG[(PostgreSQL: Dados Multitenant & Idempotência)]:::data
    end

    %% Fluxo de Borda e Segurança
    User -->|WS / SSE| CF
    TagPlus -->|POST Webhook < 10ms| CF
    CF -->|Tráfego Limpo| Nginx

    %% Roteamento Interno (Reverse Proxy)
    Nginx -->|/api/webhooks| WG
    Nginx -->|/api/chat| LLM

    %% Fluxo de Ingestão (Webhooks)
    WG -->|1. Valida Payload| MQ
    WG -.->|2. Atualiza Cache Fast-Read| RD

    %% Fluxo do Agente de IA (Read-Only Externo)
    LLM <-->|Lê Estoque em Latência Zero| RD
    LLM -->|Publica Intenção de Compra| MQ

    %% Fluxo Transacional (Write/Mutação)
    MQ -->|Consome Intenção| TW
    TW <-->|Requisição Síncrona c/ Circuit Breaker| TagPlus
    TW -->|Persiste Venda / Valida UUID| PG

    %% Fluxo de Autenticação (Background)
    OD -->|Monitora Expiração| RD
    OD <-->|Renova Tokens de Acesso| TagPlus
    OD -->|Persiste Credenciais Seguras| PG
```
