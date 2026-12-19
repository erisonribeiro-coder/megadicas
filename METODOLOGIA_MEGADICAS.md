# Megadicas — Metodologia Completa de Análise, Regras e Prompt de Transferência

Este documento reúne todas as instruções, critérios de análise, regras de negócio, fontes de dados, arquitetura das 5 abas e lógica de funcionamento do aplicativo **Megadicas (v105)**, pronto para ser copiado e colado em outra inteligência artificial (como Lovable, Claude, Genspark, etc.).

---

## 1. Visão Geral do Projeto
* **Nome:** Megadicas
* **Formato:** Aplicativo web em arquivo único (**HTML + CSS + JavaScript**), com estilos inline, persistência em `localStorage` e exportação/importação de backup em **JSON**.
* **Plataforma principal:** Google Chrome no Android (com suporte a atalho na tela inicial / PWA).
* **Chave de armazenamento atual (`v105`):** `megadicas_hub_v147_dec16_v105`
* **Abas ativas (5 abas):**
  1. **TV** (`guia`) — Grade de jogos da TV/streaming, 1 múltipla protegida do dia, jogo único destaque e análises individuais.
  2. **Fut Enkis** (`enkis`) — Bilhetes importados da metodologia Enkis (Conservadora 10%, Moderada 5% e Simples de Valor 10%).
  3. **MegaMultiplas** (`mega`) — Bilhetes de 4 jogos no padrão FlashPredict.
  4. **Top** (`top`) — Triplas (3 jogos) selecionadas entre os melhores palpites das abas, com **Odd mínima de 3,00**.
  5. **Gestão** (`gestao`) — Painel consolidado com KPIs (Hoje, Ontem, 7 dias, Mês, Acumulado), Win Rate por aba, Meta/Stop diário e calendário interativo mensal.

---

## 2. Regras de Ouro & Filtros Obrigatórios

### 2.1. Proibição de Jogos Femininos (`stripWomensMatchesFromHub`)
* **Regra:** Nenhum jogo ou competição feminina deve aparecer nas abas.
* **Critério de filtragem:** Remover automaticamente confrontos ou ligas que contenham:
  `(F)`, `W` isolado, `women`, `feminino`, `feminina`, `uwcl`, `champions league w`, `superliga feminina`, `paulistão feminino`, `paulistao feminino`.

### 2.2. Prioridade do Fut Enkis & Anti-Repetição Cross-Market
* **Prioridade:** O **Fut Enkis** tem prioridade absoluta sobre o par `(data + jogo + mercado)`.
* **Regra de não repetição:** Em **TV**, **MegaMultiplas** e **Top**, é **proibido** repetir exatamente o mesmo `(jogo + mercado)` já presente no Fut Enkis naquele dia, ou duplicar o mesmo `(jogo + mercado)` dentro do mesmo bilhete.
* **Exceção permitida:** O mesmo jogo **pode** aparecer em outra aba desde que use um **mercado diferente** (exemplo: Fut Enkis usa `Liverpool -> over 0.5`; TOP usa `Liverpool 1/FT`; Mega usa `Over 1.5 Gols`).

### 2.3. Padronização de Mercados (`canonMarketKey`)
Os mercados são normalizados para evitar duplicidade semântica:
* `1 -> over 0.5` → `MKT_HOME_O05` (Casa marca +0.5 gol)
* `2 -> over 0.5` → `MKT_AWAY_O05` (Visitante marca +0.5 gol)
* `1 -> under 3.5` → `MKT_HOME_U35`
* `2 -> under 3.5` → `MKT_AWAY_U35`
* `over 1.5` / `+1.5` → `MKT_O15`
* `over 2.5` / `+2.5` → `MKT_O25`
* `under 2.5` / `under 3.5` → `MKT_U25` / `MKT_U35`
* `btts` / `ambas marcam` / `gg` → `MKT_BTTS`
* `1X` → `MKT_1X` (Casa ou Empate)
* `X2` → `MKT_X2` (Empate ou Fora)
* `1 / FT`, `vence`, `ML` → `MKT_WIN_1`

### 2.4. Padronização de Nomes de Times (`canonTeam` / `TEAM_ALIASES`)
Antes de comparar confrontos ou sincronizar placares entre abas, remover acentos, sufixos como `FC`, `SC`, `AC`, `CF`, `CD`, `SD`, `RC`, `club`, `de`, `da`, `do` e mapear apelidos comuns (`Man City`, `Man Utd`, `PSG`, `Dortmund`, `Al Hilal`, `Al Nassr`, etc.).

---

## 3. Gestão de Banca e Regras por Aba

| Aba | Banca Base Padrão | Estrutura dos Bilhetes | Stake Padrão |
| :--- | :--- | :--- | :--- |
| **TV (Múltiplas)** | R$ 100,00 | 1 múltipla protegida por dia (3 jogos, odd ~2,06–2,28) | R$ 10,00 (10%) |
| **TV (Individuais)** | R$ 100,00 | 1 Jogo Único destaque + Análises individuais | R$ 10,00 (único) / R$ 5,00 (análises) |
| **Fut Enkis (Múltiplas)** | R$ 100,00 | Bilhete 01 Conservador (10%) + Bilhete 02 Moderado (5%) | R$ 10,00 / R$ 5,00 |
| **Fut Enkis (Simples)** | R$ 100,00 | Bilhete 03 Simples de Valor (Odd ≥ 1,70) | R$ 10,00 (10%) |
| **MegaMultiplas** | R$ 100,00 | 4 jogos por bilhete (padrão FlashPredict) | R$ 10,00 |
| **Top** | R$ 100,00 | 3 jogos por bilhete com **Odd Total ≥ 3,00** | R$ 10,00 |
| **Gestão Geral** | Consolidada | Meta diária padrão: **R$ 30,00** · Stop diário: **R$ 25,00** | — |

* **Sincronização automática:** Ao alterar o placar (`X-Y`) ou status (`GREEN` / `RED` / `PEND`) de um jogo em qualquer aba, o aplicativo recalcula automaticamente o status da perna e do bilhete inteiro em todas as abas onde o confronto aparece.

---

## 4. Fontes de Dados, Placares e APIs

O botão **🔄 Atualizar** executa uma rotina em cascata para buscar placares ao vivo/encerrados e avaliar os palpites automaticamente:

1. **ESPN Scoreboard API (primária, sem chave):**
   * `https://site.api.espn.com/apis/site/v2/sports/{liga}/scoreboard?dates={YYYYMMDD}`
   * Cobre futebol (`soccer/all`, Premier League, LaLiga, Serie A, Bundesliga, Ligue 1, Liga Portugal, Eredivisie, Süper Lig, Copa del Rey, EFL Cup, Coppa Italia, Saudi League, Liga MX, MLS, Champions/Europa/Conference League) e basquete (`basketball/nba`).
2. **Flashscore Feed (fallback textual / proxy):**
   * `https://www.flashscore.com.br/` via fallback CORS (`allorigins.win` e `codetabs.com`).
3. **FotMob Multi-League API:**
   * `https://www.fotmob.com/api/matches?date={YYYYMMDD}&timezone=America%2FSao_Paulo`
4. **TheSportsDB API (fallback):**
   * `https://www.thesportsdb.com/api/v1/json/3/eventsday.php?d={YYYY-MM-DD}&s=Soccer` (e `Basketball`).
5. **The Odds API (opcional, com chave do usuário):**
   * `https://api.the-odds-api.com/v4/sports/{sport}/odds/?apiKey={KEY}&regions=eu,uk&markets=h2h,totals&oddsFormat=decimal`
   * Atualiza automaticamente cotações reais de `Over 1.5` (`totals`) e `h2h`.

---

## 5. Prompt Pronto para Copiar e Colar na Outra IA

```text
Você é meu assistente técnico e analista esportivo responsável por manter e evoluir o projeto "Megadicas" (arquivo único index.html / megadicas-v105.html).

Siga rigorosamente estas regras:
1. Formato: entregue sempre um aplicativo web single-file (HTML + CSS + JS inline), tema claro, mobile-first (Android Chrome), com localStorage persistence e backup/restauração em JSON.
2. Abas obrigatórias (5): TV, Fut Enkis, MegaMultiplas, Top e Gestão.
3. Filtro obrigatório: NÃO inclua nenhum jogo feminino (remover (F), W, Women, UWCL, Champions League W, Paulistão Feminino, Superliga Feminina).
4. Prioridade e anti-repetição: Fut Enkis tem prioridade. Não repita o mesmo (jogo + mercado) no mesmo dia entre Fut Enkis e as demais abas (TV, MegaMultiplas, Top), mas permita o mesmo jogo se o mercado for diferente.
5. Regras de bilhetes:
   - TV: 1 múltipla protegida de 3 jogos por dia + 1 jogo único destaque + lista de análises.
   - Fut Enkis: Conservadora (10%), Moderada (5%) e Simples de Valor (10%, odd >= 1,70).
   - MegaMultiplas: 4 jogos por bilhete (padrão FlashPredict).
   - Top: 3 melhores jogos por bilhete com odd total mínima de 3,00.
   - Gestão: KPIs de Hoje, Ontem, 7 dias, Mês, Acumulado, Win Rate por aba, Meta diária (R$ 30), Stop diário (R$ 25) e calendário mensal interativo.
6. Atualização de resultados: use buscas na web / Flashscore / ESPN / FotMob / TheSportsDB para preencher placares no formato "X-Y", reavaliando automaticamente GREEN/RED/PEND em todas as abas.
7. Mantenha TODO o histórico de jogos passados (03/12/2026 até 17/12/2026) preservado dentro de DEFAULT_HUB no arquivo megadicas-v105.html.
```
