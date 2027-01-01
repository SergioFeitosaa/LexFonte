# LexFonte — User Stories

| | |
|---|---|
| **Versão** | 1.0 |
| **Data** | 01 de janeiro de 2027 |
| **Autor** | Sérgio Feitosa |
| **Referências** | `docs/project-charter.md` · `docs/requisitos.md` · `docs/casos-de-uso.md` |
| **Status** | Aprovado no pivô de 01/01/2027 (domínio jurídico; corpus inicial: CDC) |

## Convenções

- Formato: **Como** *ator*, **quero** *função*, **para** *benefício*.
- Cada história tem: Sprint · RFs · UC relacionado · épico entre colchetes.
- Critérios de aceite em **Dado/Quando/Então** — são o Definition of Done da issue e do PR.
- Cada história ≈ 1 issue ≈ 1 PR. Meta: 18 histórias (faixa saudável 12–18).
- Épicos: `BASE` (fundação CRUD/API + identidade LexFonte) · `AI` (IA plugável) · `RAG`
  (RAG jurídico) · `CONSULT` (histórico, feedback, exportação) · `ROBUST` · `OPS`
  (qualidade/entrega) · `PORTFOLIO`.
- A coluna **Issue** da rastreabilidade é preenchida com os números reais na Etapa 2
  do replanejamento (criação das issues no GitHub) — nunca antes, nunca por estimativa.

---

## Épico BASE — Fundação CRUD e API (Sprint 2)

### US01 — Identidade LexFonte na base de código
**Como** desenvolvedor, **quero** a base renomeada para LexFonte (pacote `com.sergiofeitosa.lexfonte`,
classe principal `LexFonteApplication`, artefato e nome da aplicação), **para** que código,
repositório e documentação apresentem um único produto depois do pivô.

**Sprint 2** · RNF08 · Épico BASE — *tarefa técnica (chore), sem regra de negócio nova*

**Critérios de aceite**
- Dado o projeto da Sprint 1, Quando aplico a renomeação, Então pacote, classe principal,
  `pom.xml` e configuração da aplicação usam a identidade LexFonte — nenhuma regra de negócio muda.
- Dado o build completo, Quando `mvnw test` roda, Então todos os testes passam (incluindo o teste de contexto).

### US02 — Domínio e persistência de diplomas legais
**Como** desenvolvedor, **quero** a entidade `LegalDocument` (diploma legal) persistida em H2
com Spring Data JPA, **para** que os diplomas sobrevivam a reinícios e sirvam de base ao CRUD
e, depois, à indexação jurídica.

**Sprint 2** · RF01 (parcial), RF02 (parcial) · UC01 · Épico BASE

**Critérios de aceite**
- Dado o modelo de domínio, Quando um `LegalDocument` é criado, Então ele tem identificador,
  título, tipo de norma, número/ano (texto, ex.: `8.078/1990`), fonte oficial (URL) e status
  (`CADASTRADO`, `INDEXING`/`INDEXANDO`, `INDEXED`/`INDEXADO`, `ERROR`/`ERRO` — valores finais
  definidos na issue); nesta sprint todo diploma nasce `CADASTRADO`, pois a indexação chega na Sprint 4.
- Dado o H2 em desenvolvimento, Quando a aplicação inicia, Então o schema é criado e os dados
  persistem entre reinícios (configuração documentada).
- Dado o repositório Spring Data JPA, Quando rodo os testes, Então criar, buscar, listar e
  remover diplomas funciona de forma determinística.
- Dado o build completo, Quando `mvnw test` roda, Então todos os testes passam sem rede, GPU ou Ollama envolvidos.

### US03 — CRUD REST de diplomas legais
**Como** usuário, **quero** cadastrar, listar e remover diplomas legais por uma API REST,
**para** montar minha base de legislação antes de a IA entrar.

**Sprint 2** · RF01, RF02, RF03 (registro) · UC01 · Épico BASE

**Critérios de aceite**
- Dado título, tipo, número/ano e fonte oficial válidos, Quando envio `POST /api/legal-documents`,
  Então o diploma é registrado com status `CADASTRADO` e recebo a confirmação com seu identificador
  (o envio do arquivo e a indexação entram na Sprint 4).
- Dado um cadastro inválido (ex.: título vazio), Quando envio, Então recebo erro 4xx com mensagem
  acionável — nada é salvo.
- Dado diplomas cadastrados, Quando chamo `GET /api/legal-documents`, Então vejo título, tipo,
  número/ano, fonte e status de cada um.
- Dado um diploma existente, Quando chamo `DELETE /api/legal-documents/{id}`, Então o registro é
  removido e a listagem reflete isso.
- Dado os endpoints, Quando rodo os testes, Então controller e service têm testes determinísticos,
  sem rede, GPU ou Ollama.

---

## Épico AI — IA plugável (Sprint 3)

### US04 — AiProvider com Stub de desenvolvimento
**Como** desenvolvedor, **quero** uma interface `AiProvider` com implementação Stub determinística,
**para** desenvolver e testar sem depender de modelos ou hardware de IA.

**Sprint 3** · RF15, RF16 · Épico AI

**Critérios de aceite**
- Dado o provedor Stub configurado, Quando a aplicação inicia, Então responde de forma determinística
  e previsível, sem chamadas externas.
- Dado o Stub, Quando rodo os testes, Então não há rede, GPU ou Ollama envolvidos.
- Dado o tipo da interface, Quando mudo o provedor na configuração, Então o código de negócio não muda.

### US05 — Provedor Ollama (chat e embeddings)
**Como** desenvolvedor, **quero** um `AiProvider` Ollama com `llama3.2:3b` (chat) e
`nomic-embed-text` (embeddings), **para** usar IA localmente, de graça, com zero dependência de nuvem.

**Sprint 3** · RF17, RF18 · Épico AI

**Critérios de aceite**
- Dado o Ollama instalado localmente, Quando configuro o provider `ollama` na aplicação, Então chat
  e embeddings usam o modelo local.
- Dado o provedor Ollama configurado, Quando gero embeddings de um texto, Então recebo um vetor de
  dimensão compatível com o armazenamento.
- Dado o Ollama desligado, Quando chamo o provedor, Então erro amigável é registrado — nunca resposta inventada.
- Dado a troca de provedor somente por configuração, Quando alterno Stub ↔ Ollama, Então nenhuma
  classe de negócio é recompilada para isso.

---

## Épico RAG — RAG jurídico com citação (Sprint 4)

### US06 — Ingestão do diploma e chunking por artigo
**Como** usuário, **quero** enviar o arquivo de texto de um diploma cadastrado e vê-lo indexado,
**para** consultar a lei sem manuseio manual de trechos.

**Sprint 4** · RF04, RF05, RF06, RF07 · UC02 · Épico RAG

**Critérios de aceite**
- Dado um diploma `CADASTRADO`, Quando envio seu arquivo TXT/Markdown (`POST /api/legal-documents/{id}/upload`),
  Então a ingestão roda e o diploma termina `INDEXADO` (ou `ERRO` com motivo legível).
- Dado o texto de um diploma, Quando o chunking roda, Então cada trecho corresponde a um artigo —
  ou a um parágrafo/inciso de artigo longo — com metadados completos (diploma, número/ano, artigo,
  parágrafo, inciso, ordem no documento).
- Dado um arquivo em formato ainda não suportado, Quando envio, Então recebo erro acionável —
  nunca um `INDEXADO` falso. (PDF: suportar ou não é decisão da Sprint 4 registrada em ADR; TXT/Markdown
  é o caminho garantido do MVP.)
- Dado o provedor de embeddings disponível, Quando a indexação conclui, Então cada trecho tem seu
  embedding persistido.
- Dado o parser jurídico, Quando rodo os testes com fixtures de artigos no padrão do CDC, Então os
  metadados de artigo/parágrafo/inciso são extraídos de forma determinística.

### US07 — Busca semântica com filtro por diploma
**Como** usuário, **quero** que a consulta considere somente os trechos relevantes — e, se eu quiser,
somente dentro de um diploma específico — **para** receber respostas ancoradas no texto certo.

**Sprint 4** · RF08 · UC03 · Épico RAG

**Critérios de aceite**
- Dado diplomas indexados, Quando faço uma pergunta sem filtro, Então a busca retorna os trechos
  mais relevantes de toda a base, em ordem de relevância.
- Dado dois diplomas indexados, Quando faço uma pergunta com filtro por diploma, Então nenhum trecho
  de outro diploma aparece no resultado.
- Dado uma base vazia ou sem trecho minimamente relevante, Quando busco, Então o resultado é vazio
  de forma explícita (base para a recusa da US08) — nunca um trecho aleatório disfarçado de relevância.
- Dado o provedor de embeddings, Quando rodo os testes com vetores sintéticos determinísticos, Então a
  ordenação por relevância é reproduzível sem rede, GPU ou Ollama real.

### US08 — Consulta jurídica com citação e recusa sem fonte
**Como** usuário, **quero** perguntar em linguagem comum sobre a legislação cadastrada e receber a
resposta citando a lei e o artigo exatos, **para** confiar no texto e poder conferir a fonte.

**Sprint 4** · RF09, RF10 · UC03 · Épico RAG

**Critérios de aceite**
- Dado o CDC indexado, Quando pergunto algo como "qual é o prazo para desistir de uma compra feita
  fora do estabelecimento?", Então recebo resposta curta com a citação no formato
  *Código de Defesa do Consumidor (Lei nº 8.078/1990), Art. 49* e o trecho-fonte correspondente.
- Dado nenhum trecho relevante na base, Quando pergunto, Então recebo a recusa explícita
  ("não há texto legal suficiente na base para essa pergunta") — zero norma inventada.
- Dado o provedor de IA indisponível, Quando pergunto, Então erro amigável + log — nunca resposta inventada.
- Dado uma resposta exibida, Quando a leio, Então ela carrega o disclaimer de consulta informativa
  (RN03/RNF03) junto das citações.

---

## Épico CONSULT — Consulta: histórico, feedback e exportação (Sprint 5)

### US09 — Histórico de consultas
**Como** usuário, **quero** rever as consultas já feitas (pergunta, resposta e citações), **para**
retomar pesquisas e comparar respostas ao longo do tempo.

**Sprint 5** · RF11 · UC06 · Épico CONSULT

**Critérios de aceite**
- Dado consultas realizadas, Quando listo o histórico, Então vejo pergunta, resposta, citações e
  instante de cada consulta, da mais recente para a mais antiga.
- Dado uma consulta do histórico, Quando a abro, Então os trechos citados são os mesmos exibidos na época.

### US10 — Feedback duplo: útil? e citação correta?
**Como** usuário, **quero** avaliar separadamente se a resposta foi útil e se a citação está correta,
**para** sinalizar a qualidade percebida e a qualidade do RAG em canais diferentes.

**Sprint 5** · RF12, RF13 · UC04 · Épico CONSULT

**Critérios de aceite**
- Dado uma resposta exibida, Quando registro "útil" sem comentário, Então o feedback é gravado sem atrito.
- Dado uma resposta exibida, Quando marco "citação incorreta" com comentário, Então o sinal e o
  comentário ficam vinculados àquela consulta (nunca ao diploma inteiro).
- Dado nenhuma avaliação, Quando a sessão termina, Então a consulta segue normalmente — feedback é sempre opcional (RN05).

### US11 — Exportação da consulta em Markdown
**Como** usuário, **quero** exportar uma consulta completa em Markdown, **para** guardar, compartilhar
ou colar o registro (pergunta + resposta citada + disclaimer) em anotações e documentos.

**Sprint 5** · RF14 · UC05 · Épico CONSULT

**Critérios de aceite**
- Dado uma consulta do histórico, Quando solicito a exportação, Então recebo um Markdown com a
  pergunta, a resposta, as citações (diploma + artigo), os trechos-fonte, a fonte oficial e o disclaimer.
- Dado o arquivo exportado, Quando o abro em qualquer editor Markdown, Então está íntegro e legível
  sem nenhum processamento adicional.

---

## Épico ROBUST — Robustez (Sprint 6)

### US12 — Erros claros, validações e segurança básica
**Como** usuário, **quero** mensagens de erro claras e previsíveis e o sistema com exposição mínima,
**para** nunca ficar no escuro diante de uma falha nem expor dados sem necessidade.

**Sprint 6** · RNF03, RNF06 · Épico ROBUST

**Critérios de aceite**
- Dado um arquivo acima do tamanho máximo ou em formato não suportado, Quando envio, Então erro com
  mensagem acionável — nada é persistido pela metade.
- Dado o Ollama indisponível, Quando qualquer IA é chamada, Então erro com diagnóstico acionável +
  log estruturado — nunca resposta inventada.
- Dado um diploma corrompido ou sem artigos reconhecíveis, Quando indexo, Então o diploma fica `ERRO`
  com motivo legível e o sistema segue estável.
- Dado qualquer exceção não tratada, Quando ocorre, Então o global exception handler responde JSON
  padronizado — nunca stacktrace no cliente.
- Dado o Actuator em uso, Quando confiro a configuração, Então apenas `health` e `metrics` estão
  expostos (Sprint 7) e nenhum segredo ou dado sensível está no repositório.

---

## Épico OPS — Qualidade e entrega (Sprint 7)

### US13 — Dataset de avaliação do CDC (20 perguntas de ouro)
**Como** desenvolvedor, **quero** um dataset de perguntas reais do CDC com o artigo esperado e um
relatório da acurácia de citação, **para** medir objetivamente a qualidade do RAG em vez de "achar que funciona".

**Sprint 7** · Métrica 1 · RNF07 · Épico OPS

**Critérios de aceite**
- Dado o arquivo do dataset, Quando o reviso, Então cada pergunta tem: diploma, pergunta em linguagem
  comum, artigo esperado e resposta curta esperada —curadas pelo autor a partir do texto oficial.
- Dado o CDC indexado, Quando rodo a avaliação, Então é gerado um relatório com a taxa de acerto
  (respostas que citaram o artigo esperado) e a lista de falhas pergunta a pergunta.
- Dado o relatório, Quando comparo com a meta do charter (≥ 80%), Então registro o resultado — ok ou não —
  sem ajustar o dataset para inflar a nota depois da medição.

### US14 — Métricas de uso via Actuator
**Como** desenvolvedor, **quero** métricas mínimas de uso em `/actuator/metrics`, **para** medir adoção
real (consultas e feedbacks) e alimentar o README final.

**Sprint 7** · RF19 · Épico OPS

**Critérios de aceite**
- Dado N consultas realizadas, Quando acesso `/actuator/metrics/lexfonte.questions`, Então leio o contador correto.
- Dado feedbacks recebidos, Quando acesso `/actuator/metrics/lexfonte.feedback`, Então leio a contagem agregada.
- Dado o Actuator, Quando confiro a exposição, Então `health` e `metrics` estão visíveis — e nenhum
  endpoint sensível é exposto (em conjunto com a US12).

### US15 — Infraestrutura de entrega (Docker + PostgreSQL + Flyway)
**Como** pessoa que clona o repositório, **quero** subir o sistema completo com um comando (Docker Compose),
**para** avaliar o projeto sem instalar nada além do Docker.

**Sprint 7** · RNF05 · Épico OPS

**Critérios de aceite**
- Dado o Docker instalado, Quando rodo `docker compose up`, Então app + PostgreSQL sobem juntos e
  `/actuator/health` responde `UP`.
- Dado o schema do banco, Quando o app sobe pela primeira vez, Então as migrations do Flyway criam as
  tabelas (primeira migration estável).
- Dado um clone limpo, Quando rodo o compose, Então o setup documentado no README funciona em até 5 minutos.

### US16 — CI no GitHub Actions
**Como** desenvolvedor, **quero** CI rodando build e testes a cada push/PR, **para** que "verde" seja
condição de merge — não opinião.

**Sprint 7** · RNF07 · Épico OPS

**Critérios de aceite**
- Dado um push em qualquer branch, Quando o pipeline roda, Então compila, testa e publica o resultado.
- Dado um PR aberto, Quando há falha de build/teste, Então o check fica vermelho e o merge é bloqueado
  (branch protection configurada no GitHub).
- Dado o pipeline verde, Quando faço merge, Então a `main` nunca fica vermelha — histórico confiável.

---

## Épico PORTFOLIO — Vitrine (Sprint 8)

### US17 — Vídeo demo + README final
**Como** recrutador, **quero** um vídeo de até 3 minutos e um README final com instruções testadas,
**para** avaliar o projeto em minutos e reproduzir tudo.

**Sprint 8** · Métrica 5 do charter · Épico PORTFOLIO

**Critérios de aceite**
- Dado o repositório público, Quando abro o README, Então vejo: proposta de valor (consulta jurídica com
  citação), demo embutida/link, setup testado em máquina limpa, arquitetura (`AiProvider`, chunking por
  artigo), resultado do dataset de avaliação, roadmap e o disclaimer jurídico.
- Dado o vídeo, Quando assisto, Então entendo em < 3 min: o problema, a solução, uma consulta real com a
  citação exibida na tela e a arquitetura em uma frase por camada.
- Dado a tag `v1.0.0`, Quando consulto Releases, Então encontro notas de release geradas a partir dos
  Conventional Commits.

### US18 — Post de apresentação no LinkedIn
**Como** autor, **quero** publicar um post de apresentação do projeto no LinkedIn, **para** amplificar
alcance com recrutadores e comunidade.

**Sprint 8** · Métrica 5 do charter · Épico PORTFOLIO

**Critérios de aceite**
- Dado a v1.0.0 publicada, Quando publico, Então o post explica o problema, o "porquê" (consulta jurídica
  confiável só com fonte citada), a arquitetura e os aprendizados — com link para o repositório.
- Dado o post no ar, Quando avalio o resultado, Então registro o alcance/engajamento obtidos de forma factual.

---

## Rastreabilidade — Story × UC × Sprint × Issue

| Story | UC / RF | Sprint | Épico | Issue |
|-------|---------|--------|-------|-------|
| US01 Identidade LexFonte | RNF08 | 2 | BASE | #21 |
| US02 Domínio e persistência | UC01 · RF01, RF02 (parcial) | 2 | BASE | #22 |
| US03 CRUD REST de diplomas | UC01 · RF01–RF03 | 2 | BASE | #23 |
| US04 AiProvider Stub | RF15, RF16 | 3 | AI | #24 |
| US05 Provedor Ollama | RF17, RF18 | 3 | AI | #25 |
| US06 Ingestão e chunking jurídico | UC02 · RF04–RF07 | 4 | RAG | #26 |
| US07 Busca semântica com filtro | UC03 · RF08 | 4 | RAG | #27 |
| US08 Consulta com citação e recusa | UC03 · RF09, RF10 | 4 | RAG | #28 |
| US09 Histórico de consultas | UC06 · RF11 | 5 | CONSULT | #29 |
| US10 Feedback duplo | UC04 · RF12, RF13 | 5 | CONSULT | #30 |
| US11 Exportação Markdown | UC05 · RF14 | 5 | CONSULT | #31 |
| US12 Robustez e segurança básica | RNF03, RNF06 | 6 | ROBUST | #32 |
| US13 Dataset de avaliação CDC | Métrica 1 · RNF07 | 7 | OPS | #33 |
| US14 Métricas Actuator | RF19 | 7 | OPS | #34 |
| US15 Docker + PostgreSQL + Flyway | RNF05 | 7 | OPS | #35 |
| US16 CI no GitHub Actions | RNF07 | 7 | OPS | #36 |
| US17 Vídeo demo + README final | Métrica 5 | 8 | PORTFOLIO | #37 |
| US18 Post de apresentação | Métrica 5 | 8 | PORTFOLIO | #38 |

**Nota (pivô de 01/01/2027):** as histórias do MentorIA (flashcards, quiz, modo socrático) saíram do
MVP e não aparecem aqui; voltam somente se entrarem no pós-MVP por decisão registrada. A numeração
das issues **não** seguirá a das stories (elas continuam a numeração histórica do repositório);
o rastreio oficial é esta tabela + a US citada no corpo de cada issue. As issues do LexFonte foram criadas sequencialmente na Etapa 2 (01/01/2027): US01=#21 … US18=#38.
