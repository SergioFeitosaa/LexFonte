<p align="center">
  <img src="https://img.shields.io/badge/Java-21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 21" />
  <img src="https://img.shields.io/badge/Spring_Boot-4.1.3-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring Boot 4.1.3" />
  <img src="https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white" alt="Maven" />
  <img src="https://img.shields.io/badge/JUnit_5-25A162?style=for-the-badge&logo=junit5&logoColor=white" alt="JUnit 5" />
  <img src="https://img.shields.io/badge/Licen%C3%A7a-MIT-yellow?style=for-the-badge" alt="Licença MIT" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Em_Desenvolvimento-yellow?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Fase-Sprint_2_Base-blue?style=for-the-badge" alt="Fase atual" />
  <img src="https://img.shields.io/badge/RAG-Jur%C3%ADdico_Planejado-blue?style=for-the-badge" alt="RAG jurídico planejado" />
  <img src="https://img.shields.io/badge/Corpus-CDC_Lei_8.078_1990-green?style=for-the-badge" alt="Corpus inicial: CDC" />
</p>

<h1 align="center">LexFonte</h1>

<p align="center">
  Um assistente de <strong>consulta à legislação</strong> com cara de produção, construído com
  <strong>Java 21</strong>, <strong>Spring Boot</strong> e <strong>RAG com citação obrigatória</strong>.
</p>

<p align="center">
  <img src="docs/assets/banner.png" alt="LexFonte — consulta à legislação com citação" />
</p>

---

## Sobre

O LexFonte é um serviço de consulta à legislação brasileira: o usuário cadastra diplomas em
texto oficial, indexa o conteúdo e faz perguntas em linguagem comum. As respostas são geradas
**exclusivamente a partir dos trechos recuperados**, sempre exibindo a citação — diploma,
número/ano, artigo e parágrafo/inciso quando houver — e o trecho-fonte da resposta. Quando
nenhum trecho é relevante o suficiente, o sistema **se recusa a responder** em vez de inventar
uma norma.

O sistema foi desenhado em torno de regras explícitas de confiança: nenhuma resposta sem
citação, nenhuma citação sem trecho recuperado, nenhum conteúdo fora dos textos oficiais
cadastrados. É uma ferramenta de consulta informativa ao texto legal — não emite parecer,
não analisa caso concreto e não substitui um profissional habilitado.

O código segue arquitetura em camadas com separação clara de responsabilidades: controllers
expõem a API REST, services concentram as regras de negócio e repositories cuidam da
persistência via Spring Data JPA (H2 em desenvolvimento, PostgreSQL em produção). Todo o
acesso a modelos de IA passa por uma única abstração, `AiProvider`, o que permite desenvolver
e testar com um provedor Stub determinístico e rodar em produção com Ollama local — custo
zero, dados na máquina do usuário.

O corpus inicial é o Código de Defesa do Consumidor (Lei nº 8.078/1990). Novos diplomas
entram pelo próprio cadastro, sem alteração de código.

---

## High-Level Design

> Desenho-alvo das Sprints 2 a 4. Hoje, apenas a fundação (Sprint 1) está no ar; os demais
> blocos entram nas sprints indicadas no roadmap.

```mermaid
flowchart LR
    U[Usuário] -->|POST /api/legal-documents| CTRL[Controller Layer]
    CTRL --> SVC[Service Layer]
    SVC --> REPO[Repository Layer]
    REPO --> DB[(H2 dev / PostgreSQL prod)]
    SVC -->|ingestão: chunking por artigo| CHUNK[LegalChunk<br/>artigo · parágrafo · inciso]
    CHUNK --> EMB[Embeddings<br/>AiProvider]
    EMB --> IDX[(Índice vetorial)]
    U -->|pergunta| CTRL
    SVC -->|embedding da pergunta| IDX
    IDX -->|trechos relevantes| SVC
    SVC -->|resposta ancorada + citações| AI[AiProvider chat]
    SVC -->|sem trecho relevante| REFUSA[Recusa explícita<br/>sem inventar norma]
    AI --> U
    REFUSA --> U

    classDef core fill:#0f766e,color:#ffffff,stroke:#134e4a,stroke-width:2px;
    classDef ai fill:#1e40af,color:#ffffff,stroke:#1e3a8a,stroke-width:2px;
    class CTRL,SVC,REPO core;
    class AI,EMB,IDX ai;
```

---

## Como Executar

### Pré-requisitos

- **Java 21+** (ex.: Azul Zulu 21)
- **Git**
- Maven **não** é necessário (o projeto inclui o wrapper `mvnw`)

### 1. Clonar

```bash
git clone https://github.com/SergioFeitosaa/LexFonte.git
cd LexFonte
```

### 2. Executar

```bash
./mvnw spring-boot:run
```

No Windows (PowerShell):

```powershell
.\mvnw.cmd spring-boot:run
```

### 3. Explorar

| Recurso | URL |
|---|---|
| Health check | `http://localhost:8080/actuator/health` |

Nesta fase (Sprint 2), o que está no ar é a fundação + a base de diplomas em construção.
O Ollama passa a ser necessário a partir da Sprint 3 (IA plugável); o CRUD REST de diplomas
chega ainda na Sprint 2.

### 4. Testar

```bash
./mvnw test
```

---

## Arquitetura

> Desenho-alvo das Sprints 2 a 4: hoje apenas a fundação (Sprint 1) está no ar; as camadas e
> o `AiProvider` entram nas sprints indicadas no roadmap.

A aplicação segue uma **Arquitetura em Camadas**, com uma fronteira explícita para a IA:

```mermaid
flowchart TD
    subgraph Client
        C[Cliente HTTP]
    end

    subgraph API
        CTRL[Controller Layer<br/>HTTP mapping, códigos de status]
        SVC[Service Layer<br/>regras de negócio, orquestração]
        REPO[Repository Layer<br/>Spring Data JPA]
    end

    subgraph AI
        PROV[AiProvider<br/>chat + embeddings]
        STUB[Stub · dev/testes]
        OLL[Ollama · local]
    end

    subgraph Database
        DB[(Banco de dados<br/>H2 dev / PostgreSQL prod)]
    end

    C -->|Request DTO| CTRL
    CTRL --> SVC
    SVC --> REPO
    REPO --> DB
    SVC --> PROV
    PROV --> STUB
    PROV --> OLL
    SVC -->|Response DTO| CTRL
    CTRL -->|JSON| C

    classDef layer fill:#0f766e,color:#ffffff,stroke:#134e4a,stroke-width:2px;
    classDef ai fill:#1e40af,color:#ffffff,stroke:#1e3a8a,stroke-width:2px;
    class CTRL,SVC,REPO layer;
    class PROV,STUB,OLL ai;
```

| Camada | Responsabilidade |
|---|---|
| **Controller** | Expõe os endpoints REST (`/api/legal-documents`, `/api/questions`...), mapeia a semântica HTTP e retorna DTOs |
| **Service** | Regras de negócio e orquestração: cadastro, ingestão, chunking jurídico, busca e montagem da resposta com citações |
| **Repository** | Acesso a dados via Spring Data JPA (diplomas, trechos, consultas, feedbacks) |
| **`AiProvider`** | Única fronteira com modelos de IA: `chat` para responder e `embed` para indexar/buscar — implementações Stub (dev) e Ollama (local) são intercambiáveis por configuração |
| **DTO** | Desacopla o contrato da API do modelo de persistência |
| **Entity** | Representa o modelo relacional (`LegalDocument`, `LegalChunk`, `Consultation`, `Feedback`) |
| **Exception** | Exceções de domínio tratadas por `@RestControllerAdvice`, com respostas de erro consistentes |

A API nunca expõe entidades JPA diretamente. Isso evita vazar o mapeamento interno e dá
liberdade para evoluir o schema sem quebrar clientes.

**Decisão central de IA:** todo prompt de consulta carrega duas instruções inseparáveis —
citar lei/artigo em cada afirmação e recusar quando os trechos recuperados não sustentam a
resposta. A troca de provedor é exclusivamente por configuração (`application.yaml`), sem
alterar código de negócio.

---

## Modelo de Domínio

> Modelo-alvo consolidado das Sprints 2 a 5. A Sprint 2 entrega `LegalDocument`; os trechos
> (`LegalChunk`) entram com a ingestão na Sprint 4, e consultas/feedback na Sprint 5.

```mermaid
erDiagram
    LEGAL_DOCUMENT ||--o{ LEGAL_CHUNK : "indexado em"
    LEGAL_DOCUMENT ||--o{ CONSULTATION : "consultado em"
    CONSULTATION ||--o{ CITATION : "cita"
    LEGAL_CHUNK ||--o{ CITATION : "origem de"
    CONSULTATION ||--o{ FEEDBACK : "recebe"

    LEGAL_DOCUMENT {
        bigint id PK
        string title
        string normative_type
        string number_year "ex.: 8.078/1990"
        string source_url
        enum status "CADASTRADO/INDEXANDO/INDEXADO/ERRO"
        timestamp created_at
    }
    LEGAL_CHUNK {
        bigint id PK
        bigint document_id FK
        string article_number
        string paragraph_number
        string inciso
        int sequence
        text content
    }
    CONSULTATION {
        bigint id PK
        bigint document_id FK "null = base inteira"
        text question
        text answer
        timestamp created_at
    }
    CITATION {
        bigint id PK
        bigint consultation_id FK
        bigint chunk_id FK
    }
    FEEDBACK {
        bigint id PK
        bigint consultation_id FK
        boolean useful
        boolean citation_correct
        text comment
    }
```

**Principais decisões de modelagem**

- `LegalDocument` é a raiz do cadastro: metadados de identificação e **fonte oficial** ficam no documento, nunca no trecho.
- `LegalChunk` **pertence** a um diploma e carrega a posição normativa (artigo/parágrafo/inciso): remover o diploma remove seus trechos — o índice nunca referencia diploma inexistente.
- `Citation` liga a consulta ao trecho exato usado, então cada afirmação da resposta é rastreável até o artigo_fonte.
- `Feedback` pertence à **consulta**, não ao diploma: o sinal “citação incorreta” mede a qualidade do RAG naquela resposta, não o documento inteiro.

---

## Fluxos de Negócio

### Consulta com citação (alvo — Sprint 4)

```mermaid
flowchart TD
    A[Pergunta do usuário] --> B[Embedding da pergunta]
    B --> C[Busca por similaridade<br/>filtro opcional por diploma]
    C --> D{Trechos relevantes?}
    D -->|não| E[Recusa explícita<br/>sem texto suficiente na base]
    D -->|sim| F[AiProvider gera a resposta<br/>somente com os trechos]
    F --> G[Resposta + citação lei/artigo<br/>+ trecho-fonte + disclaimer]
    G --> H[Registro no histórico]
```

**Regras de negócio aplicadas**

- Toda resposta carrega a citação (diploma + número/ano + artigo) dos trechos usados.
- Sem trecho relevante, a saída é a recusa — proibido completar com conhecimento geral do modelo.
- O provedor de IA fora do ar vira erro acionável com log, nunca uma resposta improvisada.
- O feedback do usuário é sempre opcional e nunca bloqueia a consulta.

### Ingestão de diploma (alvo — Sprint 4)

```mermaid
flowchart TD
    A[Diploma CADASTRADO] --> B[Upload TXT/Markdown]
    B --> C{Extração e<br/>chunking por artigo OK?}
    C -->|não| D[Status ERRO<br/>com motivo legível]
    C -->|sim| E[Embeddings por trecho<br/>via AiProvider]
    E --> F[Status INDEXADO<br/>pronto para consulta]
```

- Um trecho = um artigo (ou parágrafo/inciso de artigo longo), sempre com metadados de origem.
- Formato não suportado ou texto sem artigos reconhecíveis **nunca** termina em `INDEXADO` falso.
- Reenviar o texto de um diploma recarrega seus trechos, mantendo o índice consistente.

---

## Tecnologias

| Camada / Propósito | Tecnologia |
|---|---|
| Linguagem | Java 21 |
| Framework | Spring Boot 4.1.3 |
| Web | Spring Web (REST) — a partir da Sprint 2 |
| Persistência | Spring Data JPA / Hibernate |
| Banco de dados | H2 (dev) · PostgreSQL (produção, Sprint 7) |
| Validação | Jakarta Bean Validation (a partir da Sprint 2) |
| IA — provedores | Stub determinístico (dev/testes) · Ollama local (a partir da Sprint 3) |
| IA — modelos locais | `llama3.2:3b` (chat, Sprint 3) · `nomic-embed-text` (embeddings, Sprint 3/4) |
| Build | Maven (wrapper incluído) |
| Testes | JUnit 5 + Spring Boot Test |
| Documentação | Markdown em `docs/` |

---

## Testes

| Tipo | Status |
|---|---|
| Teste de contexto da aplicação (`@SpringBootTest`) | Concluído |
| Repositório e CRUD de diplomas (H2, determinístico) | Planejado — Sprint 2 |
| `AiProvider` Stub (sem rede/GPU/modelo real) | Planejado — Sprint 3 |
| Chunking jurídico e busca com citações | Planejado — Sprint 4 |
| Dataset de avaliação do CDC (20 perguntas, artigo esperado) | Planejado — Sprint 7 |

A suíte roda sem rede, GPU ou modelo real: o provedor Stub torna build e testes
reproduzíveis em qualquer máquina, e “verde” é condição de merge.

---

## Roadmap

| Fase | Tema | Status |
|---|---|---|
| 1 | Fundação (Spring Boot + Actuator) | Concluída |
| 2 | Base — domínio `LegalDocument`, persistência e CRUD REST de diplomas | Em andamento |
| 3 | IA plugável (`AiProvider` Stub + Ollama local) | Planejada |
| 4 | RAG jurídico — ingestão por artigo, consulta com citação e recusa sem fonte | Planejada |
| 5 | Consulta — histórico, feedback duplo e exportação em Markdown | Planejada |
| 6 | Robustez — erros/validações ponta a ponta, disclaimer e segurança básica | Planejada |
| 7 | Qualidade e entrega — dataset CDC, métricas, Docker/PostgreSQL e CI | Planejada |
| 8 | Portfólio — README final, vídeo demo, release `v1.0.0` e post de apresentação | Planejada |

Detalhamento completo (datas, riscos e métricas) em [`docs/project-charter.md`](./docs/project-charter.md).

---

## Links

- [Project Charter](./docs/project-charter.md)
- [Requisitos (RF/RNF)](./docs/requisitos.md)
- [Casos de Uso](./docs/casos-de-uso.md)
- [User Stories](./docs/user-stories.md)
- [Issues (planejamento rastreado)](https://github.com/SergioFeitosaa/LexFonte/issues)
- [Milestones (8 sprints com datas)](https://github.com/SergioFeitosaa/LexFonte/milestones)
- [Licença](./LICENSE)

---

## Autor

**Sérgio Feitosa**

Desenvolvedor Backend Java | Spring Boot e APIs REST, com foco em IA Aplicada (LLM/RAG)

Buscando oportunidades de estágio/JR em desenvolvimento backend.

<p>
  <a href="https://www.linkedin.com/in/sergiofeitosa2/">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://github.com/SergioFeitosaa">
    <img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
  </a>
</p>

