# LexFonte — Requisitos

| | |
|---|---|
| **Versão** | 1.0 |
| **Data** | 01 de janeiro de 2027 |
| **Autor** | Sérgio Feitosa |
| **Referência** | `docs/project-charter.md` (escopo, métricas e cronograma) |
| **Status** | Aprovado no pivô de 01/01/2027 (domínio jurídico; corpus inicial: CDC) |

## 1. Visão geral

LexFonte é um assistente **single-user** de consulta à legislação: o autor cadastra
diplomas legais em texto oficial, indexa o conteúdo e faz perguntas em linguagem
comum; as respostas são geradas **exclusivamente** a partir dos trechos recuperados,
**sempre com citação** (diploma + artigo) e com o trecho-fonte exibido. Sem fonte
relevante, o sistema se recusa a responder — nunca inventa norma.

O corpus inicial é o **Código de Defesa do Consumidor (Lei nº 8.078/1990)**. Texto
normativo oficial é de domínio público; cada diploma cadastrado registra sua fonte.

## 2. Requisitos Funcionais (RF)

### 2.1 Cadastro de diplomas (Sprint 2 — Base)
- **RF01** — Cadastrar um diploma legal com metadados: título, tipo (lei, decreto-lei,
  código etc.), número/ano em formato textual (ex.: `8.078/1990`), fonte oficial (URL)
  e status inicial do cadastro.
- **RF02** — Listar os diplomas cadastrados com seus metadados e status
  (cadastrado, indexando, indexado, erro).
- **RF03** — Remover um diploma cadastrado. Na Sprint 4, a remoção também apaga os
  trechos indexados correspondentes.

### 2.2 Ingestão e indexação jurídica (Sprint 4 — RAG)
- **RF04** — Enviar o arquivo de texto de um diploma já cadastrado (TXT ou Markdown,
  `multipart/form-data`) para ingestão; o suporte a PDF depende de decisão técnica
  registrada na Sprint 4 (ver RNF07/ADR).
- **RF05** — Disparar a indexação após o envio e refletir o resultado no status do
  diploma (`indexando` → `indexado` ou `erro`, com motivo legível no erro).
- **RF06** — Dividir o texto do diploma em **trechos jurídicos** respeitando a estrutura
  da norma: um trecho por artigo; artigo longo dividido por parágrafos/incisos. Cada
  trecho preserva os metadados: diploma, número/ano, artigo, parágrafo e inciso (quando
  existirem), além da ordem no documento.
- **RF07** — Gerar embeddings de cada trecho via provedor de IA configurado.

### 2.3 Consulta com citação (Sprint 4 — RAG)
- **RF08** — Buscar os trechos mais relevantes para uma pergunta do usuário por
  similaridade semântica, com filtro opcional por diploma.
- **RF09** — Responder à pergunta com base **exclusivamente** nos trechos recuperados,
  exibindo para cada afirmação a citação no formato *diploma + número/ano + artigo*
  (e parágrafo/inciso quando aplicável), além do trecho-fonte correspondente.
- **RF10** — Quando nenhum trecho for relevante o suficiente, responder explicitamente
  que não há texto legal suficiente na base para aquela pergunta — nunca inventar.

### 2.4 Consulta: histórico, feedback e exportação (Sprint 5)
- **RF11** — Registrar cada consulta (pergunta, resposta, citações exibidas e instante)
  e permitir listar o histórico.
- **RF12** — Registrar feedback do usuário sobre a resposta: útil (sim/não) + comentário
  opcional.
- **RF13** — Registrar feedback separado sobre a citação: a referência exibida está
  correta (sim/não)? — sinal direto de qualidade do RAG.
- **RF14** — Exportar uma consulta completa em Markdown (pergunta, resposta com citações,
  trechos-fonte, fonte oficial e disclaimer).

### 2.5 Provedor de IA (Sprint 3)
- **RF15** — Centralizar o acesso a modelos de IA atrás da interface `AiProvider`.
- **RF16** — Provedor *Stub* para desenvolvimento e testes sem IA real (determinístico).
- **RF17** — Provedor *Ollama* local: chat (`llama3.2:3b`) e embeddings (`nomic-embed-text`).
- **RF18** — Trocar o provedor exclusivamente por configuração (`application.yaml`/env),
  sem alteração de código de negócio.

### 2.6 Métricas e saúde (Sprint 7 / Sprint 1)
- **RF19** — Expor métricas mínimas de uso via Actuator (Micrometer) em
  `/actuator/metrics`: consultas realizadas e feedbacks recebidos.
- **RF20** — Expor `/actuator/health` com status do aplicativo (já implementado na Sprint 1).

## 3. Requisitos Não Funcionais (RNF)

- **RNF01** — 100% das respostas devem exibir a citação utilizada (métrica 2 do charter).
- **RNF02** — Resposta média local < 10 s com `llama3.2:3b` (métrica 3; ajustar após medição).
- **RNF03** — Honestidade jurídica: o LexFonte nunca apresenta conteúdo que não esteja no
  texto recuperado como se fosse lei; toda resposta (e toda exportação) carrega o
  disclaimer de que é consulta informativa ao texto legal e não substitui um profissional
  habilitado.
- **RNF04** — Custo zero de operação: tudo open source/local; sem serviços externos pagos.
- **RNF05** — Portabilidade: rodar em Windows (alvo principal) e Linux; Docker na Sprint 7.
- **RNF06** — Segurança básica a partir da Sprint 6 (Robustez): exposição mínima de portas
  e endpoints do Actuator; sem dados sensíveis no repositório. O MVP é local/single-user
  por desenho — sem login na v1.
- **RNF07** — Qualidade: testes automatizados determinísticos do parser/chunking jurídico,
  da busca com citações e do `AiProvider` stub; dataset de avaliação do CDC na Sprint 7;
  CI na Sprint 7. Decisões como suporte a PDF registradas em ADR.
- **RNF08** — Manutenibilidade: arquitetura em camadas (controller → service → repository);
  decisões relevantes em `docs/adr/`; identidade do produto coerente no código
  (pacote `com.sergiofeitosa.lexfonte`).
- **RNF09** — Usabilidade/onboarding: clone → `./mvnw spring-boot:run` → saúde em 5 minutos,
  guiado pelo README.
- **RNF10** — Dados locais: diplomas, arquivos enviados e índices ficam na máquina do
  usuário; arquivos de diplomas enviados não são versionados (entrada no `.gitignore`).
- **RNF11** — Determinismo de IA: temperatura baixa (≤ 0.3) nas chamadas de consulta;
  prompts estruturados com instrução explícita de citar lei/artigo e de recusar sem fonte.
- **RNF12** — Procedência do corpus: todo diploma registra fonte oficial, número/ano e data
  de ingestão; nenhuma resposta pode citar texto que não esteja na base cadastrada.

## 4. Regras de negócio (RN)

- **RN01** — Toda resposta de consulta carrega a citação (diploma + artigo) dos trechos usados.
- **RN02** — Sem trecho relevante recuperado, a resposta é a recusa explícita — nunca invenção.
- **RN03** — Apenas um provedor de IA ativo por vez, definido por configuração.
- **RN04** — A base da v1 contém **somente texto normativo oficial** cadastrado pelo usuário
  (sem jurisprudência, doutrina ou conteúdo gerado como se fosse lei).
- **RN05** — O feedback (RF12/RF13) é sempre opcional para o usuário.
- **RN06** — Isolamento de dados: diplomas e índices são do usuário e da máquina; na
  evolução pós-MVP (multiusuário), dados serão isolados por usuário.
- **RN07** — Toda alteração de escopo a estes RFs exige atualização deste documento + charter
  afetado, no mesmo PR.

## 5. Fora de escopo

Ver `docs/project-charter.md` §5. Resumindo: flashcards/quiz/modo socrático fora do MVP
(decisão de pivô); sem parecer jurídico ou análise de caso concreto; sem SaaS/multiusuário,
login/OAuth, deploy público, microserviços, K8s/Kafka, SPA completo, Spring Security e
Spring AI (reavaliação por ADR), Flyway (entra com PostgreSQL na Sprint 7).

## 6. Rastreabilidade — RF × Sprint

| Sprint | Requisitos entregues |
|--------|----------------------|
| 1 — Fundação | RF20 |
| 2 — Base (CRUD + API) | RF01, RF02, RF03 (registro) |
| 3 — IA plugável | RF15, RF16, RF17, RF18 |
| 4 — RAG jurídico | RF04, RF05, RF06, RF07, RF08, RF09, RF10 (+ RF03 trechos) |
| 5 — Consulta | RF11, RF12, RF13, RF14 |
| 6 — Robustez | RNF03, RNF06 + tratamento de erros/validações (RN01–RN03 reforçadas) |
| 7 — Qualidade e entrega | RF19, RNF07 (dataset CDC), RNF05 (Docker) |
| 8 — Portfólio | Vitrine (métrica 5 do charter) |

## 7. Glossário

- **Diploma legal** — norma cadastrada no LexFonte (lei, código, decreto-lei etc.) com seus
  metadados de identificação e fonte oficial.
- **Trecho jurídico (chunk)** — unidade indexada derivada de um diploma: um artigo, ou um
  parágrafo/inciso de artigo longo, com metadados de origem (diploma, artigo, parágrafo, inciso).
- **RAG** — *Retrieval-Augmented Generation*: a resposta é gerada a partir de trechos
  recuperados da base do usuário, não do conhecimento geral do modelo.
- **Embedding** — representação vetorial do significado de um trecho, usada na busca por similaridade.
- **Citação legal** — referência obrigatória ao diploma, número/ano e artigo (e
  parágrafo/inciso) do trecho usado na resposta, acompanhada do próprio trecho.
- **AiProvider** — abstração interna que isola o restante do sistema dos provedores de IA.
- **Dataset de avaliação** — conjunto de perguntas reais com resposta/artigo esperados,
  usado para medir a acurácia de citação do RAG (métrica 1 do charter).
