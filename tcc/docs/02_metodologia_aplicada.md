# Documento 2: Metodologia Aplicada à Pesquisa e ao Desenvolvimento do Framework

> **Projeto de Pesquisa (TCC / Artigo Científico):** *Evolução Autônoma de Artefatos de QA: Um Framework de Orquestração Multiagente para a Manutenção Resiliente de Testes em Ciclos de Entrega Contínua*  
> **Autor:** Guilherme Galvão von Schmalz | **Orientador:** Prof. Breno Holanda | **Instituição:** Centro Universitário Maurício de Nassau (UNINASSAU) — Engenharia da Computação (Recife, 2026)  
> **Escopo:** Enquadramento metodológico científico (*Design Science Research*), engenharia de requisitos formais (BDD + STRIPS/Prolog), desenho de arquitetura de testes E2E, protocolo experimental de injeção de falhas e mitigação de ameaças à validade.

---

## 1. Classificação Metodológica da Pesquisa

A presente investigação enquadra-se sob a seguinte taxonomia metodológica:
1. **Quanto à Natureza:** **Pesquisa Aplicada**, direcionada à solução de um gargalo industrial concreto — o *Imposto de Manutenção* (*Maintenance Tax*) de suítes End-to-End (E2E) em pipelines de Entrega Contínua (CI/CD).
2. **Quanto à Abordagem:** **Quali-Quantitativa (Mista)**, articulando modelagem lógico-semântica qualitativa de requisitos e falhas com mensuração quantitativa rigorosa (*FDA*, *TSR*, *NRR*, latência de execução em CI/CD e redução de MTTR).
3. **Quanto aos Objetivos:** **Exploratório-Descritiva e Construtiva**, estruturada pela concepção, implementação e validação empírica de um artefato computacional original.
4. **Quanto aos Procedimentos Técnicos:** Baseada no paradigma da **Design Science Research (DSR)** (Hevner et al., 2004; Peffers et al., 2007), combinado com **Experimentação Controlada por Injeção de Falhas (*Fault Injection / Mutation Testing*)** e **Observação *In Vivo* em Pipeline de Produção**.

---

## 2. Ciclos da *Design Science Research* (DSR) Aplicados ao Projeto

Seguindo o modelo processual de 6 etapas da DSR de Peffers et al. (2007), o desenvolvimento iterativo foi conduzido entre maio e novembro de 2026 conforme o fluxo abaixo:

```mermaid
flowchart TD
    E1["1. Identificação do Problema e Motivação<br/>• Maintenance Tax (60–80% do tempo de QA)<br/>• Problema do Oráculo & Oracle Displacement<br/>• Fragilidade de seletores DOM/CSS em SPAs"]
    E2["2. Definição dos Objetivos da Solução<br/>• Separar SCRIPT_DEFECT de SYSTEM_BUG<br/>• Garantir 100% de bloqueio de regressões reais<br/>• Evitar Test Mutilation por LLMs via Guardrails"]
    E3["3. Design e Desenvolvimento dos Artefatos<br/>• SUT Full-Stack (Frontend React + Backend Django)<br/>• Base da Verdade BDD + STRIPS/Prolog + Matriz<br/>• Suíte Playwright POM/AAA + Orquestrador Multiagente BDI"]
    E4["4. Demonstração Experimental<br/>• Benchmark Controlado de 3 Cenários (scenarios/)<br/>• Injeções reais no CI/CD GitHub Actions + AWS"]
    E5["5. Avaliação Empírica e Refinamento<br/>• Runs 43123293539 (CRD), 43336076861 (HOM)<br/>• Descoberta de Test Mutilation no PR #14 (43360198089)<br/>• Ciclo DSR corretivo: 6 Guardrails Estáticos + Reteste Integral"]
    E6["6. Comunicação Científica e Técnica<br/>• Monografia LaTeX ABNT2 (finance-app-tcc)<br/>• 5 Documentos Técnico-Acadêmicos & Logs Auditáveis"]

    E1 --> E2 --> E3 --> E4 --> E5
    E5 -. "Feedback Iterativo (Hardening PR #14 -> d505498)" .-> E3
    E5 --> E6
```

### 2.1 Rigor do Ciclo de Refinamento Empírico (Feedback DSR)

Um aspecto metodológico distintivo do projeto foi a retroalimentação imediata da **Etapa 5 (Avaliação)** sobre a **Etapa 3 (Design)**: durante a execução real da suíte completa de 33 testes (Run `43360198089`, 13/11/2026), a descoberta de que um modelo LLM sem travas estruturais removeu um teste inteiro e suprimiu asserções no PR candidato `#14` (`1aba50d`) motivou um segundo ciclo DSR de engenharia de confiabilidade — resultando no commit [`d505498`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework) com 6 guardrails estáticos e verificação integral de não-regressão no [`VerifierAgent`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/agents/verifier_agent.py).

---

## 3. Metodologia de Fundamentação Teórica e Normativa (`TEMP/`)

A concepção arquitetural apoiou-se na triangulação de duas bases documentais catalogadas no diretório [`TEMP/`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/TEMP/research_notes/01_contexto_qa_automacao_genai.md):

### 3.1 Referencial Normativo de Qualidade (Syllabi ISTQB / BSTQB)

Foram sintetizados em [`01_contexto_qa_automacao_genai.md`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/TEMP/research_notes/01_contexto_qa_automacao_genai.md) três documentos normativos localizados em `TEMP/knowledge-base_syllabuses/`:
1. **ISTQB CTFL 4.0 (*Certified Tester Foundation Level*):** Aplicação formal dos conceitos de cadeia *Erro $\rightarrow$ Defeito $\rightarrow$ Falha*, técnicas caixa-preta (Partição de Equivalência, Valor Limite, Tabela de Decisão para RBAC e Transição de Estados) e Paradoxo do Pesticida.
2. **ISTQB CT-TAS 1.0 (*Test Automation Strategy*):** Adoção da Pirâmide de Testes, padrão *Page Object Model* (POM), gerenciamento isolado de dados de teste (TDM via mocks de rota determinísticos) e controle rigoroso de *flakiness* sem esperas fixas.
3. **ISTQB CT-GenAI 1.1 (*Testing with Generative AI*):** Engenharia de prompts estruturada (Persona, Contexto, Instrução, Restrições, Saída JSON estrita), mitigação de alucinações via baixa temperatura (`temperature = 0.1` no analista, `0.2` padrão) e supervisão humana (*human-in-the-loop*) em alterações críticas.

### 3.2 Síntese Sistemática da Literatura Científica (Corpus `TEMP/papers/`)

A partir da triagem de 28 artigos e monografias em `TEMP/papers/`, consolidou-se em [`02_contexto_artigo_cientifico_papers.md`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/TEMP/research_notes/02_contexto_artigo_cientifico_papers.md) e [`main.tex`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-tcc/main.tex) uma revisão orientada a **5 eixos**:
1. **Automação Resiliente e Self-Healing:** Superação de XPath/CSS estáticos via análise de DOM/acessibilidade e LLMs (Kim & Kouatly, 2025; Abhichandani et al., 2025; Ibarra & McDaniel, 2025).
2. **Workflows Agênticos e Loops Reflexivos:** Arquitetura *Plan–Execute–Verify* e uso do padrão Reflexion/MCP (Witt & Inocencio, 2026).
3. **GenAI para QA e o Problema do Oráculo:** Risco de alucinação de asserções e *Oracle Displacement* (Barr et al., 2015; Li & Yuan, 2024; Molinelli et al., 2025; Bodicoat et al., 2025).
4. **Orquestração Multiagente:** Decomposição cognitiva especializada inspirada no framework **ARTeMIS** (Carvalho et al., 2025), demonstrando que a separação entre agentes de escrita e validação reduz drasticamente desvios semânticos ($ACC_m$ de 41% para 80%).
5. **CI/CD Adaptativo para QA:** Integração contínua como Quality Gate bloqueante contra regressões reais (Hyun et al., 2024).

---

## 4. Metodologia de Engenharia de Requisitos e Formalização Simbólica (BDD + STRIPS/Prolog)

Para solucionar o **Problema do Oráculo de Teste** — impedindo que agentes de IA tratem bugs reais de produto como meras alterações visuais — estabeleceu-se em [`finance-app-product`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-product/requirements/master_requirements.md) uma metodologia em quatro camadas formais (**Fonte Única da Verdade / Base da Verdade**):

### 4.1 Camada 1 — Requisitos Atômicos e Contratos de Interface
Extração e consolidação em [`master_requirements.md`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-product/requirements/master_requirements.md) de **77 especificações normativas** distribuídas pelos 7 módulos do SUT (**41 Requisitos Funcionais `RF-*`**, **24 Regras de Negócio `RN-*`** e **12 Restrições Técnicas `RT-*`**), acompanhadas de **44 mapeamentos na matriz de seletores semânticos** (Seção 7) e contratos arquiteturais REST/SPA em `system-under-test/architecture_and_contracts.md`.

### 4.2 Camada 2 — Histórias de Usuário em BDD (*Behavior-Driven Development*)
Modelagem das **26 User Stories** em arquivos Markdown dedicados dentro de `specifications/<modulo>/US-*.md`, descrevendo persona, objetivo de negócio, cenários positivos, cenários negativos e valores limite em sintaxe *Given–When–Then*.

### 4.3 Camada 3 — Formalização Matemática em Operadores STRIPS / Prolog
Cada História de Usuário foi convertida em um operador formal segundo o formalismo STRIPS (Fikes & Nilsson, 1971) no arquivo executável em Prolog [`planner/operadores_planejador.pl`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-product/planner/operadores_planejador.pl):

$$\text{Operador}(a) = \langle \text{Pre}(a), \text{Add}(a), \text{Del}(a) \rangle$$

Onde:
- $\text{Pre}(a)$: conjunto de predicados dinâmicos exigidos no estado corrente $S$ para que a ação $a$ seja legal ($S \models \text{Pre}(a)$);
- $\text{Add}(a)$: conjunto de literais positivos inseridos na transição $S' = (S \setminus \text{Del}(a)) \cup \text{Add}(a)$;
- $\text{Del}(a)$: conjunto de fatos invalidados após a execução de $a$.

**Critério Metodológico de Verificação Formal do Grafo de Estados:** Durante a fase de modelagem (conversa `8a8cfe7a-4719-438b-aab4-d62e6cd9edcf`, 10/10/2026), aplicou-se uma auditoria automatizada de alcançabilidade sobre o grafo STRIPS (*deadlock & orphan preconditions check*), identificando e eliminando *deadlocks* lógicos entre pré-condições consumidoras e pós-condições produtoras — incluindo a introdução do operador auxiliar de navegação [`navegar_para_tela(Usuario, TelaOrigem, TelaDestino)`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-product/planner/operadores_planejador.pl#L249-L253) — alcançando **27 operadores Prolog consistentes e 46 predicados dinâmicos (`:- dynamic`)** sem estados órfãos.

### 4.4 Camada 4 — Matriz Central de Rastreabilidade JSON
O arquivo [`traceability_matrix.json`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-product/traceability_matrix.json) vincula programaticamente cada arquivo `.spec.ts` do Playwright aos diretórios de especificação, listas de arquivos `US-*.md`, listas de arquivos `STRIPS_US-*.md` e códigos `RF-*/RN-*`. Essa estrutura permite que o [`AnalystAgent`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/agents/analyst_agent.py#L57-L113) recupere em tempo de execução o contexto normativo exato correspondente à suíte em falha.

---

## 5. Metodologia de Construção da Suíte E2E e Padrões de Engenharia de Testes

Os testes automatizados em [`finance-app-test-automation`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-test-automation/pages/HomePage.ts) foram estruturados segundo quatro princípios metodológicos destinados a maximizar o isolamento e a auditabilidade da autocura:

1. **Page Object Model (POM) Estrito:** Isolamento completo de localizadores DOM e métodos de interação em **10 classes TypeScript** (`pages/BasePage.ts` e 9 Page Objects especializados), mantendo os arquivos `tests/*.spec.ts` focados em orquestração comportamental e asserções semânticas. Esse desacoplamento permite que `90%+` das quebras por alteração de UI sejam curadas editando apenas o Page Object sem tocar nos arquivos `.spec.ts`.
2. **Padrão Arrange–Act–Assert (AAA):** Cada um dos **33 casos de teste** explicita formalmente suas 3 etapas em comentários estruturados: pré-condição/massa/mock (*Arrange*), ação de usuário (*Act*) e oráculo verificável (*Assert*).
3. **Network Mocking Determinístico (`page.route`):** Interceptação controlada das rotas REST (`/api/auth/*`, `/api/transactions/*`, `/api/dashboard/*`, `/api/users/*`, `/api/credit-cards/*`) para garantir execução rápida (`< 20s` local, `42.45s` no CI), reprodutibilidade absoluta e independência de banco de dados compartilhado em runners efêmeros de CI.
4. **Rastreabilidade Explícita nos Títulos de Teste:** Todos os testes carregam o prefixo identificador da História de Usuário (ex.: `'[US-CRD-01] ...'`, `'[US-HOM-02] ...'`), viabilizando tanto o mapeamento automático pelo Oráculo quanto o reteste cirúrgico com escape seguro de RegExp pelo `PlaywrightTestRunner`.

---

## 6. Protocolo Experimental de Validação (Benchmark + Simulações CI/CD *In Vivo*)

O desenho experimental adotou uma estratégia em dois níveis para controlar variáveis de confusão (*confounding variables*):

### 6.1 Nível 1 — Experimento Controlado com Cenários Isolados (`scenarios/`)
Concebido segundo os princípios de Experimentação em Engenharia de Software (Wohlin et al., 2012), o módulo [`scenarios/`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/scenarios/runner.py) aplica três tratamentos contrastantes em variáveis independentes distintas:
- **Tratamento T1 (`scenario_1_bug_real.py`):** Injeção de falha exclusivamente semântica de pós-condição STRIPS (`US-AUT-03`: falha de redirecionamento após logout) com seletores intactos $\rightarrow$ espera-se veto total à cura (`VN`).
- **Tratamento T2 (`scenario_2_melhoria_ui.py`):** Injeção de mutação estrutural de DOM mantendo o requisito funcional (`US-CFG-01`: botão refatorado para `<button role="switch">` Radix UI) $\rightarrow$ espera-se autocura autônoma e aprovação da pipeline (`VP`).
- **Tratamento T3 (`scenario_3_funcionalidade_mista.py`):** Tratamento fatorial misto contendo simultaneamente uma mutação cosmética autocurável (`US-TRN-01`, `aria-label`) e uma violação de regra de negócio (`RN-TRN-02`, ausência de `toastError` em valor `<= 0`) $\rightarrow$ espera-se cura isolada do script (`VP`) combinada com reprovação global do pipeline (`VN`).

### 6.2 Nível 2 — Experimentação *In Vivo* em Ambiente de Produção Simulada (CI/CD Real)
Em vez de restringir a avaliação a simulações locais com LLM mockado, o sistema completo foi acoplado ao pipeline real de entrega contínua do frontend ([`deploy.yml`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-frontend/.github/workflows/deploy.yml)) utilizando **`GeminiLLMProvider` (`gemini-3.1-flash-lite`)** sobre build compilado do React (`vite build` + `vite preview`) e Chromium real:
- **Experimento Vivo A (Run `43123293539` — Cartões de Crédito):** Commits reais no frontend (`ef5bbab`) alteraram o rótulo do botão de fatura (documentado via `RFC-UI-CRD-01` em `finance-app-product`) e injetaram regressão real de persistência em `handleTogglePaid`.
- **Experimento Vivo B (Run `43336076861` — Homepage e Menu Lateral):** Ciclo dual testando primeiro o bloqueio de bug real de ordenação (`US-HOM-02` com `Layout.tsx` antigo) e, após correção do frontend (`c22cd3a`), injetando intencionalmente o seletor legado `aside nav a span.uppercase` em [`HomePage.ts`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-test-automation/pages/HomePage.ts) (`3168a35`) para observar a cura, commit (`cb7e7d4`), criação de PR #10 e auto-merge (`a720e72`) em produção real.
- **Experimento Vivo C (Run `43360198089` — Stress Test da Suíte Completa & Estudo de Segurança):** Execução integral de 33 cenários E2E sob latência de runner real CI, capturando falha orgânica de sincronismo assíncrono em mocks e analisando o comportamento emergente do LLM no PR `#14` (`1aba50d`), fundamentando os guardrails determinísticos definitivos (`d505498`).

---

## 7. Análise de Ameaças à Validade (*Threats to Validity*) e Mitigações

| Categoria (Wohlin et al., 2012) | Ameaça Identificada | Estratégia de Mitigação Implementada na Pesquisa |
| :--- | :--- | :--- |
| **Validade Interna** | Uso de provedores mock nos testes locais em `scenarios/` e `tests/` poderia mascarar erros de parsing ou limites de cota de API reais | Execução obrigatória dos experimentos *in vivo* em GitHub Actions com API real (`GeminiLLMProvider` + cascata de 7 modelos) e implementação de fallback heurístico determinístico em `_parse_analysis_response()` |
| **Validade Interna** | Condições de corrida assíncronas (*flaky tests*) poderiam ser confundidas com bugs de sistema ou induzir mutilação de código | Padronização de asserções assíncronas via `await expect.poll(...)` (`5bbbee0`), proibição estática de `waitForTimeout` e imposição de 6 guardrails anti-mutilação no `VerifierAgent` (`d505498`) |
| **Validade de Construto** | Mensurar "taxa de testes verdes após autocura" isoladamente premiaria casos de *Oracle Displacement* (testes que passam porque asserções foram removidas) | Definição tripartite de métricas (**FDA + TSR + NRR**), obrigando auditoria contra Base da Verdade STRIPS e verificação estática de invariância na contagem de `test(...)`, `expect(...)` e mocks |
| **Validade Externa** | Avaliação centrada em uma única aplicação web (domínio financeiro React + Django) e um motor E2E (Playwright) | Arquitetura desacoplada por interface (`BaseLLMProvider`, `traceability_matrix.json`, padrão POM), suportando 5 provedores LLM e extensível a qualquer suíte Playwright mediante preenchimento da matriz de rastreabilidade |
| **Validade de Conclusão** | Acurácia em ciclos curtos com 1 LLM principal pode variar caso modelos generativos sejam atualizados | Logging padronizado e estruturado (`logs/run_*.json` + `$GITHUB_STEP_SUMMARY`) e parametrização reprodutível por CLI (`--provider`, `--model`, `temperature = 0.1` no analista) |
