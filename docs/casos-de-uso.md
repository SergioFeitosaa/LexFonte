# LexFonte — Casos de Uso

| | |
|---|---|
| **Versão** | 1.0 |
| **Data** | 01 de janeiro de 2027 |
| **Autor** | Sérgio Feitosa |
| **Referências** | `docs/requisitos.md` · `docs/user-stories.md` · `docs/project-charter.md` |
| **Ator principal** | Usuário (single-user, na própria máquina) |
| **Status** | Aprovado no pivô de 01/01/2027 (domínio jurídico; corpus inicial: CDC) |

## UC01 — Cadastrar e remover diploma legal

**Objetivo:** montar a base de legislação consultável.
1. O usuário cadastra um diploma informando título, tipo de norma, número/ano (ex.: `8.078/1990`)
   e a fonte oficial (URL).
2. O sistema valida os dados, persiste o diploma com status `CADASTRADO` e devolve seu identificador.
3. O usuário pode listar os diplomas cadastrados (com status) e remover qualquer um deles.

**Alternativas:** dados inválidos → erro 4xx acionável, nada é salvo. Remoção de diploma já
indexado apaga também seus trechos indexados (a partir da Sprint 4).

## UC02 — Indexar diploma (ingestão + chunking jurídico)

**Objetivo:** transformar o arquivo de texto de um diploma em trechos pesquisáveis.
1. O usuário envia o arquivo de texto (TXT/Markdown) de um diploma já cadastrado.
2. O sistema extrai o texto, divide em trechos por artigo (parágrafo/inciso quando o artigo for
   longo), preservando diploma, número/ano, artigo, parágrafo, inciso e ordem.
3. O sistema gera o embedding de cada trecho via provedor de IA configurado.
4. O diploma termina com status `INDEXADO` — ou `ERRO` com motivo legível, podendo ser reenviado.

**Alternativas:** formato não suportado ou texto sem artigos reconhecíveis → erro acionável,
diploma **não** é marcado como indexado.

## UC03 — Consultar a legislação com citação

**Objetivo:** responder à pergunta do usuário somente com base nos trechos recuperados.
1. O usuário faz uma pergunta em linguagem comum, podendo limitar a busca a um diploma específico.
2. O sistema gera o embedding da pergunta e busca os trechos mais relevantes (similaridade semântica).
3. O sistema gera a resposta **exclusivamente** a partir desses trechos, exibindo para cada afirmação
   a citação (diploma + número/ano + artigo, parágrafo/inciso quando houver) e o trecho correspondente.
4. A resposta é exibida com o disclaimer de consulta informativa.

**Alternativas:** (a) nenhum trecho relevante → recusa explícita ("não há texto legal suficiente
na base para essa pergunta"), sem resposta inventada; (b) provedor de IA indisponível → erro
amigável com diagnóstico, sem resposta inventada.

## UC04 — Avaliar a resposta (feedback duplo)

**Objetivo:** registrar a qualidade percebida e a qualidade da citação.
1. Diante de uma resposta exibida, o usuário registra se ela foi útil (sim/não) e se a citação
   está correta (sim/não), com comentário opcional.
2. O sistema vincula o feedback àquela consulta específica.

**Alternativas:** nenhuma avaliação → a consulta fica registrada normalmente; feedback é sempre opcional.

## UC05 — Exportar consulta

**Objetivo:** gerar um registro portátil da consulta com suas fontes.
1. O usuário escolhe uma consulta do histórico e solicita a exportação.
2. O sistema gera um arquivo Markdown com pergunta, resposta, citações, trechos-fonte,
   fonte oficial e disclaimer.

## UC06 — Rever o histórico de consultas

**Objetivo:** retomar pesquisas anteriores com as mesmas citações da época.
1. O usuário lista o histórico (pergunta, resposta, citações, instante), da mais recente para a mais antiga.
2. Ao abrir uma consulta, o sistema exibe exatamente o que foi respondido e citado naquele momento.

## Rastreabilidade — UC × RF × Sprint

| Caso de uso | Requisitos | Sprint |
|------------|------------|--------|
| UC01 Cadastrar/remover diploma | RF01–RF03 | 2 (registro) / 4 (trechos) |
| UC02 Indexar diploma | RF04–RF07 | 4 |
| UC03 Consultar com citação | RF08–RF10, RF15–RF18 | 3 (IA plugável) / 4 (RAG) |
| UC04 Avaliar resposta | RF12, RF13 | 5 |
| UC05 Exportar consulta | RF14 | 5 |
| UC06 Histórico | RF11 | 5 |
