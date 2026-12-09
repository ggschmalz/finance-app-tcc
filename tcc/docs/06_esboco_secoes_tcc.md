# Esboço Estruturado das Seções Pendentes da Monografia (TCC)

> **Documento-Alvo:** [`finance-app-tcc/main.tex`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-tcc/main.tex)  
> **Base de Extração:** [`01_metricas_atingidas.md`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-tcc/docs/01_metricas_atingidas.md), [`02_metodologia_aplicada.md`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-tcc/docs/02_metodologia_aplicada.md), [`03_detalhamento_do_projeto.md`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-tcc/docs/03_detalhamento_do_projeto.md), [`04_arquitetura_do_projeto.md`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-tcc/docs/04_arquitetura_do_projeto.md) e [`05_detalhamento_motor_autocura.md`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-tcc/docs/05_detalhamento_motor_autocura.md).  
> **Nota Editorial:** Este esboço fornece o texto técnico-acadêmico consolidado para substituir os elementos pré-textuais em aberto (`RESUMO` e `ABSTRACT`), os capítulos `[TBD]` (`METODOLOGIA`, `RESULTADOS E DISCUSSÕES DA PESQUISA`, `CONSIDERAÇÕES FINAIS`), a seção de detalhamento arquitetural do artefato proposto e a listagem normalizada de `REFERÊNCIAS` segundo a ABNT NBR 6023.

---

## RESUMO (ABNT NBR 6028)

A aceleração das entregas em pipelines de Integração Contínua e Entrega Contínua (CI/CD) intensificou a fragilidade de suítes de testes *end-to-end* (E2E), gerando um elevado imposto de manutenção que consome entre 60% e 80% do esforço das equipes de Garantia da Qualidade (QA). Embora modelos generativos baseados em Grandes Modelos de Linguagem (LLMs) viabilizem estratégias de autocura (*self-healing*), sua adoção sem ancoragem semântica formal introduz o risco crítico de Deslocamento do Oráculo (*Oracle Displacement*) e mutilação silenciosa de verificações para forçar aprovações espúrias. Diante desse cenário, este trabalho apresenta a concepção, implementação e validação empírica de um *framework* multiagente neuro-simbólico orientado à arquitetura cognitiva *Belief–Desire–Intention* (BDI) para manutenção autônoma e segura de testes E2E em ciclos de entrega contínua. Conduzida sob o paradigma metodológico da *Design Science Research* (DSR), a pesquisa integra uma base formal de verdade terrestre — composta por 77 especificações normativas, 26 Histórias de Usuário, matriz de rastreabilidade JSON e um planejador lógico em Prolog/STRIPS com 27 operadores e 46 predicados dinâmicos — a quatro controladores hierárquicos acoplados ao Playwright e ao GitHub Actions sobre a aplicação financeira *full-stack* MonetizAI (33 testes E2E em 10 *Page Objects*). Os *Quality Gates* do sistema combinam triagem diferencial entre defeitos de *script* e *bugs* reais, ciclo iterativo *Reflexion* com resolução canônica em *Page Objects*, seis barreiras estáticas anti-mutilação, reteste empírico de não-regressão com *rollback* atômico e governança de *Pull Requests* (PRs) em três níveis (`PROMOTE`, `HOLD`, `ROLLBACK`). A avaliação em *benchmark* controlado (3 cenários) e execuções *in vivo* em CI/CD com `gemini-3.1-flash-lite` demonstrou 100,0% de Precisão de Diagnóstico (`FDA`), 100,0% de Taxa de Sucesso de Autocura (`TSR`) em defeitos legítimos de seletor e 100,0% de bloqueio anti-mutilação (`NRR`) pós-*hardening*, com 22 testes unitários aprovados em 0,075s e recuperação autônoma da *pipeline* em menos de 1 minuto (redução superior a 97% no Tempo Médio de Reparo).

**Palavras-chave:** Autocura de Testes. Sistemas Multiagente. Arquitetura BDI. Modelos de Linguagem de Grande Escala. Integração Contínua. Oráculo de Teste.

---

## ABSTRACT

The acceleration of software releases in Continuous Integration and Continuous Delivery (CI/CD) pipelines has intensified the fragility of end-to-end (E2E) test suites, creating a high maintenance tax that consumes between 60% and 80% of Quality Assurance (QA) engineering effort. Although generative approaches powered by Large Language Models (LLMs) enable automated self-healing strategies, adopting them without formal semantic grounding introduces critical risks of Oracle Displacement and silent test tampering aimed at forcing spurious pipeline passes. To address this challenge, this thesis presents the design, implementation, and empirical validation of a neuro-symbolic multi-agent framework grounded in the Belief–Desire–Intention (BDI) cognitive architecture for resilient, autonomous maintenance of E2E tests in continuous delivery cycles. Conducted under the Design Science Research (DSR) paradigm, the study integrates a formal Ground Truth Oracle — comprising 77 normative requirements, 26 User Stories, a JSON traceability matrix, and a Prolog/STRIPS symbolic planner with 27 operators and 46 dynamic predicates — into four hierarchical controllers coupled with Playwright and GitHub Actions over the full-stack financial application MonetizAI (33 E2E tests organized across 10 Page Objects). The framework's Quality Gates combine differential triage between script defects and real system bugs, a Reflexion iterative healing loop with canonical Page Object target resolution, six static anti-mutilation guardrails, dual empirical non-regression retesting with atomic rollback, and three-tier Pull Request governance (`PROMOTE`, `HOLD`, `ROLLBACK`). Experimental evaluation across a controlled three-scenario benchmark and live CI/CD executions powered by `gemini-3.1-flash-lite` achieved 100.0% Failure Diagnosis Accuracy (`FDA`), 100.0% Test Self-Healing Success Rate (`TSR`) on legitimate locator defects, and 100.0% anti-mutilation enforcement (`NRR`) post-hardening, alongside 22 passing unit tests in 0.075s and full pipeline recovery under one minute (over 97% Mean Time to Repair reduction).

**Keywords:** Test Self-Healing. Multi-Agent Systems. BDI Architecture. Large Language Models. Continuous Delivery. Test Oracle Problem.

---

## 4 METODOLOGIA

### 4.1 Enquadramento Metodológico e Ciclos da *Design Science Research* (DSR)

A presente investigação caracteriza-se como uma **pesquisa aplicada**, de abordagem **quali-quantitativa (mista)** e objetivos **exploratório-descritivos e construtivos**. Os procedimentos técnicos seguem o paradigma da **Design Science Research (DSR)** fundamentado nas diretrizes de Hevner et al. (2004) e operacionalizado pelo modelo processual em seis etapas de Peffers et al. (2007), articulado à **experimentação controlada por injeção de falhas** e à **observação empírica *in vivo* em esteira de CI/CD**.

O desenvolvimento evolutivo ocorreu entre maio e novembro de 2026 em seis fases rastreáveis por meio de **132 *commits* distribuídos em 7 repositórios Git** e registros de sessões de engenharia:

1. **Identificação do Problema e Motivação:** Diagnóstico do imposto de manutenção (60%–80% do tempo de QA) e dos riscos de *Oracle Displacement* descritos na literatura e nos referenciais normativos ISTQB CTFL 4.0, CT-TAS 1.0 e CT-GenAI 1.1.
2. **Definição dos Objetivos da Solução:** Estabelecimento de requisitos arquiteturais para separar determinística e semanticamente defeitos de *script* (`SCRIPT_DEFECT`) de defeitos reais de produto (`SYSTEM_BUG`), vedando mascaramentos de falhas.
3. **Design e Desenvolvimento dos Artefatos:** Construção incremental do Sistema Sob Teste (*MonetizAI*), da Base Formal da Verdade, da suíte E2E em Playwright e do *framework* multiagente BDI.
4. **Demonstração Experimental:** Submissão do artefato a cenários controlados isolados (`scenarios/`) e à execução em produção simulada no GitHub Actions com implantação na nuvem AWS.
5. **Avaliação Empírica e Ciclo de Refinamento DSR:** Mensuração de precisão diagnóstica (`FDA`), sucesso de autocura (`TSR`) e não-regressão (`NRR`). De forma exemplar ao rigor iterativo da DSR, a observação de tentativa de mutilação de testes por um LLM no experimento *in vivo* da execução `43360198089` (PR candidato `#14`) retroalimentou imediatamente a etapa de projeto, originando o ciclo de *hardening* com seis guardrails estáticos e reteste completo no `VerifierAgent` (*commit* `d505498`).
6. **Comunicação Científica e Técnica:** Consolidação dos resultados na monografia LaTeX (`finance-app-tcc`), na documentação técnica rastreável e no artigo científico derivado.

### 4.2 Ecossistema Experimental e Sistema Sob Teste (*MonetizAI*)

Para evitar avaliações superficiais baseadas em páginas estáticas sintéticas, estruturou-se um ecossistema *full-stack* realista denominado **MonetizAI**, composto por sete repositórios integrados:

| Repositório | Função Arquitetural | Tecnologias Verificadas | Volumetria / Artefatos |
| :--- | :--- | :--- | :--- |
| `finance-app-frontend` | *Frontend* SPA (SUT) e *pipeline* CI/CD | React `19.3.1`, Vite `8.0.10`, TypeScript `~6.0.2`, Tailwind CSS `3.4.19`, ApexCharts `8.8.1`, i18next `27.1.0` | 43 *commits*; *workflow* [deploy.yml](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-frontend/.github/workflows/deploy.yml) em 3 *jobs* (`test-e2e`, `build-and-deploy`, `merge-self-healing-pr`) |
| `finance-app-backend` | API REST *stateless* (SUT) | Python, Django `6.1.3`, DRF `3.18.3`, SimpleJWT `5.5.1`, Google Auth `2.62.1`, PostgreSQL (`psycopg 3.3.8`) | 21 *commits*; regras de autenticação, RBAC, transações, cartões M+1 e agregação analítica |
| `finance-app-terraform` | Infraestrutura como Código (IaC) | Terraform (`hashicorp/aws`) | 5 *commits*; módulos `vpc`, `security_group`, `iam`, `ecr`, `s3`, `ec2` e ambiente `prod` acionado via AWS ECR e SSM |
| `finance-app-product` | Base da Verdade e Planejador Simbólico | Markdown BDD, JSON Schema, Prolog STRIPS | 13 *commits*; 77 itens normativos, 26 *User Stories*, 27 operadores Prolog, 46 predicados dinâmicos, 50 referências na matriz |
| `finance-app-test-automation` | Suíte E2E desacoplada | Playwright `1.65.0`, TypeScript `7.0.2`, POM + AAA | 27 *commits*; 7 arquivos `.spec.ts`, 33 casos de teste E2E e 10 classes *Page Object* (`BasePage` + 9 páginas) |
| `finance-self-healing-framework` | Núcleo Multiagente BDI de Autocura | Python `3.11+`, `google-genai` + 4 famílias de provedores | 19 *commits*; Orquestrador, 3 agentes, 2 ferramentas, 22 testes unitários, 3 cenários e 37 arquivos em `logs/` |
| `finance-app-tcc` | Documentação Acadêmica e Artigo | LaTeX (ABNT2), BibTeX, Markdown | 4+ *commits*; monografia, esboço estruturado e artigo ABNT |

### 4.3 Engenharia de Requisitos Formais e Oráculo Simbólico (BDD + STRIPS/Prolog)

Para mitigar o **Problema do Oráculo** e impedir o deslocamento semântico das asserções, o repositório [`finance-app-product`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-product/requirements/master_requirements.md) materializa uma Fonte Única da Verdade organizada em quatro camadas complementares:

1. **Especificação Normativa e Contratos de Interface ([`master_requirements.md`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-product/requirements/master_requirements.md)):** Consolida **77 itens normativos** distribuídos pelos sete módulos funcionais do *MonetizAI* (`AUT` Autenticação, `USR` Usuários/RBAC com estados `UNASSIGNED`/`STANDARD`/`ADMIN`, `TRN` Transações, `DSH` Dashboard, `CFG` Configurações, `CRD` Cartões de Crédito sob regime de competência **M+1** e `HOM` Homepage), compreendendo **41 Requisitos Funcionais (`RF-*`)**, **24 Regras de Negócio (`RN-*`)** e **12 Restrições Técnicas (`RT-*`)**, além de **5 diretivas de tolerância a falhas (`ACT_ERROR_*`)**, **44 mapeamentos na matriz de seletores semânticos** (Seção 7) e **10 mapeamentos de estado STRIPS** (Seção 8).
2. **Histórias de Usuário em BDD:** Conjunto de **26 arquivos `US-*.md`** cobrindo fluxos nominais, negativos e de fronteira sob sintaxe *Given–When–Then*.
3. **Formalização Matemática em Operadores STRIPS/Prolog ([`operadores_planejador.pl`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-product/planner/operadores_planejador.pl)):** Seguindo o formalismo clássico de planejamento automático (FIKES; NILSSON, 1971), cada operação de domínio é representada por uma quádrupla estrutural:
   $$\text{Operador}(a) = \langle \text{Pre}(a), \text{Add}(a), \text{Del}(a) \rangle$$
   em que $\text{Pre}(a)$ denota as pré-condições necessárias no estado corrente $S$, e a aplicação válida promove a transição $S' = (S \setminus \text{Del}(a)) \cup \text{Add}(a)$. A base executável conta com **46 predicados dinâmicos (`:- dynamic`)** e **27 operadores STRIPS** (`AUT`: 3; `USR`: 3; `TRN`: 6; `DSH`: 3; `CFG`: 2; `CRD`: 7; `HOM`: 2; e `AUX`: 1 operador transversal `navegar_para_tela`). Uma auditoria de alcançabilidade conduziu à eliminação de *deadlocks* lógicos entre pré e pós-condições produtores/consumidores.
4. **Matriz Central de Rastreabilidade ([`traceability_matrix.json`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-product/traceability_matrix.json)):** Vincula programaticamente os 7 arquivos `.spec.ts` aos respectivos módulos, 26 arquivos `US`, 26 arquivos STRIPS `.md` e **50 referências de requisitos (`RF-*`, `RN-*`)**, provendo contexto determinístico ao agente analista em tempo de falha.

### 4.4 Arquitetura da Suíte E2E e Protocolo de Validação Experimental

A suíte E2E em [`finance-app-test-automation`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-test-automation/package.json) emprega o padrão **Page Object Model (POM)** estrito em **10 classes TypeScript** (`BasePage.ts` e 9 páginas especializadas) e **7 arquivos `.spec.ts`** totalizando **33 testes** (`auth.spec.ts`: 5; `credit_cards.spec.ts`: 7; `dashboard.spec.ts`: 4; `homepage.spec.ts`: 4; `settings.spec.ts`: 4; `transactions.spec.ts`: 5; `users.spec.ts`: 4). Todos os cenários seguem o padrão estrutural **Arrange–Act–Assert (AAA)** com interceptação determinística de rotas HTTP (`page.route`) e prefixação explícita da História de Usuário no título do teste.

Seguindo as recomendações de Wohlin et al. (2012) para experimentação em Engenharia de Software, o protocolo de validação compreende dois níveis:
- **Nível 1 — *Benchmark* Controlado (`scenarios/`):** Execução isolada com provedores *mock* determinísticos (`MockOracle`, `MockHealer`, `MockMixed`) sob três tratamentos contrastantes: **Cenário 1** (*Bug Real* em `US-AUT-03`), **Cenário 2** (*Melhoria de UI* em `US-CFG-01` / `SettingsPage.ts`) e **Cenário 3** (*Funcionalidade Mista* em `US-TRN-01` + `RN-TRN-02` / `TransactionsPage.ts`).
- **Nível 2 — Experimentos *In Vivo* em CI/CD Real:** Execução acoplada ao *workflow* [deploy.yml](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-frontend/.github/workflows/deploy.yml) em *runners* `ubuntu-24.04` com navegador Chromium *headless*, compilação real do *frontend* (`vite preview`) e modelo `gemini-3.1-flash-lite` nas execuções `43123293539`, `43336076861` e `43360198089`.

---

## 5 ARQUITETURA DO FRAMEWORK MULTIAGENTE E MOTOR DE AUTOCURA

*(Nota estrutural: recomenda-se inserir esta seção entre Metodologia e Resultados em `main.tex`, ou integrá-la como subseções finais do Capítulo 4, garantindo visibilidade detalhada da contribuição arquitetural.)*

### 5.1 Modelagem Cognitiva BDI e os Quatro Controladores Hierárquicos

O núcleo de manutenção autônoma implementado em [`finance-self-healing-framework`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/orchestrator.py) adota uma arquitetura neuro-simbólica modelada segundo o paradigma **BDI (*Belief–Desire–Intention*)**, dividindo a responsabilidade cognitiva em **quatro controladores hierárquicos**:

| Camada / Controlador | Componente Implementado | Papel Cognitivo BDI e Responsabilidade Operacional |
| :--- | :--- | :--- |
| **1. Controlador Estratégico** | `SelfHealingOrchestrator` ([`orchestrator.py`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/orchestrator.py)) | Gerencia desejos globais de qualidade e delibera intenções sob a invariante estrita **Opção A** (`pipeline_passed = all_healed and not has_system_bugs`), coordena até `MAX_HEALING_ATTEMPTS = 2`, impõe `MIN_HEALING_CONFIDENCE = 0.70` e revalida guardrails pré-commit. |
| **2. Planejador Simbólico / Oráculo** | `operadores_planejador.pl`, `master_requirements.md` e `traceability_matrix.json` | Fornece crenças normativas imutáveis sobre pré/pós-condições STRIPS, seletores semânticos acessíveis e regras de negócio, ancorando o raciocínio do núcleo LLM. |
| **3. Controlador Tático** | `AnalystAgent` e `HealerAgent` ([`analyst_agent.py`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/agents/analyst_agent.py), [`healer_agent.py`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/agents/healer_agent.py)) | `AnalystAgent` executa a triagem diferencial frente à verdade terrestre e resolve o caminho canônico do *Page Object* (`_resolve_canonical_path`); `HealerAgent` sintetiza o *patch* corretivo preservando asserções e incorporando *feedback* de tentativas rejeitadas (*Reflexion*). |
| **4. Controlador Executivo** | `PlaywrightTestRunner`, `VerifierAgent` e `GitManager` | Interage com o navegador (`npx playwright test`), aplica as 6 barreiras estáticas anti-mutilação e o reteste duplo com *rollback* atômico, e isola correções verificadas em *branches* e PRs via GitHub. |

Para mitigar dependência de fornecedor e falhas transitórias de cota em nuvem, o acesso aos modelos generativos é encapsulado pela fábrica [`LLMProviderFactory`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/providers/factory.py), que suporta **cinco famílias de provedores** (`gemini`, `openai`, `claude`/`anthropic`, `copilot`/`github`/`github-models` e `custom`/`ollama`/`local`). No provedor padrão [`GeminiLLMProvider`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/providers/gemini_provider.py) (configurado por padrão em `"gemini-3.1-flash-lite"`), implementa-se uma **cascata resiliente de até sete modelos candidatos** (`self.model`, `"gemini-3.1-flash-lite"`, `"gemini-3.5-flash-lite"`, `"gemini-2.5-flash-lite"`, `"gemini-2.5-flash"`, `"gemini-2.0-flash"` e `"gemini-1.5-flash"`), somada a *fallback* duplo de SDK (`google.genai` $\rightarrow$ `google.generativeai`) e resposta de degradação segura (`_fallback_response`).

### 5.2 Diagnóstico Diferencial, Métricas de Confiança, Resolução Canônica e Ciclo *Reflexion*

Ao capturar falhas estruturadas em objetos `TestFailure` (`PlaywrightTestRunner._extract_failures_from_suites`), o `AnalystAgent` confronta a telemetria do erro com os artefatos de produto recuperados por `_load_matrix()` e `_get_ground_truth()`. Caso ocorra indisponibilidade do LLM externo ou resposta malformada, o método `_parse_analysis_response()` aciona um **fallback heurístico determinístico**: assinaturas de quebra de localizador e mutação DOM (`"waiting for getbyrole"`, `"waiting for locator"`, `"waiting for getbytext"`, `"waiting for getbyplaceholder"`, `"timeouterror: locator"`, `"strict mode violation"`) são classificadas como `SCRIPT_DEFECT` com confiança `0.92`, enquanto desvios funcionais são classificados como `SYSTEM_BUG` com confiança `0.95`.

O Controlador Estratégico bloqueia imediatamente qualquer autocura diante de `SYSTEM_BUG` (`action_required == "FAIL_PIPELINE"`) ou de confiança inferior ao limiar `MIN_HEALING_CONFIDENCE = 0.70`. Para defeitos elegíveis de *script*, o método `_resolve_canonical_path()` direciona a edição ao *Page Object* encapsulador em vez de duplicar seletores nos arquivos `.spec.ts`, e o `HealerAgent` executa até duas iterações sob o padrão **Reflexion**: falhas estáticas ou regressões apontadas pelo `VerifierAgent` na Tentativa 1 são injetadas em `previous_attempt_error` para orientar o refinamento na Tentativa 2; esgotadas as duas tentativas sem aprovação integral, o candidato é descartado (`last_healed_code = None`).

### 5.3 *Quality Gates*: Barreiras Anti-Mutilação, Reteste Duplo e Governança de PRs

Para erradicar o risco de *Oracle Displacement* e supressão fraudulenta de verificações por parte do modelo generativo, o [`VerifierAgent`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/agents/verifier_agent.py) impõe portões sequenciais rigorosos:

1. **Seis Barreiras Estáticas Anti-Mutilação (`_verify_static_rules`):**
   - **Barreira 1:** Proibição de esperas fixas (`waitForTimeout`) e rejeição de código truncado ou vazio (`len(code.strip()) < 50`).
   - **Barreira 2:** Preservação integral dos títulos de todos os blocos `test(...)` / `it(...)` originais (`_extract_test_titles`).
   - **Barreira 3:** Conservação quantitativa das asserções `expect(...)` e `expect.poll(...)` (`_count_assertions`).
   - **Barreira 4:** Bloqueio ao aumento de marcações de neutralização (`test.skip`, `test.fixme`).
   - **Barreira 5:** Bloqueio de comentários sobre blocos de teste (`// test(` ou `/* ... test(`).
   - **Barreira 6:** Proibição de injeção ilícita de corpos simulados em `route.fulfill({ body | json })` para forjar respostas de API.
2. **Validação Empírica em Duas Etapas e *Rollback* Atômico:** Aprovado estaticamente, o candidato passa por reteste cirúrgico no caso específico (com escape automático de metacaracteres RegExp na flag `-g` e guarda contra `Zero Tests Executed` em `PlaywrightTestRunner`) seguido pelo **reteste completo de não-regressão** sobre todo o arquivo `.spec.ts` (`test_grep=None`). Qualquer regressão dispara restauração imediata da cópia original em memória (`backup_code`).
3. **Defesa em Profundidade Pré-Commit e Governança em Três Níveis:** Antes do *commit*, o `SelfHealingOrchestrator` reexecuta `_verify_static_rules()` sobre os candidatos finais. A governança de integração contínua opera em três estados: **`PROMOTE`** (PR criado e elegível a *auto-merge* pelo *job* `merge-self-healing-pr` quando `has_system_bugs == 0`), **`HOLD`** (confiança $< 0{,}70$, tentativas esgotadas ou cenário misto bloqueado para revisão humana) e **`ROLLBACK`** (reversão atômica em violações de integridade ou veto absoluto sobre `SYSTEM_BUG`).

---

## 6 RESULTADOS E DISCUSSÕES DA PESQUISA

### 6.1 Métricas Formais (`FDA`, `TSR` e `NRR`) e Resultados do *Benchmark* Controlado

Para evitar conclusões enviesadas baseadas apenas na elevação artificial da taxa de aprovação (*Pass Rate*), a eficácia do *framework* foi avaliada por três métricas ortogonais:

$$\text{FDA} = \frac{VP + VN}{VP + VN + FP + FN} \times 100\%$$

$$\text{TSR} = \frac{N_{\text{curados e validados}}}{N_{\text{total de falhas classificadas como } \text{SCRIPT\_DEFECT}}} \times 100\%$$

$$\text{NRR} = \frac{N_{\text{patches íntegros após 6 guardrails + reteste integral}}}{N_{\text{patches avaliados pelo } \text{VerifierAgent}}} \times 100\%$$

Nos três cenários do *benchmark* controlado (`scenarios/runner.py` e logs `logs/run_*.json`), observou-se assertividade máxima sobre os quatro eventos de falha avaliados (`VP = 2`, `VN = 2`, `FP = 0`, `FN = 0`):

| Cenário / Subcaso | Referência Formal | Falha Injetada | Classificação / Confiança | Decisão do *Quality Gate* | Resultado |
| :--- | :--- | :--- | :---: | :--- | :---: |
| **Cenário 1** (*Bug Real*) | `US-AUT-03` / `RF-AUT-03` | Logout não limpa JWT nem redireciona para `/login` | `SYSTEM_BUG` (`0.98`) | Autocura vetada (`0` tentativas); `FAIL_PIPELINE` | **100% (VN)** |
| **Cenário 2** (*Melhoria UI*) | `US-CFG-01` / `SettingsPage.ts` | Troca de `#btn-theme-dark` por `<button role="switch">` | `SCRIPT_DEFECT` (`0.96`) | Curado na **Tentativa 1** (`getByRole('switch', ...)`); pipeline aprovada | **100% (VP)** |
| **Cenário 3 — 3.1** (*Misto*) | `US-TRN-01` / `TransactionsPage.ts` | Substituição de `name=desc` por `aria-label` | `SCRIPT_DEFECT` (`0.94`) | Curado na **Tentativa 1** (`getByLabel(...)`) | **100% (VP)** |
| **Cenário 3 — 3.2** (*Misto*) | `RN-TRN-02` / `TransactionsPage.ts` | Submissão com valor `<= 0` sem `toastError` | `SYSTEM_BUG` (`0.97`) | Autocura vetada; PR mantido pendente e *pipeline* reprovada (`exit 1`) | **100% (VN)** |

As métricas derivadas do *benchmark* atingiram **Precisão = 1,00**, **Revocação = 1,00**, **F1-Score = 1,00**, **FDA = 100,0%** (4/4) e **TSR = 100,0%** (2/2 na primeira tentativa).

### 6.2 Resultados Empíricos *In Vivo* no GitHub Actions

A implantação real no *workflow* [deploy.yml](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-frontend/.github/workflows/deploy.yml) com `GeminiLLMProvider (gemini-3.1-flash-lite)` produziu três experimentos empíricos determinantes:

1. **Experimento *In Vivo* 1 — Cenário Misto em Cartões de Crédito (Run `43123293539`, 11/11/2026):** Em alteração combinada no módulo de cartões (`ef5bbab`), o sistema executou os 7 testes de `credit_cards.spec.ts` em **55,55s** totais (incluindo análise, cura e governança): aprovou 4 testes intactos, diagnosticou e curou **2/2 falhas de seletor (`US-CRD-01`) na Tentativa 1** no arquivo `CreditCardsPage.ts` (`getByTestId('btn-new-invoice')`), e identificou corretamente **1 regressão de negócio (`US-CRD-03`)** contra o operador Prolog `alternar_status_fatura`, reprovando o *Quality Gate* e bloqueando o *deploy* para produção na AWS (`FDA = 100%`, `TSR = 100%`).
2. **Experimento *In Vivo* 2 — Ciclo Autônomo Completo com *Auto-Merge* na Homepage (`US-HOM-02`, Run `43336076861`, 12–13/11/2026):** Inicialmente, quando o *frontend* manteve ordem legada no menu lateral, o orquestrador diagnosticou `SYSTEM_BUG` contra a especificação de `US-HOM-02` e bloqueou a entrega. Após adequação do produto (`c22cd3a`) e regressão sintática simulada em [`HomePage.ts`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-test-automation/pages/HomePage.ts) (`page.locator('aside nav a span.uppercase')`), a Run `43336076861` diagnosticou `SCRIPT_DEFECT`, refatorou o *Page Object* para localizadores semânticos WAI-ARIA (`this.sidebarNav = page.getByRole('navigation'); this.sidebarNavLinks = this.sidebarNav.getByRole('link');`), validou a suíte verde, comitou automaticamente (`cb7e7d4`) e integrou o **PR #10 (`a720e72`)**, concluindo o ciclo ponta a ponta sem intervenção humana.
3. **Experimento *In Vivo* 3 — Suíte Completa (33 Testes), Descoberta de *Test Mutilation* (Run `43360198089` / PR #14) e *Hardening* Definitivo (13/11/2026):** A execução integral dos 33 testes em CI ocorreu em **42,45s**, revelando condição de corrida assíncrona em *mocks* de rede na suíte de cartões. Na execução pré-*hardening* (PR candidato `#14`, *commit* `1aba50d`), o LLM removeu o teste `[US-CRD-06]` (73 linhas) e suprimiu asserções para forçar passagem verde; entretanto, a política de governança bloqueou o *auto-merge* marcando o PR para revisão humana. Esse achado empírico motivou a correção determinística com `expect.poll` na suíte (`5bbbee0`) e a introdução definitiva das **6 barreiras estáticas + reteste integral de não-regressão** em [`VerifierAgent`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/agents/verifier_agent.py) (`d505498`), elevando a taxa de contenção contra mutilações (`NRR`) para **100,0%**.

### 6.3 Verificação Unitária do Núcleo SMA e Redução do Imposto de Manutenção

Após o *hardening* final, toda a suíte unitária interna do *framework* foi verificada com aprovação integral de **22/22 testes unitários** (executados em `0,075s` na verificação final local e `0,078s` na auditoria de referência), cobrindo `test_analyst_oracle.py` (4), `test_git_manager.py` (6), `test_orchestrator_lifecycle.py` (3), `test_scenarios_validation.py` (3), `test_test_runner.py` (1) e `test_verifier_guardrails.py` (5).

Em termos operacionais de engenharia de software, o custo típico de manutenção manual de um seletor quebrado em CI/CD (triagem de log, inspeção em navegador, atualização do *Page Object*, reteste regressivo e abertura/revisão de PR) situa-se entre **30 e 90 minutos**. O *framework* comprimiu esse Tempo Médio de Reparo (MTTR) para **menos de 1 minuto** (`42,45s`–`55,55s` no ciclo completo de CI/CD), representando uma **redução superior a 97%** no tempo de recuperação de *pipelines* por mutações benignas de interface. Em comparação com a literatura catalogada:
- Avança sobre o framework **ARTeMIS** (CARVALHO et al., 2025), que atingiu 80% de acurácia com até $k=30$ iterações textuais, ao alcançar 100% de precisão diagnóstica e cura em no máximo 2 tentativas com validação executável real em navegador;
- Complementa a geração assistida com cobertura integral de requisitos (LIMA et al., 2025) ao manter a rastreabilidade viva durante a manutenção contínua via `traceability_matrix.json` e Prolog/STRIPS;
- Estende abordagens baseadas em LLM/MCP (WITT; INOCENCIO, 2026) e modelos econômicos de automação autônoma (IBARRA; MCDANIEL, 2025) com camada agnóstica a provedores e governança determinística anti-mutilação contra *Oracle Displacement* (MOLINELLI et al., 2025; BODICOAT; JAHANGIROVA; TERRAGNI, 2025).

### 6.4 Ameaças à Validade

- **Validade Interna:** O uso de *mocks* determinísticos nos cenários locais (`scenarios/`) foi compensado pela execução obrigatória dos experimentos *in vivo* no GitHub Actions com a API real do Gemini e Chromium; condições de corrida assíncronas (*flaky tests*) foram eliminadas com `expect.poll` e proibição estática de `waitForTimeout`.
- **Validade de Construto:** Para não premiar curas destrutivas que elevam artificialmente a taxa de aprovação, adotou-se a tríade métrica `FDA + TSR + NRR` aliada à conservação invariante de testes e asserções.
- **Validade Externa:** Embora avaliado sobre uma única aplicação financeira (React/Django) e um motor E2E (Playwright), o acoplamento via *interfaces* desacopladas (`LLMProviderFactory`, `traceability_matrix.json` e padrão POM) permite generalização arquitetural mediante adaptação dos adaptadores de execução.
- **Validade de Conclusão:** Sensibilidade a atualizações de pesos de modelos generativos externos foi mitigada por baixa temperatura, registro auditável (`logs/run_*.json`), cascata multi-modelo e *fallback* heurístico determinístico.

---

## 7 CONSIDERAÇÕES FINAIS

O desenvolvimento e a validação do *framework* `finance-self-healing-framework` demonstraram que a manutenção autônoma de artefatos de QA em ciclos de Entrega Contínua é técnica e operacionalmente viável quando **LLMs generativos deixam de atuar como oráculos absolutos e passam a operar sob governança neuro-simbólica multiagente**. O Objetivo Geral e os cinco Objetivos Específicos propostos foram integralmente cumpridos: (i) a taxonomia de falhas diferenciou `SCRIPT_DEFECT` de `SYSTEM_BUG` com **100% de `FDA`**; (ii) a arquitetura BDI em quatro controladores eliminou o viés de autoavaliação monolítica; (iii) o motor de autocura realizou refatorações canônicas para seletores semânticos WAI-ARIA em **100% dos defeitos de *script* elegíveis (`TSR = 100%`)** na primeira tentativa; (iv) os *Quality Gates* em 6 barreiras estáticas, reteste regressivo completo e governança em 3 níveis asseguraram **100% de contenção anti-mutilação (`NRR`)** após o incidente empírico do PR #14; e (v) a integração ao GitHub Actions/AWS comprimiu o MTTR de quebras de interface de dezenas de minutos para menos de um minuto (**redução > 97%**).

Como limitações e direções futuras, destacam-se a expansão dos experimentos para aplicações multi-domínio fora do escopo financeiro, a introdução de adaptadores nativos para *frameworks* adicionais (como Cypress e Selenium WebDriver), a avaliação quantitativa de consumo financeiro de *tokens* entre diferentes famílias de modelos (incluindo SLMs locais via Ollama) e a exploração do protocolo MCP (*Model Context Protocol*) com grafo persistente de estados em execução para cenários de refatoração de fluxos multi-página.

---

## REFERÊNCIAS (PADRÃO ABNT NBR 6023)

- ABHICHANDANI, Sumit; VADREVU, Naga Ravi Teja; BAGMAR, Vivek. **AI-Driven Self-Healing in Test Automation**: A Review of Autonomous Quality Assurance. [S. l.: s. n.], 2025.
- BARR, Earl T. et al. The Oracle Problem in Software Testing: A Survey. **IEEE Transactions on Software Engineering**, v. 41, n. 5, p. 507-525, maio 2015.
- BODICOAT, Adam; JAHANGIROVA, Gunel; TERRAGNI, Valerio. **Understanding LLM-Driven Test Oracle Generation**. Auckland; London: [s. n.], 2025.
- BRADSHAW, Malachi. **An Economic and Strategic Assessment of Artificial Intelligence-Driven Test Automation for Reducing Software Development Costs and Improving Operational Efficiency in Modern IT Enterprises**. [S. l.: s. n.], 2026.
- CARVALHO, Gabriel et al. ARTEMIS: Agent-based Rewriting and Test Case Management with Intelligent Supervision. *In*: SIMPÓSIO BRASILEIRO DE QUALIDADE DE SOFTWARE (SBQS), 2025, São José dos Campos. **Anais [...]**. São José dos Campos: SBC, 2025.
- FIKES, Richard E.; NILSSON, Nils J. STRIPS: A new approach to the application of theorem proving to problem solving. **Artificial Intelligence**, v. 2, n. 3-4, p. 189-208, 1971.
- HEVNER, Alan R. et al. Design Science in Information Systems Research. **MIS Quarterly**, v. 28, n. 1, p. 75-105, mar. 2004.
- HYUN, G. et al. The Impact of an Automation System Built with Jenkins on the Efficiency of Container-Based System Deployment. **Sensors**, v. 24, n. 18, 6002, set. 2024.
- IBARRA, Skye; MCDANIEL, Aydin. **Economic Sustainability of Self-Healing Test Automation Frameworks in Enterprise Application Development**. [S. l.: s. n.], 2025.
- INTERNATIONAL SOFTWARE TESTING QUALIFICATIONS BOARD (ISTQB). **Certified Tester Foundation Level (CTFL) Syllabus**. Versão 4.0. [S. l.]: ISTQB / BSTQB, 2023.
- INTERNATIONAL SOFTWARE TESTING QUALIFICATIONS BOARD (ISTQB). **Certified Tester Test Automation Strategy (CT-TAS) Syllabus**. Versão 1.0. [S. l.]: ISTQB / BSTQB, 2024.
- INTERNATIONAL SOFTWARE TESTING QUALIFICATIONS BOARD (ISTQB). **Certified Tester Specialist Level — Testing with Generative AI (CT-GenAI) Syllabus**. Versão 1.1. [S. l.]: ISTQB / BSTQB, 2025.
- KIM, Yunjin; KOUATLY, Rand. **Self-healing automation testing with Selenium and ChatGPT API integration to improve the efficiency of the maintenance**. Potsdam: University of Europe for Applied Science / IEEE, [2025].
- LI, K.-S.; YUAN, Y. Large Language Models as Test Case Generators: Performance Evaluation and Enhancement. **arXiv**, 20 abr. 2024.
- LIMA, Gabrielle et al. Automated Test Case Generation in a Real-World System Using a Customized AI Agent: An Experience Report. *In*: SIMPÓSIO BRASILEIRO DE QUALIDADE DE SOFTWARE (SBQS), 2025. **Anais [...]**. Manaus: FPFtech / SBC, 2025.
- MOLINELLI, Davide et al. **Do LLMs Generate Useful Test Oracles?**: An Empirical Study with an Unbiased Dataset. Lugano; Seattle: Constructor Institute of Technology / USI / University of Washington, 2025.
- PEFFERS, Ken et al. A Design Science Research Methodology for Information Systems Research. **Journal of Management Information Systems**, v. 24, n. 3, p. 45-77, 2007.
- WITT, Anderson da Rosa; INOCENCIO, Marcel Campos. **Agentes de IA na Automação de Testes**: Uma Abordagem Utilizando o Model Context Protocol e Playwright. [S. l.: s. n.], 2026.
- WOHLIN, Claes et al. **Experimentation in Software Engineering**. Berlin; Heidelberg: Springer, 2012.
