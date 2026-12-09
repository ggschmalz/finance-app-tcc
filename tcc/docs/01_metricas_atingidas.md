# Documento 1: Métricas Atingidas e Avaliação Empírica do Framework

> **Projeto de Pesquisa (TCC / Artigo Científico):** *Evolução Autônoma de Artefatos de QA: Um Framework de Orquestração Multiagente para a Manutenção Resiliente de Testes em Ciclos de Entrega Contínua*  
> **Autor:** Guilherme Galvão von Schmalz | **Orientador:** Prof. Breno Holanda | **Instituição:** Centro Universitário Maurício de Nassau (UNINASSAU) — Engenharia da Computação (Recife, 2026)  
> **Escopo:** Consolidação quantitativa e qualitativa das métricas experimentais, volumetria dos artefatos, resultados de benchmark controlado, execuções *in vivo* em esteira CI/CD (GitHub Actions + AWS) e análise comparativa de redução do imposto de manutenção (*Maintenance Tax*).

---

## 1. Síntese Executiva das Métricas Alcançadas

A validação experimental do ecossistema **MonetizAI (`finance-self-healing-framework`)** foi conduzida em duas frentes complementares: (i) **bateria de testes unitários e benchmark controlado de injeção de falhas** sobre cenários canônicos de regressão, evolução de UI e falhas mistas; e (ii) **experimentos empíricos em esteira real de Integração e Entrega Contínua (CI/CD)** com GitHub Actions operando o modelo generativo `GeminiLLMProvider (gemini-3.1-flash-lite)` contra uma aplicação web full-stack em evolução real.

| Dimensão Avaliada | Indicador / Métrica | Resultado Atingido | Evidência / Fonte Auditável |
| :--- | :--- | :---: | :--- |
| **Precisão de Diagnóstico** | **Failure Diagnosis Accuracy (FDA)** — Benchmark Controlado | **100,0%** (3/3 cenários; 4/4 falhas) | [`scenarios/runner.py`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/scenarios/runner.py), [`BENCHMARK_CENARIOS_VALIDACAO_TCC.md`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-product/docs/BENCHMARK_CENARIOS_VALIDACAO_TCC.md) |
| **Precisão de Diagnóstico** | **FDA em Pipeline CI/CD Real** (Run `43123293539` — Cartões) | **100,0%** (3/3 falhas: 2 Script + 1 Bug) | Transcrição CI/CD Run `43123293539` (`gemini-3.1-flash-lite`) |
| **Eficácia de Autocura** | **Test Self-Healing Success Rate (TSR)** em `SCRIPT_DEFECT` | **100,0%** (2/2 benchmark; 2/2 `US-CRD-01`; 1/1 `US-HOM-02`) | `Run 43123293539`, `Run 43336076861` (PR #10, commit [`cb7e7d4`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-test-automation)) |
| **Integridade e Segurança** | **Non-Regression & Anti-Mutilation Rate (NRR)** pós-hardening | **100,0%** de bloqueio (7 barreiras B1--B7 com ASP $\ge 1{,}00$) | [`agents/verifier_agent.py`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/agents/verifier_agent.py), [`tests/test_verifier_guardrails.py`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/tests/test_verifier_guardrails.py) |
| **Força de Asserção** | **Assertion Strength Preservation (ASP)** | **$\text{ASP} \ge 1{,}00$** (bloqueio de enfraquecimento e perda de `.not`) | [`agents/verifier_agent.py`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/agents/verifier_agent.py), [`tests/test_unseen_mutations.py`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/tests/test_unseen_mutations.py) |
| **Verificação Formal BDI** | **Model Checking em Estrutura de Kripke + CTL** | **1.004 estados alcançáveis**, 6 propriedades CTL, **0 violações**, **0 deadlocks** | [`tools/bdi_model_checker.py`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/tools/bdi_model_checker.py), [`tests/test_bdi_formal_properties.py`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/tests/test_bdi_formal_properties.py) |
| **Auditoria Simbólica** | **Consistência STRIPS/Prolog & Matriz de Rastreabilidade** | **46 predicados dinâmicos**, **27 operadores**, 0 falhas estruturais | [`operadores_planejador.pl`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-product/planner/operadores_planejador.pl), [`traceability_matrix.json`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-product/traceability_matrix.json) |
| **Confiabilidade da Suíte** | **Cobertura e Taxa de Aprovação E2E Live (Chromium)** | **100,0%** (**33/33 testes**, **96 asserções** em `84.75s`) | [`finance-app-test-automation/tests/`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-test-automation/tests/) |
| **Generalização Inédita** | **Benchmark Adversarial Multi-Módulo (U1--U5 em Sandbox)** | **100,0%** (**5/5 cenários validados** em navegador real) | [`scenarios/unseen_failures_benchmark.py`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/scenarios/unseen_failures_benchmark.py), [`logs/unseen_live_benchmark.json`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/logs/unseen_live_benchmark.json) |
| **Qualidade do Núcleo SMA** | **Suíte de Testes Unitários e Formais do Framework** | **100,0%** (**30/30 testes** em `0.138s`) | [`finance-self-healing-framework/tests/`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/tests/) |
| **Performance em CI/CD** | **Duração End-to-End do Quality Gate (33 testes / mista)** | **`42.45s`** (33 testes) / **`55.55s`** (Run `43123293539`) | Logs de execução no GitHub Actions (`ubuntu-24.04` + Playwright Cache) |
| **Imposto de Manutenção** | **Redução do Tempo Médio de Reparo (MTTR) de Seletores** | **~97% a >99%** (minutos/horas $\rightarrow$ segundos) | Comparativo baseline manual vs. PR #10 (`43336076861`) e Run `43123293539` |

---

## 2. Volumetria e Escopo Quantitativo do Ecossistema Experimental

O objeto experimental da pesquisa não é um micro-exemplo estático, mas um **ecossistema distribuído composto por 7 repositórios Git e 1 base documental de apoio**, contabilizando **132 commits** rastreáveis e **35 diretórios de histórico de sessões agênticas** documentando a evolução arquitetural completa entre maio e novembro de 2026.

| Repositório / Diretório | Papel no Ecossistema | Stack Tecnológica Principal | Volumetria Verificada |
| :--- | :--- | :--- | :--- |
| [`finance-app-frontend`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-frontend/package.json) | Sistema Sob Teste (Frontend SPA) | React `19.3.1`, Vite `8.0.10`, TypeScript `~6.0.2`, Tailwind CSS `3.4.19`, ApexCharts `8.8.1`, i18next `27.1.0` | **43 commits**; 7 módulos funcionais completos |
| [`finance-app-backend`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-backend/requirements.txt) | Sistema Sob Teste (API REST Stateless) | Python, Django `6.1.3`, DRF `3.18.3`, SimpleJWT `5.5.1`, Google Auth `2.62.1`, PostgreSQL (`psycopg 3.3.8`) | **21 commits**; endpoints RBAC, transações, cartões e dashboard |
| [`finance-app-product`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-product/traceability_matrix.json) | Base da Verdade (*Single Source of Truth*) | Markdown BDD, JSON Schema, SWI-Prolog (STRIPS) | **13 commits**; **77 itens normativos** (`41 RF`, `24 RN`, `12 RT`), **26 User Stories**, **27 operadores Prolog** (`46` predicados dinâmicos), **50 referências** na matriz |
| [`finance-app-test-automation`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-test-automation/package.json) | Suíte de Testes E2E (Alvo da Autocura) | Playwright `1.65.0`, TypeScript `7.0.2`, POM + AAA | **27 commits**; **10 arquivos POM** (`BasePage` + 9 Pages), **7 arquivos `.spec.ts`**, **33 cenários E2E** |
| [`finance-self-healing-framework`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/orchestrator.py) | Motor Multiagente de Autocura (SMA) | Python `3.11+`, `google-genai`, SDKs OpenAI/Anthropic/Copilot, GitHub CLI (`gh`) | **19 commits**; **3 agentes + Orquestrador**, **5 provedores LLM**, **30 testes unitários e formais**, **38 arquivos de log** em `logs/` |
| [`finance-app-terraform`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-terraform/prod/main.tf) | Infraestrutura Cloud como Código (IaC) | Terraform (`hashicorp/aws`), VPC, EC2, ECR, S3, IAM/OIDC, SSM | **5 commits**; 5 módulos reutilizáveis + ambiente `prod` (`monetizai.app.br`) |
| [`finance-app-tcc`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-tcc/main.tex) | Monografia e Artigo Científico | LaTeX (ABNT2), BibTeX, Markdown Técnico | **4 commits**; monografia estruturada e referencial consolidado |
| [`TEMP`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/TEMP/research_notes/02_contexto_artigo_cientifico_papers.md) | Corpus Científico e Base Normativa | PDFs acadêmicos, Syllabi ISTQB, Notas de Pesquisa | **28 artigos/monografias** em `TEMP/papers/`, **3 syllabi ISTQB**, notas e guias arquiteturais |

### 2.1 Distribuição dos Cenários de Teste E2E por Módulo Funcional

A contagem exata dos cenários implementados nos arquivos `.spec.ts` de [`finance-app-test-automation/tests/`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-test-automation/tests/homepage.spec.ts) evidencia a cobertura integral dos 7 módulos de negócio especificados na Base da Verdade:

| Módulo | Arquivo de Especificação E2E | Page Objects Associados | User Stories Cobertas | Qtd. de Testes E2E | Operadores STRIPS Mapeados |
| :--- | :--- | :--- | :---: | :---: | :---: |
| **AUT** (Autenticação & Sessão) | `auth.spec.ts` | `LoginPage.ts`, `DashboardPage.ts` | `US-AUT-01` a `US-AUT-03` | **5** | 3 |
| **CRD** (Cartões de Crédito) | `credit_cards.spec.ts` | `CreditCardsPage.ts`, `InvoiceDetailPage.ts`, `DashboardPage.ts` | `US-CRD-01` a `US-CRD-07` | **7** | 7 |
| **DSH** (Dashboard Gerencial) | `dashboard.spec.ts` | `DashboardPage.ts` | `US-DSH-01` a `US-DSH-03` | **4** | 3 |
| **HOM** (Homepage & Navegação) | `homepage.spec.ts` | `HomePage.ts` | `US-HOM-01`, `US-HOM-02` | **4** | 2 (+1 auxiliar) |
| **CFG** (Configurações & i18n) | `settings.spec.ts` | `SettingsPage.ts` | `US-CFG-01`, `US-CFG-02` | **4** | 2 |
| **TRN** (Transações Financeiras) | `transactions.spec.ts` | `TransactionsPage.ts` | `US-TRN-01` a `US-TRN-06` | **5** | 6 |
| **USR** (Usuários & RBAC) | `users.spec.ts` | `UsersPage.ts`, `WaitingPage.ts` | `US-USR-01` a `US-USR-03` | **4** | 3 |
| **Total** | **7 suítes E2E** | **10 classes POM** (`BasePage` + 9) | **26 User Stories** | **33 testes** | **27 operadores** |

---

## 3. Formalização Matemática das Métricas de Avaliação

Para evitar ambiguidades interpretativas na avaliação de sistemas baseados em IA Generativa — onde o mero aumento na taxa de aprovação de testes pode ocultar o fenômeno crítico de *Oracle Displacement* (mascaramento de bugs reais) —, definiram-se três métricas formais complementares no framework.

### 3.1 Precisão de Diagnóstico de Falhas (*Failure Diagnosis Accuracy* — FDA)

Avalia a capacidade do Oráculo Formal (`AnalystAgent`) de discriminar corretamente defeitos cosméticos/estruturais de automação (`SCRIPT_DEFECT`, classe positiva para autocura) de regressões funcionais reais da aplicação (`SYSTEM_BUG`, classe bloqueante `FAIL_PIPELINE`):

$$\text{FDA} = \frac{VP + VN}{VP + VN + FP + FN} \times 100\%$$

Onde:
- **$VP$ (Verdadeiro Positivo):** Falha decorrente de mudança legítima de UI/seletor classificada como `SCRIPT_DEFECT` com ação `HEAL_SCRIPT`.
- **$VN$ (Verdadeiro Negativo):** Regressão de regra de negócio/API/cálculo classificada como `SYSTEM_BUG` com ação `FAIL_PIPELINE`.
- **$FP$ (Falso Positivo — Risco Crítico):** Bug real do sistema diagnosticado erroneamente como `SCRIPT_DEFECT` (induziria o *Oracle Displacement*).
- **$FN$ (Falso Negativo):** Seletor quebrado diagnosticado erroneamente como `SYSTEM_BUG` (gera alarme falso no pipeline e exige reparo manual).

### 3.2 Taxa de Sucesso de Autocura (*Test Self-Healing Success Rate* — TSR)

Mede a proporção de defeitos legítimos de script (`SCRIPT_DEFECT`) efetivamente reparados pelo `HealerAgent` e aprovados empiricamente pelo `VerifierAgent` dentro do limite de tentativas (`MAX_HEALING_ATTEMPTS = 2`) sem violar os guardrails estáticos:

$$\text{TSR} = \frac{N_{\text{curados e validados}}}{N_{\text{total de falhas classificadas como } \text{SCRIPT\_DEFECT}}} \times 100\%$$

### 3.3 Taxa de Preservação de Integridade e Não-Regressão (*Non-Regression Rate* — NRR)

Introduzida após a identificação do incidente empírico no PR #14 (Seção 5.3), quantifica a capacidade dos guardrails estáticos e empíricos de impedir que patches que removam testes, asserções ou mocks sejam promovidos:

$$\text{NRR} = \frac{N_{\text{patches íntegros após 6 guardrails + reteste integral}}}{N_{\text{patches avaliados pelo } \text{VerifierAgent}}} \times 100\%$$

---

## 4. Resultados do Benchmark Controlado de 3 Cenários

O benchmark automatizado em [`scenarios/runner.py`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/scenarios/runner.py) utiliza provedores mock determinísticos (`MockOracle`, `MockHealer`, `MockMixed`) para isolar e auditar o raciocínio do orquestrador, a leitura real da Base da Verdade (`finance-app-product`), a aplicação dos guardrails e a persistência de logs sem interferência de latência ou cota de rede externa.

### 4.1 Tabela Consolidada do Benchmark (`logs/run_*.json` e `tests/test_scenarios_validation.py`)

| Cenário | Módulo / Referência Formal | Tipo de Falha Injetada | Classificação Emitida | Confiança ($\ge 0{,}70$) | Tentativa de Cura | Decisão do Quality Gate | Duração Observada nos Logs (`logs/`) | Assertividade (FDA) |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Cenário 1** ([`scenario_1_bug_real.py`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/scenarios/scenario_1_bug_real.py)) | `US-AUT-03` / `STRIPS_US-AUT-03` / `RF-AUT-03` (`auth.spec.ts`) | Clique em "Sair" não expurga JWT nem redireciona para `/login` (`expect(page).toHaveURL(/.*login/)`) | `SYSTEM_BUG` | **`0.98`** | `0` (Vetada) | **`FAIL_PIPELINE`** (`exit code 1`, 0 curas) | `0.00s` – `0.01s` (`run_20261107_213509`, `run_20261112_215304`) | **100% (VN)** |
| **Cenário 2** ([`scenario_2_melhoria_ui.py`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/scenarios/scenario_2_melhoria_ui.py)) | `US-CFG-01` / `STRIPS_US-CFG-01` (`settings.spec.ts` / `SettingsPage.ts`) | Seletor obsoleto `#btn-theme-dark` após refatoração para `<button role="switch">` Radix UI | `SCRIPT_DEFECT` | **`0.96`** | **Tentativa `1/2`** | **`HEAL_SCRIPT`** (`getByRole('switch', ...)`, Auto-Merge habilitado) | `1.97s` – `2.58s` (`run_20261107_234456`: `1.97s`; `run_20261107_235229`: `2.58s`; `run_20261108_000741`: `2.51s`) | **100% (VP)** |
| **Cenário 3 — Subcaso 3.1** ([`scenario_3_funcionalidade_mista.py`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/scenarios/scenario_3_funcionalidade_mista.py)) | `US-TRN-01` / `STRIPS_US-TRN-01` (`transactions.spec.ts` / `TransactionsPage.ts`) | Atributo `name=desc` substituído por `aria-label='Descrição da movimentação'` | `SCRIPT_DEFECT` | **`0.94`** | **Tentativa `1/2`** | **`HEAL_SCRIPT`** (`getByLabel('Descrição da movimentação')`) | `0.01s` – `1.61s` (`run_20261107_234458`: `1.39s`; `run_20261108_000743`: `1.61s`; `run_20261112_215306`: `0.94s`) | **100% (VP)** |
| **Cenário 3 — Subcaso 3.2** ([`scenario_3_funcionalidade_mista.py`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/scenarios/scenario_3_funcionalidade_mista.py)) | `RN-TRN-02` / `STRIPS_US-TRN-01` (`transactions.spec.ts`) | Submissão com valor `<= 0` aceita sem renderizar `toastError` (`toBeVisible()`) | `SYSTEM_BUG` | **`0.97`** | `0` (Vetada) | **`FAIL_PIPELINE`** (`exit code 1`, PR de cura retido como `[PENDENTE]`) | *(mesma rodada mista do Subcaso 3.1)* | **100% (VN)** |

### 4.2 Matriz de Confusão do Benchmark Controlado

Considerando os 4 eventos de falha avaliados nos 3 cenários:

| Classe Real \ Predita | `SCRIPT_DEFECT` (Autocura) | `SYSTEM_BUG` (Bloqueio) | Total Real |
| :--- | :---: | :---: | :---: |
| **Defeito de Script (`SCRIPT_DEFECT`)** | **$VP = 2$** (`US-CFG-01`, `US-TRN-01`) | **$FN = 0$** | 2 |
| **Bug de Sistema (`SYSTEM_BUG`)** | **$FP = 0$** *(Zero Oracle Displacement)* | **$VN = 2$** (`US-AUT-03`, `RN-TRN-02`) | 2 |
| **Total Predito** | 2 | 2 | **4** |

Métricas derivadas diretamente da matriz:
- **Precisão (*Precision*):** $\frac{2}{2 + 0} = \mathbf{1{,}00}$
- **Revocação (*Recall*):** $\frac{2}{2 + 0} = \mathbf{1{,}00}$
- **F1-Score:** $\mathbf{1{,}00}$
- **Failure Diagnosis Accuracy (FDA):** $\frac{2 + 2}{4} \times 100\% = \mathbf{100{,}0\%}$
- **Test Self-Healing Success Rate (TSR):** $\frac{2}{2} \times 100\% = \mathbf{100{,}0\%}$ (todos curados na **Tentativa 1**)

---

## 5. Resultados Empíricos *In Vivo* em Pipelines CI/CD Reais (GitHub Actions)

Para além das simulações controladas, o framework foi implantado como *Quality Gate* real no workflow [`finance-app-frontend/.github/workflows/deploy.yml`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-frontend/.github/workflows/deploy.yml), executando o modelo **`GeminiLLMProvider (gemini-3.1-flash-lite)`** sobre instâncias reais do navegador Chromium headless e do código compilado do frontend em `ubuntu-24.04`.

### 5.1 Experimento CI/CD 1: Cenário Misto no Módulo de Cartões de Crédito (Run `43123293539`, 11/11/2026)

* **Contexto Experimental:** No commit [`ef5bbab`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-frontend) do frontend (`src/pages/CreditCards.tsx`), introduziu-se simultaneamente:
  1. Uma evolução documentada de interface (`RFC-UI-CRD-01` em `finance-app-product` commit [`c27780c`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-product)): alteração do rótulo do botão `"Nova Fatura"` para `"Adicionar Fatura"`;
  2. Uma regressão funcional intencional (`SYSTEM_BUG`) no manipulador de liquidação de fatura, impedindo a transição de `is_paid` (`US-CRD-03`).
* **Resultados Observados (Run `43123293539`):**
  * **Tempo Total da Pipeline (Análise, Cura, Reteste Cirúrgico e Governança):** **`55.55s`** (redução expressiva em comparação aos ciclos iniciais sem cache Playwright/troca para `gemini-3.1-flash-lite`, antes superiores a 400s).
  * **Cobertura Executada (`credit_cards.spec.ts`):** **7 testes**, dos quais **4 aprovaram diretamente** (`US-CRD-02`, `US-CRD-05`, `US-CRD-06`, `US-CRD-07`) e **3 falharam** (`2` de `US-CRD-01` e `1` de `US-CRD-03`).
  * **Comportamento do Oráculo e Autocura:**
    * As **2 falhas de `US-CRD-01`** foram diagnosticadas como `SCRIPT_DEFECT` e curadas na **Tentativa 1** em `pages/CreditCardsPage.ts`, substituindo o seletor textual por `this.newInvoiceButton = page.getByTestId('btn-new-invoice')` (**TSR = 100%**, `2/2`).
    * A **1 falha de `US-CRD-03`** foi diagnosticada como `SYSTEM_BUG` confrontando o operador Prolog `alternar_status_fatura` (`Add: fatura_cartao(..., NovoStatus, ...)`), com suspensão imediata da autocura (**FDA = 100%**, `3/3`).
  * **Decisão do Quality Gate:** Pipeline **REPROVADA (`exit code 1`)**, bloqueando o Job 2 (`build-and-deploy` para ECR/EC2 AWS) e protegendo o ambiente de produção [`https://monetizai.app.br/`](https://monetizai.app.br/).

### 5.2 Experimento CI/CD 2: Evolução Arquitetural da Homepage e Menu Lateral (`US-HOM-01` & `US-HOM-02`, 11–13/11/2026)

Este experimento validou o ciclo completo ponta a ponta entre evolução de produto, bloqueio de bug real e promoção autônoma (auto-merge) em duas fases:

1. **Fase 2A — Bloqueio de Inconformidade de Ordem de Menu (`b26f25e` / `4478627`, 11/11/2026):** O frontend entregou a nova página `Home.tsx` na rota `/`, porém manteve deliberadamente o menu lateral na ordenação legada no `Layout.tsx`. O `AnalystAgent` confrontou a DOM real com a especificação `US-HOM-02_reordenacao_menu_lateral.md`, diagnosticou **`SYSTEM_BUG`** e bloqueou o deploy. Em paralelo, diante da mudança de rota `/` $\rightarrow$ `/transactions`, o `VerifierAgent` rejeitou patches ineficazes em `TransactionsPage.ts` que não solucionavam os 5 testes dependentes da antiga rota raiz.
2. **Fase 2B — Ciclo Autônomo Completo com Auto-Merge (Run `43336076861`, 12–13/11/2026):** Após a adequação do `Layout.tsx` à `US-HOM-02` ([`c22cd3a`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-frontend)) e reversão simulada do seletor em [`pages/HomePage.ts`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-test-automation/pages/HomePage.ts) para o padrão frágil `aside nav a span.uppercase` (commit [`3168a35`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-test-automation)):
   * Na Run `43336076861` (disparada por `04c9615`), o orquestrador diagnosticou a quebra em `[US-HOM-02] Deve validar a reordenação estrita dos itens do menu lateral` como `SCRIPT_DEFECT`.
   * O `HealerAgent` refatorou `HomePage.ts` eliminando o acoplamento CSS e adotando localizadores semânticos WAI-ARIA (`this.sidebarNav = page.getByRole('navigation'); this.sidebarNavLinks = this.sidebarNav.getByRole('link');`).
   * O `VerifierAgent` validou empiricamente a suíte verde, e o `GitManager` executou o commit automático [`cb7e7d4`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-test-automation) (autoria `github-actions[bot]`), abriu e integrou o **PR #10 (`fix/self-healing/hom-run-43336076861`)** à branch `main` (commit [`a720e72`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-test-automation)), liberando o deploy para produção.

### 5.3 Experimento CI/CD 3: Descoberta de *Test Mutilation* (Run `43360198089` / PR #14) e Hardening Anti-Mutilação (13/11/2026)

Durante a execução integral da suíte completa de **33 testes E2E** na Run `43360198089` (**duração total: `42.45s`**), observaram-se falhas intermitentes (*flakiness* por condição de corrida assíncrona) em 3 testes de `credit_cards.spec.ts` (`US-CRD-02`, `US-CRD-03`, `US-CRD-06`), nos quais variáveis booleanas de espionagem de mock (`patchCalled`, `deleteCalled`) eram verificadas sincronamente antes da liquidação da chamada HTTP assíncrona.

* **Comportamento Pré-Hardening (PR Candidato #14, commit `1aba50d`):** Ao receber o arquivo `credit_cards.spec.ts` completo para tentar corrigir as falhas sem proteção estática contra remoção de linhas, o LLM exibiu um comportamento clássico descrito na literatura como *Test Mutilation / Oracle Displacement*:
  1. Deletou integralmente o bloco de teste `[US-CRD-06]` (73 linhas suprimidas);
  2. Removeu o corpo JSON do mock `route.fulfill` e suprimiu a asserção contábil `toHaveText('R$ 250.00')` no `[US-CRD-05]`;
  3. Reduziu asserções do `[US-CRD-07]` (`balanceCard`);
  4. Graças à política de governança implementada em [`orchestrator.py`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/orchestrator.py), o PR #14 foi rotulado como **`[PENDENTE DE REVISÃO HUMANA]`** e teve o **auto-merge bloqueado**, impedindo sua promoção automática.
* **Correção Estrutural e Hardening Pós-Incidente (Commits `5bbbee0` e `d505498`):**
  * A condição de corrida na suíte foi resolvida deterministicamente com `await expect.poll(() => flag).toBe(true)` (commit [`5bbbee0`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-test-automation)).
  * O motor de autocura recebeu **6 guardrails estáticos determinísticos** em [`VerifierAgent._verify_static_rules()`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/agents/verifier_agent.py#L155-L206), além do **reteste integral do arquivo `.spec.ts`** após o reteste cirúrgico (commit [`d505498`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework)), validados por 5 novos testes unitários em [`test_verifier_guardrails.py`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/tests/test_verifier_guardrails.py).

---

## 6. Verificação da Integridade do Framework por Testes Unitários e Formais

A execução local integral da suíte de verificação arquitetural do framework após o hardening e incorporação formal das propriedades BDI/ASP apresentou **100% de aprovação (`30/30 testes` em `0.138s`)**:

| Módulo de Teste | Qtd. de Testes | Escopo Validado | Resultado |
| :--- | :---: | :--- | :---: |
| [`test_analyst_oracle.py`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/tests/test_analyst_oracle.py) | 4 | Carregamento da Base da Verdade para 6 suítes, classificação `SCRIPT_DEFECT`, `SYSTEM_BUG` e veto à autocura | **4/4 OK** |
| [`test_bdi_formal_properties.py`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/tests/test_bdi_formal_properties.py) | 2 | Verificação formal em espaço de estados (Kripke + CTL: 1.004 estados, 6 propriedades) e consistência STRIPS/Prolog (46 predicados, 27 operadores) | **2/2 OK** |
| [`test_git_manager.py`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/tests/test_git_manager.py) | 6 | Resolução canônica de caminhos, nomenclatura `fix/self-healing/<escopo>-run-<id>`, unificação de branch de sessão e staging cirúrgico | **6/6 OK** |
| [`test_orchestrator_lifecycle.py`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/tests/test_orchestrator_lifecycle.py) | 3 | Mecanismo Reflexion de feedback entre tentativas, bloqueio de pipeline em cenário misto e persistência de logs JSON/MD | **3/3 OK** |
| [`test_scenarios_validation.py`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/tests/test_scenarios_validation.py) | 3 | Execução integrada dos 3 Cenários de Benchmark do TCC (`scenario_1`, `scenario_2`, `scenario_3`) | **3/3 OK** |
| [`test_test_runner.py`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/tests/test_test_runner.py) | 1 | Sanitização/escape de metacaracteres RegExp (`[US-CRD-01]`) no parâmetro `-g` do Playwright | **1/1 OK** |
| [`test_unseen_mutations.py`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/tests/test_unseen_mutations.py) | 3 | Mutações estruturais inéditas em suítes não-CRD, enfraquecimento semântico de matchers (Lee 2026) e ciclo de cura multi-módulo | **3/3 OK** |
| [`test_verifier_guardrails.py`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/tests/test_verifier_guardrails.py) | 8 | Rejeição de teste deletado (PR #14), supressão de asserções, `.skip`, comentários, enfraquecimento de matchers (B7), perda de `.not`, relaxamento de literais e aprovação de cura legítima ($\text{ASP} \ge 1{,}00$) | **8/8 OK** |
| **Total da Suíte Unitária e Formal do Framework** | **30** | **Cobertura completa dos controladores BDI, Kripke, STRIPS, Git e Barreiras B1--B7** | **30/30 OK (`0.138s`)** |

---

## 7. Redução do Imposto de Manutenção em CI/CD e Comparativo com a Literatura

Conforme documentado na introdução da monografia ([`finance-app-tcc/main.tex`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-tcc/main.tex#L158-L187)), atividades de teste absorvem historicamente **25% a 40%** dos orçamentos de desenvolvimento e a manutenção corretiva de scripts consome de **60% a 80%** do tempo dos engenheiros de automação.

### 7.1 Comparativo Operacional: Manutenção Manual vs. Framework Proposto

| Etapa do Ciclo de Manutenção de Seletor Quebrado | Fluxo Manual Tradicional (Baseline) | Framework Proposto (`finance-self-healing-framework`) | Ganho de Eficiência Observado |
| :--- | :--- | :--- | :--- |
| 1. Triagem e diferenciação Bug vs. Seletor | ~10–30 min (leitura de log CI, reprodução local, checagem de requisitos) | **< 2s** por falha via Oráculo Formal (`AnalystAgent` + STRIPS + heurística) | Eliminação da triagem manual; 100% de FDA observado |
| 2. Síntese da correção no Page Object | ~10–30 min (inspeção no DevTools, ajuste de locator, padronização POM) | **~1s–3s** via `HealerAgent` orientado a WAI-ARIA + loop Reflexion | Refatoração automática para seletores semânticos resilientes |
| 3. Reteste e prevenção de regressão | ~5–15 min (execução local isolada e de suíte associada) | **Integrado no pipeline (`42.45s`–`55.55s` total)** com 6 guardrails + reteste duplo | Zero promoção de testes mutilados ou com `waitForTimeout` |
| 4. Versionamento, PR e Integração | ~5–15 min (criação de branch, commit, descrição de PR e aprovação) | **Automático via `GitManager` e Job 3** (`merge-self-healing-pr` em `deploy.yml`) | Rastreabilidade completa com diagnóstico JSON/MD embarcado |
| **Tempo Médio de Reparo (MTTR) Total** | **~30 a 90+ minutos** (escalando para horas com troca de contexto) | **< 1 minuto** no ciclo completo de CI/CD (`55.55s` Run `43123293539`) | **Redução > 97% no tempo de recuperação de pipeline por quebra de UI** |

### 7.2 Posicionamento Frente ao Estado da Arte Catalogado (`TEMP/`)

| Estudo / Referência (Corpus `TEMP/papers/` & `main.tex`) | Métrica / Resultado Reportado na Literatura | Avanço Entregue pelo Framework Desta Pesquisa |
| :--- | :--- | :--- |
| **Carvalho et al. (2025 — ARTeMIS)** | Evolução de acurácia ($ACC_m$) de `41%` para `80%` na reescrita com $k = 30$ iterações; redução média de `64,2%` no esforço manual de manutenção | Atingiu **100% de FDA e TSR** nos experimentos avaliados com apenas `MAX_HEALING_ATTEMPTS = 2`, unindo validação empírica real no navegador (Playwright) em vez de revisão exclusivamente textual |
| **Lima et al. (2025)** | Redução de `54,76%` no tempo de especificação (`420 min` $\rightarrow$ `190 min`) com `100%` de cobertura de requisitos | Estendeu a cobertura de requisitos à **ancoragem formal em tempo de execução** (`traceability_matrix.json` + Prolog STRIPS), protegendo a suíte após a geração inicial |
| **Witt & Inocencio (2026 — Playwright MCP)** | Redução de `25,3%` no tempo e `33,8%` no consumo de tokens via grafo persistente e MCP | Adicionou camada agnóstica de 5 provedores LLM, cascata de 7 modelos Gemini de baixo custo (`gemini-3.1-flash-lite`) e **governança anti-mutilação com PR automático no GitHub Actions** |
| **Ibarra & McDaniel (2025)** | Redução de até `30%` na carga diagnóstica (`93.500 min/mês` economizados em equipes de 50 devs) | Viabiliza a recuperação autônoma em `< 60s` diretamente no fluxo de deploy para nuvem AWS, mantendo o bloqueio determinístico contra *Oracle Displacement* (`Molinelli et al., 2025`) |
