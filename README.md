# ClikAi — Executive Pitch & System Architecture

> **"Passou pela lente? ClikAi!"**  
> Marketplace inteligente de fotografia de eventos com reconhecimento facial em tempo real (`< 1,5s`), liquidação PIX `D+0` com split automatizado e taxas justas sustentadas por engenharia cloud-native enxuta.

- **Apresentação Interativa (Investidores & Arquitetura):** [https://joaorobertopereira.github.io/clikai-architecture/](https://joaorobertopereira.github.io/clikai-architecture/) · [English Version](https://joaorobertopereira.github.io/clikai-architecture/en/)
- **Autor & Tech Lead:** [João Roberto Pereira](https://joaorobertopereira.github.io/)

---

## 1. Visão Executiva & Tese de Investimento

O mercado brasileiro de eventos esportivos (corridas de rua, ciclismo, triatlo, beach tennis), sociais (formaturas, casamentos) e grandes festas culturais/shows (São João, Carnaval, festivais) movimenta milhões de participantes todos os finais de semana — mas opera sobre uma cadeia quebrada em duas pontas:

1. **Fotógrafos Sufocados por Taxas Abusivas (`20% a 35%+`):** As plataformas incumbentes cobram comissões pesadas, retêm repasses financeiros e obrigam estúdios/produtoras a controlarem equipes de fotógrafos parceiros (afiliados) em planilhas manuais sujeitas a erro e bitributação fiscal.
2. **Atrito Extremo na Compra Mobile:** Participantes desistem da compra ao tentar encontrar o próprio rosto manualmente em galerias com `5.000` a `40.000` fotos em conexões 4G congestionadas.

### A Resposta do ClikAi (O Duplo *Moat* Comercial + Tecnológico)

| Pilar | Mercado Tradicional | ClikAi | Impacto no Negócio |
|---|---|---|---|
| **Take Rate (Taxa da Plataforma)** | `20% a 35%` sobre cada venda | **`8% a 12%`** transparente | Atração viral e retenção orgânica dos melhores fotógrafos e produtoras. |
| **Descoberta de Fotos** | Busca manual lenta por horário/pasta | **Selfie IA em `< 1,5s`** + pré-seleção automática | Multiplicação da taxa de conversão mobile no calor pós-evento. |
| **Custo de Infraestrutura IA** | APIs terceiras caras cobradas por face/mês | **Motor ONNX `512-d` próprio + `pgvector` (`HNSW`)** | Reduz o custo de indexação de dezenas de dólares para **centavos por 10.000 fotos**, viabilizando taxas baixas com alta margem líquida. |
| **Gestão de Equipes & Repasse** | Repasse lento e rateio manual | **Split Nativo até 4 Pontas (`PIX D+0`, `Zero Drift`)** | Fotógrafo Autor, Afiliado, Produtora e ClikAi recebem suas fatias exatas instantaneamente sem bitributação. |

---

## 2. Modelo de Negócio & Unit Economics (Exemplo Real de Transação)

Simulação real de compra de um **Combo Evento (`R$ 89,00` via PIX)** com equipe afiliada e produtora credenciada:

| Destinatário do Split | Papel na Cadeia | Fatia (%) | Liquidação | Valor Líquido |
|---|---|---|---|---|
| **Fotógrafo Autor** | Clique autoral vinculado de forma imutável no upload | `65,0%` | `PIX D+0` (3s) | `R$ 56,63` |
| **Afiliado / Creator** | Cobertura parceira ou cupom/QR Code rastreado (`UTM`) | `15,0%` | `PIX D+0 / D+1` | `R$ 13,07` |
| **Produtora / Líder** | Credenciamento do evento e curadoria operacional | `10,0%` | `PIX D+0` | `R$ 8,71` |
| **ClikAi + Gateway** | Infraestrutura Cloud/IA (`8%`) + tarifa adquirente (`~2%`) | `10,0%` | Automático | `R$ 8,72` *(+ `R$ 1,87` taxa)* |
| **Soma Auditada** | **Paridade Centesimal Garantida (`Drift = R$ 0,00`)** | **`100,0%`** | **Ledger `SHA-256`** | **`R$ 89,00` Bruto** |

---

## 3. Arquitetura de Engenharia — Diagramas C4 & Fluxos Críticos

O código-fonte produtivo do ClikAi é organizado em **5 repositórios privados independentes** para garantir ciclos de deploy isolados, responsabilidade única e escalabilidade granular por perfil de carga (CPU/Imagem vs. Inferência Vetorial vs. Transações ACID vs. SSR Web).

### 3.1 C4 Nível 1 — Contexto do Sistema

```mermaid
flowchart TD
    Customer(["Participante / Comprador (Mobile 4G)"])
    Owner(["Fotógrafo Titular / Produtora"])
    Affiliate(["Fotógrafo Afiliado (Equipe)"])
    Admin(["Super Admin ClikAi"])

    ClikAi["Ecossistema ClikAi (Marketplace de Fotografia com IA & Split Instantâneo)"]

    Gateway["Gateways de Pagamento (Pagar.me v5 / SPI Bacen PIX)"]
    OAuth["Provedores OAuth2 & E-mail Transacional"]

    Customer -- "Envia selfie (LGPD), seleciona combos, paga no PIX/Cartão e baixa fotos 4K" --> ClikAi
    Owner -- "Cria eventos, gera QR Code UTM, sobe lotes 4K e audita repasses" --> ClikAi
    Affiliate -- "Sobe fotos com autoria imutável e acompanha próprias comissões" --> ClikAi
    Admin -- "Homologa fotógrafos, audita quarentena PIX e governa taxas" --> ClikAi

    ClikAi -- "Cria recebedores, executa Split 4 pontas e valida webhooks HMAC-SHA256" --> Gateway
    ClikAi -- "Login social Google, códigos OTP de 6 dígitos e convites 48h" --> OAuth
```

---

### 3.2 C4 Nível 2 — Topologia Multi-Repo de Microserviços & Dados

```mermaid
flowchart LR
    subgraph Client["Aplicação Frontend (Repo: clikai-web)"]
        Web["Next.js 15.5 + React 19 + MUI v7 + React Bits (SSR, Galeria Canvas & Backoffice)"]
    end

    subgraph Backend["Microserviços Backend Independentes (Java 25 + Spring Boot 4.0)"]
        Core["clikai-core-api (Spring Modulith + Hexagonal: Auth, Eventos, Afiliados, Split & Ledger)"]
        Media["clikai-media-service (Hexagonal: Presign Upload HQ, Baixa Res c/ Marca d'Água & Streaming ZIP)"]
        Vision["clikai-vision-service (Hexagonal + ONNX Runtime: Embeddings 512-d & Busca Selfie em RAM)"]
    end

    subgraph DataInfra["Camada de Dados, Storage Segregado & Mensageria (Repo: clikai-infra)"]
        PG[("PostgreSQL 17 + pgvector (ACID + Índice HNSW)")]
        BucketHQ[("Bucket Privado: clikai-originals-hq (Alta Resolução 4K/RAW)")]
        BucketLQ[("Bucket Público + CDN: clikai-gallery-lq (Baixa Resolução + Marca d'Água)")]
        PubSub[["Cloud Pub/Sub (Eventos Assíncronos)"]]
    end

    Web -- "REST /api/v1/* (ApiResponse<T>)" --> Core
    Web -- "Presign Upload & Download Pós-Compra" --> Media
    Web -- "POST /facial-search (Selfie Comprimida)" --> Vision
    Web -- "PUT Direto 4K" --> BucketHQ
    Web -- "Leitura Rápida (<canvas>)" --> BucketLQ

    Media -. "Valida JWT/Download via JWKS" .-> Core
    Vision -. "Valida Token LGPD via JWKS" .-> Core

    Media -- "Lê HQ / Grava LQ" --> StorageLink["Storage Engine"]
    StorageLink --- BucketHQ
    StorageLink --- BucketLQ
    Media -- "Publica media.processed" --> PubSub
    PubSub -- "Indexa Rostos" --> Vision
    PubSub -- "Atualiza Catálogo" --> Core
    Vision -- "HNSW cosine_distance" --> PG
    Core -- "ACID + Outbox + Ledger" --> PG
```

---

### 3.3 C4 Nível 3 — `clikai-core-api`: Spring Modulith + Arquitetura Hexagonal

Dentro da `clikai-core-api`, cada domínio de negócio é um `@ApplicationModule` isolado, verificado automaticamente em build via **Spring Modulith + ArchUnit** (`ApplicationModules.verify()`), com núcleo `domain` 100% puro em Java 25 (zero acoplamento a JPA/Web):

```mermaid
flowchart TB
    subgraph CoreAPI["clikai-core-api (Java 25 + Spring Boot 4.0 + Spring Modulith)"]
        Identity["Módulo identity (OTP, OAuth2, 2FA TOTP, JWKS, Termos LGPD SHA-256)"]
        Catalog["Módulo catalog (Eventos, Slug, PIN, QR Code UTM, Estado do Acervo)"]
        Pricing["Módulo pricing (Combos Automáticos, Convite Afiliados 48h, RBAC Autoral)"]
        Orders["Módulo orders (Carrinho 30 min, Pedidos, Token de Download Pós-Compra)"]
        Payments["Módulo payments (PaymentGatewayPort Strategy, Split Zero Drift, Ledger SHA-256)"]
        Governance["Módulo governance (Super Admin, Quarentena PIX, Ciclo de Expurgo LGPD)"]
    end

    subgraph HexAnatomy["Anatomia Hexagonal Interna de Cada Módulo"]
        API["api/ (Facades Públicas, Records & Domain Events)"]
        Domain["domain/ (Models, Value Objects MoneyCents, Use Cases port/in, Driven Ports port/out)"]
        Infra["infrastructure/ (Adapters REST, Outbox Messaging, JPA/JDBC, PagarmeV5Adapter)"]
        API --> Domain
        Infra --> Domain
    end

    Orders -- "Domain Events / Facades (api/)" --> Pricing
    Orders -- "OrderCreatedEvent" --> Payments
    Payments -- "PaymentSettledEvent" --> Orders
    Governance -- "EventPurgeScheduled" --> Catalog
```

---

### 3.4 Pipeline Segregado de Mídia: Alta Resolução vs. Baixa Resolução na Galeria

Para garantir simultaneamente **proteção absoluta contra pirataria de fotos originais** e **carregamento instantâneo em redes móveis 4G**, os arquivos originais jamais são expostos à galeria pública:

```mermaid
sequenceDiagram
    autonumber
    actor Photog as Fotógrafo / Afiliado
    participant Web as clikai-web
    participant Media as clikai-media-service
    participant HQ as Bucket Privado (Alta Res)
    participant Queue as Pub/Sub
    participant Vision as clikai-vision-service
    participant LQ as Bucket Público + CDN (Baixa Res)
    participant Core as clikai-core-api

    Photog->>Web: Arrasta lote de fotos 4K/RAW (até 50MB/foto)
    Web->>Media: POST /uploads/presign (JWT Fotógrafo/Afiliado)
    Media-->>Web: URLs assinadas PUT + Vínculo autoral imutável gravado
    Web->>HQ: Upload binário direto (sem onerar memória da API)
    Web->>Media: POST /uploads/complete
    Media->>Queue: Evento photo.uploaded
    Queue->>Media: Worker lê stream HQ e queima Marca d'Água em Baixa Res (~1280px WebP)
    Media->>LQ: Publica prévia leve (~180KB) para a galeria do cliente
    Media->>Queue: Publica media.processed
    par Indexação Biométrica e Atualização Comercial
        Queue->>Vision: Detecta múltiplos rostos (SCRFD) e grava vetores 512-d (ArcFace) no pgvector
        Vision->>Queue: Publica vision.indexed
    and Catálogo
        Queue->>Core: Marca foto como AVAILABLE na vitrine pública
    end
```

---

### 3.5 Busca Facial Zero-Storage (`< 1,5s` em Memória RAM) & Conformidade LGPD (Art. 11)

```mermaid
sequenceDiagram
    autonumber
    actor User as Participante (Celular)
    participant Web as clikai-web (Browser)
    participant Core as clikai-core-api
    participant Vision as clikai-vision-service (RAM Only)
    participant PG as PostgreSQL 17 (pgvector HNSW)

    User->>Web: Clica em "Buscar minhas fotos" na galeria do evento
    Web->>User: Exibe Modal Obrigatório de Consentimento Biométrico (LGPD Art. 11)
    User->>Web: Marca aceite explícito e captura selfie na câmera
    Web->>Core: POST /api/v1/consents (Registra IP + Timestamp + Hash SHA-256)
    Core-->>Web: Retorna ConsentToken assinado (JWT curta duração)
    Note over Web: Comprime selfie localmente (~300KB) via browser-image-compression
    Web->>Vision: POST /facial-search (Selfie em multipart + ConsentToken)
    Vision->>Vision: Valida ConsentToken via JWKS (sem I/O em disco)
    Vision->>Vision: Extrai vetor 512-d em buffer volátil RAM e descarta bytes da imagem
    Vision->>PG: SELECT photo_id FROM photo_faces WHERE event_id = ? ORDER BY embedding <=> ?
    PG-->>Vision: Top matches dentro do limiar do evento (98.5% / 99.8% / 94.0%) em ~25ms
    Vision-->>Web: Lista ordenada de fotos correspondentes
    Web->>User: Exibe "Encontramos suas fotos!" todas pré-selecionadas em <canvas>
```

---

### 3.6 Motor Financeiro Strategy Pattern, Split 4 Pontas `Zero Drift` & Ledger `SHA-256`

```mermaid
flowchart LR
    subgraph Checkout["Jornada de Pagamento"]
        Cart["Carrinho c/ Reserva 30 min + Melhor Combo Automático"]
        SplitCalc["SplitCalculatorService (Aritmética BIGINT em Centavos: Drift = 0)"]
        Port[["<<interface>> PaymentGatewayPort (Strategy Pattern)"]]
    end

    subgraph Gateways["Adaptadores Plugáveis"]
        Pagarme["PagarmeV5GatewayAdapter (PIX D+0 & Cartão Tokenizado)"]
        FutureGW["Asaas / Stripe Connect (Plugáveis sem alterar Domínio)"]
    end

    subgraph Settlement["Liquidação, Quarentena & Auditoria"]
        Webhook["Webhook Idempotente (HMAC-SHA256 + X-Idempotency-Key)"]
        PixCheck{"Chave PIX == CPF/CNPJ?"}
        D0["Liquidação Instantânea SPI Bacen (4 Pontas)"]
        Quarantine["Retenção Auditável (QUARANTINED) s/ bloquear entrega ao cliente"]
        Ledger[("Ledger Append-Only PostgreSQL (Hash Chain SHA-256 Imutável)")]
        Unlock["Emite DownloadToken -> Libera Alta Resolução 4K / Streaming ZIP"]
    end

    Cart --> SplitCalc --> Port
    Port --> Pagarme
    Port -.-> FutureGW
    Pagarme --> Webhook --> PixCheck
    PixCheck -- "Titularidade Válida" --> D0
    PixCheck -- "Divergência Fiscal" --> Quarantine
    D0 --> Ledger
    Quarantine --> Ledger
    Webhook --> Unlock
```

---

### 3.7 Topologia de Escala Cloud-Native na Google Cloud (`southamerica-east1` — São Paulo)

Todo o desenvolvimento é validado **100% Local-First via Docker** (`clikai-infra`), promovendo para uma topologia serverless elástica na GCP que escala a zero fora de horários de pico e absorve rajadas massivas aos finais de semana:

```mermaid
flowchart TB
    subgraph Edge["Google Cloud Edge & Segurança"]
        Armor["Cloud Load Balancing + Cloud Armor (WAF / Anti-Scraping)"]
        CDN["Cloud CDN (Cache Global de Baixa Resolução clikai-gallery-lq)"]
    end

    subgraph Serverless["Compute Elástico Serverless (Cloud Run - São Paulo)"]
        RunWeb["Cloud Run: clikai-web (Next.js SSR)"]
        RunCore["Cloud Run: clikai-core-api (Java 25 Virtual Threads + AOT Cache)"]
        RunMedia["Cloud Run: clikai-media-service (Workers I/O & Watermark)"]
        RunVision["Cloud Run: clikai-vision-service (Workers CPU ONNX 512-d)"]
    end

    subgraph ManagedData["Dados Gerenciados, Mensageria & Segredos"]
        CloudSQL[("Cloud SQL for PostgreSQL 17 + pgvector")]
        GCS_HQ[("Cloud Storage Privado (Originais 4K + Lifecycle Nearline)")]
        GCS_LQ[("Cloud Storage Público (Prévias Galeria)")]
        GCP_PubSub[["Cloud Pub/Sub"]]
        Scheduler["Cloud Scheduler (Expiração Pedidos & Expurgo LGPD 90d)"]
        Secrets["Secret Manager"]
    end

    Armor --> RunWeb
    Armor --> RunCore
    Armor --> RunMedia
    Armor --> RunVision
    CDN --> GCS_LQ

    RunCore --> CloudSQL
    RunVision --> CloudSQL
    RunMedia --> GCS_HQ
    RunMedia --> GCS_LQ
    RunMedia <--> GCP_PubSub
    RunVision <--> GCP_PubSub
    RunCore <--> GCP_PubSub
    Scheduler --> RunCore
    Secrets -.-> Serverless
```

---

## 4. Roadmap de Produto & Expansão de Receita

- **Onda 1 — Fundação Comercial & Escala de Equipes (Em Construção):**
  - Vitrine SSR, Galeria anti-cópia `<canvas>` em baixa resolução, Busca Facial por Selfie em memória (`< 1,5s`), Combos automáticos por quantidade, Ecossistema completo de Fotógrafos Afiliados com atribuição autoral imutável, Checkout PIX `D+0` / Cartão com Split em até 4 pontas (`Zero Drift`), Entrega 4K / `.zip` e Ledger `SHA-256`.
- **Onda 2 — Alavancas de Ticket Médio & Automação Fiscal:**
  - **Lotes Dinâmicos Automáticos:** Virada programada de preço por gatilho híbrido (*Tempo* ou *Volume de fotos vendidas* — Early Bird → Regular → Arquivo Histórico).
  - **Pacotes Familiares Multi-Selfie:** Upload conjunto de 2 a 4 rostos reunindo fotos individuais e em grupo num único combo de maior ticket médio (`+34%` projetado).
  - **Cupons de Influenciadores/Creators & Rastreamento UTM:** Comissionamento automático via PIX na Ponta 02 para divulgadores locais de eventos.
  - **OCR Esportivo + IA Preditiva (`Spring AI` + Gemini Flash):** Busca combinada por rosto + número de peito/dorsal para corridas e ciclismo, filtro automático de fotos borradas e Split Fiscal automatizado de NFS-e anti-bitributação.

---

## 5. Contato (Investidores, Parcerias & Arquitetura)

Projeto idealizado e arquitetado por **João Roberto Pereira** (*Tech Lead & Senior Backend Software Engineer*).

- **Portfólio Principal:** [joaorobertopereira.github.io](https://joaorobertopereira.github.io/)
- **LinkedIn:** [linkedin.com/in/joao-roberto-pereira](https://www.linkedin.com/in/joao-roberto-pereira/)
- **E-mail:** [joaorobertof@gmail.com](mailto:joaorobertof@gmail.com)
