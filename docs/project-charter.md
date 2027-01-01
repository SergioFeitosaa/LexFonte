# LexFonte — Project Charter

| | |
|---|---|
| **Versão** | 1.0 |
| **Data** | 01 de janeiro de 2027 |
| **Autor** | Sérgio Feitosa |
| **Status** | Pivot e escopo aprovados em 01/01/2027 · Sprint 1 (Fundação) concluída e reaproveitada · documentos em revisão antes do PR |

## Decisão de pivô — 01/01/2027 (registrar, não esconder)

O projeto nasceu como **MentorIA** (tutor de estudos com flashcards, quiz e modo socrático).
Em 01/01/2027 o autor aprovou o pivô total para o **LexFonte**, um auxiliar de **consulta à
legislação**: a base técnica (Java/Spring Boot, arquitetura em camadas, `AiProvider`,
pipeline de RAG com citação) permanece a mesma; o domínio muda de "materiais de estudo"
para "diplomas legais".

Motivos registrados: (1) utilidade prática imediata na área de Direito do Consumidor;
(2) a citação obrigatória de lei/artigo — já central no RAG — é exatamente o que o uso
jurídico exige; (3) a combinação desenvolvimento Java + bagagem jurídica é um
diferencial de portfólio. O pivô foi feito **antes** de qualquer código de domínio:
o custo é refazer documentos, não código.

## 1. Problema

Consultar a legislação exige abrir textos oficiais longos, localizar o artigo aplicável
e conferir se ele ainda está em vigor. Chatbots genéricos respondem sem fonte — num
contexto jurídico, uma resposta sem citação verificável (ou um artigo inventado) é
pior do que nenhuma resposta.

## 2. Objetivo

Construir o **LexFonte**: um assistente local de consulta à legislação que responde
perguntas em linguagem comum **somente a partir dos textos oficiais cadastrados**,
sempre exibindo a citação exata (diploma, número/ano, artigo e parágrafo/inciso quando
houver) e o trecho-fonte utilizado — e que se recusa a responder quando não há fonte
suficiente na base. Desenvolvido como projeto de portfólio profissional, em público,
com processo de time de verdade (issues, PRs, commits convencionais, revisão).

O LexFonte é uma ferramenta de **pesquisa e consulta**: apresenta o que a lei diz, com a
fonte. Ele não emite parecer, não analisa caso concreto e não substitui um profissional
habilitado — esse enquadramento aparece no README e em toda resposta exportada.

## 3. Público-alvo

- **v1 (MVP):** o próprio autor (dogfooding), consultando o Código de Defesa do
  Consumidor no dia a dia e nos estudos, na própria máquina.
- **Visão pós-MVP:** qualquer pessoa — **self-hosted open source**: clona o repositório,
  cadastra os diplomas que quiser consultar (textos oficiais) e pergunta sobre eles.
  Fase pós-portfólio, sem mudança de arquitetura.

## 4. Escopo — o que está DENTRO

- Cadastro de diplomas legais (metadados: título, tipo, número/ano, fonte oficial, status)
- Corpus inicial: **Código de Defesa do Consumidor (Lei nº 8.078/1990)**, em texto oficial
- Ingestão e indexação dos diplomas com **chunking por artigo** (metadados: diploma,
  número/ano, artigo, parágrafo, inciso) e embeddings
- Perguntas e respostas com **RAG e citação obrigatória** (lei + artigo), com recusa
  explícita quando não há fonte relevante
- Histórico de consultas, feedback duplo (útil? / citação correta?) e exportação em Markdown
- Abstração `AiProvider` (Stub para dev · Ollama local · OpenAI futuramente)
- Persistência: H2 (dev) · PostgreSQL (prod, Sprint 7)
- Disclaimer informativo em toda resposta; testes do chunking jurídico e dataset de
  avaliação com 20 perguntas reais do CDC; métricas, Docker e CI
- Documentação completa em `docs/`, 18 issues rastreadas, README final, vídeo demo e post de apresentação

## 5. Escopo — o que está FORA (de propósito)

- **Flashcards, quiz e modo socrático do MentorIA** — fora do MVP por decisão de pivô
  (01/01/2027); podem voltar pós-MVP como "modo estudo/concursos", se fizerem sentido
- Parecer jurídico, análise de caso concreto, jurisprudência e doutrina — a v1 consulta
  **somente texto normativo oficial** cadastrado pelo usuário
- SaaS multiusuário, cadastro, login/OAuth, deploy público para terceiros, cobrança
- Microserviços, Kafka, Kubernetes
- Frontend completo (SPA) — foco é a API e a IA; interface mínima a decidir
- Spring Security — avaliação na **Sprint 6 (Robustez)**, com caso de uso de proteção real
  (rede/API exposta); o MVP é local e single-user por desenho
- Spring AI — reavaliação via **ADR** após a Sprint 4 (RAG funcionando): manter
  `AiProvider` manual vs. adotar Spring AI
- Flyway — entra **junto com PostgreSQL/produção** (primeira migration estável, na Sprint 7)

## 6. Métricas de sucesso

| # | Métrica | Meta | Como medir |
|---|---------|------|------------|
| 1 | Acurácia de citação | ≥ 80% (16/20) | Dataset de 20 perguntas sobre o CDC com artigo esperado; medição inicial na Sprint 4, formalização na Sprint 7 |
| 2 | Rastreabilidade | 100% | Toda resposta exibe diploma + artigo e o trecho-fonte usado |
| 3 | Tempo de resposta local | < 10 s (média) | Cronômetros no console com `llama3.2:3b` (ajustar após medição real) |
| 4 | Processo | 8 sprints entregues | 100% das entregas via issue → branch → PR → `Closes #N` |
| 5 | Vitrine | Publicada | Vídeo demo curto + README final + post de apresentação |

## 7. Premissas e restrições

- Java 21 (Azul Zulu) · Spring Boot 4.1.3 · Maven · Windows 11 · 12 GB de RAM
- IA local: `llama3.2:3b` (chat) e `nomic-embed-text` (embeddings) via Ollama
- Orçamento financeiro: **R$ 0** — ferramentas open source e local
- Corpus inicial restrito ao CDC (Lei nº 8.078/1990) em texto oficial de domínio público;
  novos diplomas entram pelo cadastro, sem novo código
- Ritmo de 5 horas/semana; datas deste charter são tetos, não agenda
- Desenvolvedor júnior em formação: qualidade de aprendizado > velocidade

## 8. Riscos e mitigação

| Risco | Impacto | Mitigação |
|-------|---------|-----------|
| Alucinação jurídica (artigo ou regra inventada) | Resposta errada com aparência de oficial | Citação obrigatória (métrica 2), recusa sem fonte, disclaimer, dataset com artigo esperado (métrica 1) |
| Qualidade do modelo 3B insuficiente | Respostas fracas ou citações erradas | Prompt engineering; gate objetivo das 20 perguntas; troca de modelo sem reescrever código (`AiProvider`) |
| Texto legal desatualizado ou revogado | Consulta sobre norma que não vale mais | Metadados de fonte oficial + número/ano + data de ingestão no cadastro; reindexação sob demanda (Sprint 4) |
| Formatação irregular do texto oficial | Chunking por artigo falha em casos extremos | Parser por padrões de artigo testado com fixtures do CDC; artigo longo dividido por parágrafo/inciso |
| Escopo inflar ("só mais uma lei", "só mais uma feature") | Projeto empaca na metade | Este charter + fora do escopo explícito + PRs pequenos + corpus inicial fechado no CDC |
| Interrupções prolongadas (festas, viagens) | Projeto parado sem data de volta | Milestones com data visível no GitHub; retomada por issues pequenas; re-baseline documentado sem culpa |
| Dependência de Ollama/setup local | Barreira para recrutador testar | Guia de setup de 5 minutos no README + vídeo demo |

## 9. Cronograma (rolling forecast — estimativas, não contrato)

5 horas/semana de dedicação; alvo de v1.0.0 em 30 de abril de 2027. As datas são o
re-baseline do Cenário B, mantidas no pivô: **começar pequeno** (somente CDC), crescer
por funcionalidades nas sprints — nunca por alargamento de escopo dentro de uma sprint.
Terminar antes antecipa a próxima sprint.

| Marco | Alvo estimado (até) | Status |
|-------|---------------------|--------|
| Sprint 1 — Fundação | concluída (nov/2026) — base reaproveitada no pivô | concluída |
| Sprint 2 — Base (CRUD + API) | 18/01/2027 | em andamento (replanejamento LexFonte primeiro) |
| Sprint 3 — IA plugável (`AiProvider` + Ollama) | 01/02/2027 | planejada |
| Sprint 4 — RAG jurídico com citação (início previsto 02/02/2027) | 01/03/2027 | planejada |
| Sprint 5 — Consulta (histórico, feedback, exportação) | 15/03/2027 | planejada |
| Sprint 6 — Robustez (disclaimer, erros, segurança básica) | 29/03/2027 | planejada |
| Sprint 7 — Qualidade e entrega (dataset, Docker, CI) | 19/04/2027 | planejada |
| Sprint 8 — Portfólio (demo, README final, post) → **v1.0.0** | **30/04/2027** | planejada |

**Checkpoint oficial:** fim da Sprint 4 (RAG jurídico), previsto para ~01/03/2027 —
revisão de velocidade real vs. planejado e da acurácia de citação medida; ajuste dos
marcos seguintes se necessário. Maior risco: o RAG (chunking jurídico + citação correta).

## 10. Processo e governança

- **Commits:** Conventional Commits (`feat`, `fix`, `docs`, `test`, `refactor`, `build`, `ci`, `chore`)
- **Versionamento:** SemVer (`v0.x.y` até a maturidade do MVP; `v1.0.0` ao fechar as 8 sprints)
- **Fluxo:** `main` + branch `feature/issue-XX-nome-curto` → Pull Request → merge
- **Rastreabilidade:** toda PR referencia issue (`Closes #N`); issues nascem das user stories em `docs/user-stories.md`
- **Rever este charter a cada fim de sprint** — métricas, cronograma e escopo são revistos, nunca arquivados na gaveta
- **18 issues** derivadas das user stories (faixa saudável 12–18); a identidade LexFonte
  (nome do repositório, pacote Java e aplicação) é aplicada na Etapa 2 do replanejamento
  e na US01 da Sprint 2
- **ADRs:** decisões de arquitetura registradas em `docs/adr/` quando relevantes
  (ex.: suporte a PDF na ingestão; Spring AI após a Sprint 4)

## 11. Definição de sucesso do MVP

Todas as métricas da seção 6 verificadas e publicadas no README (incluindo o resultado
do dataset de 20 perguntas do CDC); RFs principais entregues via PRs rastreáveis;
documentação da pasta `docs/` atualizada; demo em vídeo disponível; disclaimer
jurídico presente no README e nas respostas exportadas.
