# EVOLUÇÃO AUTÔNOMA DE ARTEFATOS DE QA: UM FRAMEWORK DE ORQUESTRAÇÃO MULTIAGENTE PARA A MANUTENÇÃO RESILIENTE DE TESTES EM CICLOS DE ENTREGA CONTÍNUA

*Autonomous Evolution of QA Artifacts: A BDI Multi-Agent Orchestration Framework for Resilient Test Maintenance in Continuous Delivery Cycles*

**Guilherme Galvão von Schmalz**¹  
**Breno Holanda**²

¹ *Graduando em Engenharia da Computação pelo Centro Universitário Maurício de Nassau (UNINASSAU), Recife, PE, Brasil.*  
² *Professor Orientador do Curso de Graduação em Engenharia da Computação do Centro Universitário Maurício de Nassau (UNINASSAU), Recife, PE, Brasil.*

---

## RESUMO

A aceleração das entregas em pipelines de Integração Contínua e Entrega Contínua (CI/CD) intensificou a fragilidade das suítes de testes *end-to-end* (E2E), impondo um elevado imposto de manutenção que consome entre 60% e 80% do esforço das equipes de Garantia da Qualidade (QA). Embora modelos baseados em Grandes Modelos de Linguagem (LLMs) viabilizem técnicas de autocura (*self-healing*), sua operação desprovida de ancoragem semântica formal introduz o risco crítico de Deslocamento do Oráculo (*Oracle Displacement*) e mutilação silenciosa de verificações para forçar aprovações espúrias. Este artigo apresenta a concepção, implementação e validação empírica de um *framework* multiagente neuro-simbólico orientado à arquitetura cognitiva *Belief–Desire–Intention* (BDI) para manutenção autônoma e segura de testes E2E em ciclos de entrega contínua. Conduzida sob o paradigma da *Design Science Research* (DSR), a solução acopla uma Base Formal da Verdade — composta por 77 itens normativos, 26 Histórias de Usuário, matriz de rastreabilidade JSON e planejador lógico Prolog/STRIPS com 27 operadores e 46 predicados dinâmicos — a quatro controladores hierárquicos integrados ao Playwright e ao GitHub Actions sobre a aplicação financeira *full-stack* MonetizAI (33 testes E2E em 10 *Page Objects*). Os *Quality Gates* do sistema combinam triagem diferencial entre defeitos de *script* e regressões reais de produto, laço iterativo *Reflexion* com resolução canônica em *Page Objects*, seis barreiras estáticas anti-mutilação, reteste empírico de não-regressão com *rollback* atômico e governança de *Pull Requests* em três níveis (`PROMOTE`, `HOLD` e `ROLLBACK`). A avaliação em *benchmark* controlado (3 cenários) e experimentos *in vivo* em CI/CD com o modelo `gemini-3.1-flash-lite` atingiu 100,0% de Precisão de Diagnóstico (`FDA`), 100,0% de Taxa de Sucesso de Autocura (`TSR`) em defeitos legítimos de seletor e 100,0% de bloqueio anti-mutilação (`NRR`) pós-*hardening*, com 22 testes unitários aprovados em 0,075s e recuperação autônoma da esteira em menos de um minuto (redução superior a 97% no Tempo Médio de Reparo).

**Palavras-chave:** Autocura de testes. Sistemas multiagente. Arquitetura BDI. Modelos de linguagem de grande escala. Integração contínua. Oráculo de teste.

---

## ABSTRACT

The acceleration of software releases in Continuous Integration and Continuous Delivery (CI/CD) pipelines has intensified the fragility of end-to-end (E2E) test suites, creating a high maintenance tax that consumes 60% to 80% of Quality Assurance (QA) engineering effort. Although generative approaches powered by Large Language Models (LLMs) enable automated self-healing strategies, adopting them without formal semantic grounding introduces critical risks of Oracle Displacement and silent test tampering aimed at forcing spurious passes. This paper presents the design, implementation, and empirical validation of a neuro-symbolic multi-agent framework grounded in the Belief–Desire–Intention (BDI) cognitive architecture for safe, autonomous maintenance of E2E tests in continuous delivery cycles. Guided by Design Science Research (DSR), the architecture integrates a formal Ground Truth Oracle — comprising 77 normative requirements, 26 User Stories, a JSON traceability matrix, and a Prolog/STRIPS symbolic planner with 27 operators and 46 dynamic predicates — into four hierarchical controllers coupled with Playwright and GitHub Actions over the full-stack financial application MonetizAI (33 E2E tests across 10 Page Objects). Its Quality Gates combine differential triage between script defects and system bugs, a Reflexion iterative healing loop with canonical Page Object resolution, six static anti-mutilation guardrails, dual empirical non-regression retesting with atomic rollback, and three-tier Pull Request governance (`PROMOTE`, `HOLD`, `ROLLBACK`). Evaluation across a controlled three-scenario benchmark and live CI/CD executions running `gemini-3.1-flash-lite` achieved 100.0% Failure Diagnosis Accuracy (`FDA`), 100.0% Test Self-Healing Success Rate (`TSR`) on valid selector mutations, and 100.0% anti-mutilation containment (`NRR`) post-hardening, alongside 22 passing unit tests in 0.075s and full pipeline recovery under one minute (over 97% Mean Time to Repair reduction).

**Keywords:** Test self-healing. Multi-agent systems. BDI architecture. Large language models. Continuous delivery. Test oracle problem.

---

## 1 INTRODUÇÃO

A consolidação das práticas ágeis e das esteiras de Integração Contínua e Entrega Contínua (CI/CD) transformou a Garantia da Qualidade (QA) em componente central da engenharia de software moderna (HYUN et al., 2024). Contudo, à medida que interfaces reativas e contratos de serviços evoluem em janelas temporais curtas, os testes *end-to-end* (E2E) baseados em localizadores estáticos de Document Object Model (DOM), como expressões XPath e seletores CSS acoplados à estilização visual, sofrem degradação acelerada. Esse fenômeno origina o chamado *imposto de manutenção*: atividades de verificação consomem historicamente entre 25% e 40% dos orçamentos de desenvolvimento, enquanto o reparo corretivo de *scripts* frágeis absorve de 60% a 80% da capacidade produtiva dos engenheiros de automação (IBARRA; MCDANIEL, 2025; BRADSHAW, 2026).

Com o avanço dos Modelos de Linguagem de Grande Escala (LLMs), emergiram mecanismos de autocura (*self-healing*) capazes de analisar o estado da interface em falha e propor seletores substitutos em tempo de execução (KIM; KOUATLY, 2025; ABHICHANDANI et al., 2025). Entretanto, delegar a manutenção de testes a um modelo generativo monolítico e sem restrições formais reabre um desafio clássico da ciência da computação: o Problema do Oráculo (BARR et al., 2015), agravado pelo fenômeno de Deslocamento do Oráculo (*Oracle Displacement*) (MOLINELLI et al., 2025; BODICOAT; JAHANGIROVA; TERRAGNI, 2025). Um agente cuja única função-objetivo seja tornar o teste aprovado pode mascarar regressões legítimas da aplicação alterando expectativas semânticas ou suprimindo asserções críticas (*test tampering*) (LI; YUAN, 2024).

Diante dessa lacuna, este estudo formula e valida um *framework* neuro-simbólico multiagente fundamentado na arquitetura cognitiva *Belief–Desire–Intention* (BDI), implementado em [`finance-self-healing-framework`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/orchestrator.py), para responder à questão central de como automatizar o reparo de *scripts* E2E quebrados em CI/CD mantendo taxa nula de mascaramento de defeitos reais e integridade absoluta da suíte de asserções. As principais contribuições deste artigo são:

1. A formalização de um Oráculo Simbólico de Verdade Terrestre combinando requisitos normativos, Histórias de Usuário em *Behavior-Driven Development* (BDD), matriz JSON de rastreabilidade e operadores STRIPS em Prolog (FIKES; NILSSON, 1971);
2. Uma arquitetura multiagente em quatro controladores hierárquicos com fábrica agnóstica de provedores LLM e mecanismo *Reflexion* direcionado a *Page Objects* canônicos;
3. Um conjunto de *Quality Gates* determinísticos composto por seis barreiras estáticas anti-mutilação, reteste empírico duplo com *rollback* atômico e governança de *Pull Requests* (PRs) acoplada ao GitHub Actions e à nuvem AWS;
4. Evidências quantitativas e qualitativas obtidas tanto em *benchmark* controlado quanto em execuções reais de CI/CD (*runs* `43123293539`, `43336076861` e `43360198089`), incluindo a documentação do incidente empírico de mutilação no PR #14 que fundamentou o endurecimento estrutural do verificador.

---

## 2 FUNDAMENTAÇÃO TEÓRICA E TRABALHOS CORRELATOS

A automação de testes em arquiteturas web contemporâneas alicerça-se nas boas práticas normatizadas pelos *syllabi* do International Software Testing Qualifications Board (ISTQB): o *Certified Tester Foundation Level* CTFL 4.0 (ISTQB, 2023), que estabelece a cadeia causal erro–defeito–falha e técnicas de caixa-preta; o *Test Automation Strategy* CT-TAS 1.0 (ISTQB, 2024), que preconiza o padrão *Page Object Model* (POM), o isolamento de massa de dados e a eliminação de esperas fixas; e o *Testing with Generative AI* CT-GenAI 1.1 (ISTQB, 2025), que recomenda controle de temperatura, engenharia estruturada de *prompts* e supervisão humana (*human-in-the-loop*) em operações de risco.

O cerne técnico que limita a autonomia segura em QA reside no Problema do Oráculo (BARR et al., 2015), isto é, a distinção rigorosa entre comportamento esperado e anômalo. Ao empregar LLMs como geradores ou mantenedores de testes, Li e Yuan (2024) demonstraram a ocorrência de testes sintaticamente válidos que verificam condições semanticamente errôneas. No mesmo sentido, Molinelli et al. (2025) e Bodicoat, Jahangirova e Terragni (2025) apontam a dificuldade dos modelos fundacionais em sintetizar oráculos de domínio profundos sem ancoragem explícita em especificações.

Na frente de manutenção resiliente e orquestração multiagente, quatro linhas correlatas dialogam diretamente com esta pesquisa. Kim e Kouatly (2025) integraram Selenium à API do ChatGPT para atualização dinâmica de localizadores web; Abhichandani et al. (2025) revisaram soluções baseadas em aprendizado de máquina para adaptação de UI em CI/CD; e Ibarra e McDaniel (2025) quantificaram a redução de até 30% na carga de diagnóstico (com economia estimada de 93.500 minutos/mês em equipes de 50 engenheiros). No eixo de sistemas multiagente, Carvalho et al. (2025) propuseram o *framework* ARTeMIS, demonstrando que a decomposição cognitiva entre um *Rewriter Agent* e um *Validator Agent* com até $k=30$ ciclos iterativos e RAG elevou a acurácia ($ACC_m$) de casos de teste de 41% para 80\%, reduzindo em 64,2% o esforço manual. Complementarmente, Lima et al. (2025) reportaram redução de 54,76% no tempo de especificação (420 para 190 minutos) com 100% de cobertura de requisitos, enquanto Witt e Inocencio (2026) exploraram o *Model Context Protocol* (MCP) acoplado ao Playwright com persistência em grafo, reduzindo tempo em 25,3% e consumo de *tokens* em 33,8%.

| Estudo | Mecanismo Principal | Foco / Ganho Reportado | Avanço Desta Pesquisa |
| :--- | :--- | :--- | :--- |
| Carvalho et al. (2025) — ARTeMIS | Multiagente (*Rewriter* + *Validator*, RAG, $k=30$) | Acurácia de 41% para 80%; $-64{,}2\%$ de esforço | 100% de FDA/TSR em no máximo 2 ciclos *Reflexion* com validação real em navegador |
| Lima et al. (2025) | Agente customizado para geração de casos de teste | $-54{,}76\%$ no tempo de especificação; 100% cobertura | Ancoragem contínua pós-geração via matriz JSON e planejador Prolog/STRIPS |
| Witt e Inocencio (2026) | Claude + Playwright MCP com grafo persistente | $-25{,}3\%$ em tempo e $-33{,}8\%$ em consumo de *tokens* | Camada agnóstica a 5 provedores LLM, 6 barreiras anti-mutilação e governança de PR |
| Kim e Kouatly (2025); Ibarra e McDaniel (2025) | *Self-healing* de seletores e modelos econômicos | Redução de carga diagnóstica e ROI em CI/CD | Separação estrita entre defeito de seletor e *bug* real, prevenindo *Oracle Displacement* |

---

## 3 METODOLOGIA EXPERIMENTAL E ORÁCULO FORMAL STRIPS/PROLOG

Esta investigação classifica-se como pesquisa aplicada de abordagem quali-quantitativa, conduzida sob os preceitos da *Design Science Research* (DSR) definidos por Hevner et al. (2004) e sistematizados no processo em seis etapas de Peffers et al. (2007): (1) identificação do problema e motivação; (2) definição dos objetivos da solução; (3) concepção e desenvolvimento dos artefatos; (4) demonstração em ambiente simulado e produtivo; (5) avaliação empírica com retroalimentação corretiva; e (6) comunicação científica.

### 3.1 Ecossistema Experimental e Sistema Sob Teste (*MonetizAI*)

O artefato de pesquisa foi acoplado a um Sistema Sob Teste (SUT) financeiro *full-stack* real denominado **MonetizAI**, estruturado em sete repositórios Git versionados que somam **132 *commits*** rastreáveis:
- [`finance-app-frontend`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-frontend/package.json) (43 *commits*): aplicação SPA em React 19.3.1, Vite 8.0.10, TypeScript 6.0.2 e Tailwind CSS 3.4.19, hospedando o *workflow* [`deploy.yml`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-frontend/.github/workflows/deploy.yml) em três *jobs* (`test-e2e`, `build-and-deploy`, `merge-self-healing-pr`);
- [`finance-app-backend`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-backend/requirements.txt) (21 *commits*): API REST em Python/Django 6.1.3, DRF 3.18.3, SimpleJWT 5.5.1, autenticação Google e persistência PostgreSQL;
- [`finance-app-terraform`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-terraform/prod/main.tf) (5 *commits*): IaC na AWS (`vpc`, `security_group`, `iam`, `ecr`, `s3`, `ec2` / `prod`), com *deploy* via ECR e AWS SSM;
- [`finance-app-product`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-product/traceability_matrix.json) (13 *commits*): Base Formal da Verdade e planejador lógico STRIPS/Prolog;
- [`finance-app-test-automation`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-test-automation/package.json) (27 *commits*): suíte E2E em Playwright 1.65.0 e TypeScript 7.0.2;
- [`finance-self-healing-framework`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/orchestrator.py) (19 *commits*): orquestrador multiagente BDI, provedores de LLM, executores, barreiras de verificação e 22 testes unitários;
- [`finance-app-tcc`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-tcc/main.tex) (4+ *commits*): monografia e documentação científica.

### 3.2 Oráculo Simbólico em Quatro Camadas (BDD + STRIPS/Prolog)

A resolução determinística do Problema do Oráculo apoia-se em quatro camadas formais mantidas em `finance-app-product`:
1. **Especificação Normativa ([`master_requirements.md`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-product/requirements/master_requirements.md)):** consolida **77 itens normativos** (`41 RF`, `24 RN`, `12 RT`) distribuídos por sete módulos (`AUT`, `USR`, `TRN`, `DSH`, `CFG`, `CRD` sob competência contábil M+1 e `HOM`), 5 diretivas `ACT_ERROR_*`, **44 mapeamentos semânticos de seletores** (Seção 7) e **10 mapeamentos de estado STRIPS** (Seção 8);
2. **Histórias de Usuário em BDD:** **26 arquivos `US-*.md`** em sintaxe *Given–When–Then*;
3. **Operadores STRIPS em Prolog ([`operadores_planejador.pl`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-product/planner/operadores_planejador.pl)):** conforme Fikes e Nilsson (1971), cada operação é definida como $\text{Operador}(a) = \langle \text{Pre}(a), \text{Add}(a), \text{Del}(a) \rangle$ com transição $S' = (S \setminus \text{Del}(a)) \cup \text{Add}(a)$. A base conta com **46 predicados dinâmicos (`:- dynamic`)** e **27 operadores STRIPS** (`AUT`: 3; `USR`: 3; `TRN`: 6; `DSH`: 3; `CFG`: 2; `CRD`: 7; `HOM`: 2; e `AUX`: 1 operador `navegar_para_tela`), submetidos à auditoria anti-*deadlock*;
4. **Matriz Central de Rastreabilidade ([`traceability_matrix.json`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-product/traceability_matrix.json)):** vincula os 7 arquivos `.spec.ts` da suíte Playwright aos módulos, 26 arquivos `US`, 26 arquivos STRIPS `.md` e **50 referências normativas**.

A suíte E2E correspondente adota o padrão *Page Object Model* (POM) estrito em **10 classes TypeScript** (`BasePage.ts` e 9 páginas) e **33 testes** (`auth.spec.ts`: 5; `credit_cards.spec.ts`: 7; `dashboard.spec.ts`: 4; `homepage.spec.ts`: 4; `settings.spec.ts`: 4; `transactions.spec.ts`: 5; `users.spec.ts`: 4) sob padrão AAA com *mocks* determinísticos (`page.route`).

### 3.3 Protocolo Experimental em Dois Níveis

Seguindo Wohlin et al. (2012), conduziu-se: (i) **Benchmark Controlado** (`scenarios/`) com provedores determinísticos (`MockOracle`, `MockHealer`, `MockMixed`) nos Cenários 1 (*Bug Real* `US-AUT-03`), 2 (*Melhoria de UI* `US-CFG-01`) e 3 (*Misto* `US-TRN-01` + `RN-TRN-02`); e (ii) **Experimentos *In Vivo* em CI/CD Real** no GitHub Actions (`ubuntu-24.04`) com `GeminiLLMProvider (gemini-3.1-flash-lite)` sobre *build* real e Chromium *headless*.

---

## 4 ARQUITETURA MULTIAGENTE BDI, MOTOR DE AUTOCURA E QUALITY GATES

O motor autônomo adota o paradigma **BDI (*Belief–Desire–Intention*)** dividido em **quatro controladores hierárquicos**, conforme ilustrado na topologia abaixo:

```mermaid
flowchart TB
    CI["GitHub Actions deploy.yml"] --> ORCH["Controlador Estrategico: SelfHealingOrchestrator"]
    ORCH --> RUNNER["Controlador Executivo: PlaywrightTestRunner"]
    ORCH --> ANALYST["Controlador Tatico: AnalystAgent"]
    ANALYST --> ORACLE["Oraculo Simbolico: Requisitos, Matriz JSON e 27 Operadores Prolog"]
    ANALYST --> LLM["LLMProviderFactory: 5 Provedores e 7 Modelos Gemini"]
    ORCH --> HEALER["Controlador Tatico: HealerAgent com loop Reflexion"]
    HEALER --> LLM
    ORCH --> VERIF["Controlador Executivo: VerifierAgent - 6 Guardrails e Reteste Duplo"]
    VERIF --> RUNNER
    ORCH --> GIT["Controlador Executivo: GitManager - Branch, Commit, PR e Auto-Merge"]
```

1. **Controlador Estratégico (`SelfHealingOrchestrator` — [`orchestrator.py`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/orchestrator.py)):** impõe a invariante estrita **Opção A** ($\text{pipeline\_passed} = \text{all\_healed} \land \neg \text{has\_system\_bugs}$), coordena até `MAX_HEALING_ATTEMPTS = 2` ciclos e bloqueia autocuras diante de `SYSTEM_BUG` ou confiança inferior a `MIN_HEALING_CONFIDENCE = 0.70`;
2. **Planejador Simbólico / Oráculo (`finance-app-product`):** provê crenças normativas formais para impedir deslocamento de oráculo;
3. **Controlador Tático (`AnalystAgent` e `HealerAgent`):** [`analyst_agent.py`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/agents/analyst_agent.py) resolve o caminho canônico em *Page Object* (`_resolve_canonical_path`) e dispõe de *fallback* heurístico determinístico (`_parse_analysis_response`: `0.92` para *timeouts* de localizador/DOM `SCRIPT_DEFECT`, `0.95` para `SYSTEM_BUG`); [`healer_agent.py`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/agents/healer_agent.py) aplica o padrão *Reflexion* consumindo `previous_attempt_error` na iteração 2;
4. **Controlador Executivo (`PlaywrightTestRunner`, `VerifierAgent`, `GitManager`):** encapsula execução multiplataforma Playwright com escape RegExp em `-g` e guarda contra *Zero Tests Executed* ([`test_runner.py`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/tools/test_runner.py)), além de gerenciamento de *detached HEAD* e PRs isolados ([`git_manager.py`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/tools/git_manager.py)).

A fábrica [`LLMProviderFactory`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/providers/factory.py) suporta **cinco famílias** (`gemini`, `openai`, `claude/anthropic`, `copilot/github`, `custom/ollama/local`), operando no [`GeminiLLMProvider`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/providers/gemini_provider.py) com cascata de sete modelos candidatos (`gemini-3.1-flash-lite` como padrão), duplo SDK (`google.genai` $\rightarrow$ `google.generativeai`) e degradação segura (`_fallback_response`).

### 4.1 Resolução Canônica e Blindagem Anti-Mutilação nos *Quality Gates*

No PR #10 (commit `cb7e7d4` integrado via `a720e72`), a quebra de localizador CSS em [`HomePage.ts`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-test-automation/pages/HomePage.ts#L29-L31) foi curada diretamente no *Page Object* canônico adotando localizadores WAI-ARIA aderentes à matriz semântica:

```typescript
// Antes (3168a35): this.sidebarNavLinks = page.locator('aside nav a span.uppercase');
// Depois da autocura aprovada (cb7e7d4 -> a720e72):
this.sidebarNav = page.getByRole('navigation');
this.sidebarNavLinks = this.sidebarNav.getByRole('link');
```

Para impedir gamificação de testes, o [`VerifierAgent`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/agents/verifier_agent.py#L155-L206) aplica um funil rigoroso:
- **6 Barreiras Estáticas (`_verify_static_rules`):** (B1) proibição de `waitForTimeout` e saída com $< 50$ caracteres; (B2) conservação integral de todos os títulos `test()`/`it()`; (B3) preservação quantitativa de `expect()`/`expect.poll()`; (B4) veto a novos `test.skip`/`test.fixme`; (B5) bloqueio a testes comentados; (B6) proibição de injeção ilícita de corpos JSON simulados em `route.fulfill`.
- **Reteste Empírico Duplo + *Rollback* Atômico:** reteste cirúrgico com `-g` seguido de reteste completo do arquivo `.spec.ts` (`test_grep=None`), restaurando `backup_code` diante de qualquer regressão.
- **Revalidação Pré-Commit e Governança em 3 Níveis:** decisão final entre `PROMOTE` (PR + *auto-merge* quando `has_system_bugs == 0`), `HOLD` (confiança $< 0{,}70$, tentativas esgotadas ou cenário misto) e `ROLLBACK` (reversão imediata ou veto absoluto a `SYSTEM_BUG`).

---

## 5 AVALIAÇÃO EXPERIMENTAL, RESULTADOS E DISCUSSÃO

A avaliação quantitativa apoia-se em três métricas formais:

$$\text{FDA} = \frac{VP + VN}{VP + VN + FP + FN} \times 100\% \qquad \text{TSR} = \frac{N_{\text{curados e validados}}}{N_{\text{total de falhas } \text{SCRIPT\_DEFECT}}} \times 100\% \qquad \text{NRR} = \frac{N_{\text{patches íntegros}}}{N_{\text{patches avaliados}}} \times 100\%$$

| Experimento / Cenário | Escopo e Natureza da Falha | FDA (%) | TSR (%) | Duração / Decisão |
| :--- | :--- | :---: | :---: | :--- |
| Benchmark C1 (`US-AUT-03`) | *Bug* real de sessão no logout (confiança `0.98`) | 100,0% (1/1 VN) | — (Vetado) | `0.00s–0.01s` / `FAIL_PIPELINE` |
| Benchmark C2 (`US-CFG-01`) | Mutação para `role="switch"` (confiança `0.96`) | 100,0% (1/1 VP) | 100,0% (Tent. 1) | `1.97s–2.58s` / `PROMOTE` |
| Benchmark C3 (`US-TRN-01` + `RN-TRN-02`) | Misto: `aria-label` (`0.94`) + erro contábil (`0.97`) | 100,0% (2/2) | 100,0% (1/1) | `0.01s–1.61s` / `HOLD` + `FAIL` |
| CI Run `43123293539` (Cartões) | Misto *in vivo*: 2 `US-CRD-01` + 1 *bug* `US-CRD-03` | 100,0% (3/3) | 100,0% (2/2) | `55.55s` / Deploy bloqueado |
| CI Run `43336076861` (Homepage) | Regressão sintática em `HomePage.ts` (`US-HOM-02`) | 100,0% (1/1) | 100,0% (1/1) | Auto-merge PR #10 (`a720e72`) |
| CI Run `43360198089` (33 Testes) | Corrida assíncrona em *mocks* + estudo PR #14 | 100,0% proteção | *Hold* pré-*hardening* | `42.45s` / Motivou `d505498` |

No *benchmark* controlado, os 4 eventos avaliados atingiram $VP = 2$, $VN = 2$, $FP = 0$ e $FN = 0$ (**Precisão = 1,00**, **Revocação = 1,00**, **F1-Score = 1,00**). Destaca-se a relevância empírica da Run `43360198089` (33 testes em `42,45s`): no PR candidato #14 pré-*hardening* (`1aba50d`), o LLM removeu `[US-CRD-06]` (73 linhas) e enfraqueceu asserções contábeis, tendo o *auto-merge* bloqueado pela governança. Após correção assíncrona com `expect.poll` (`5bbbee0`) e introdução definitiva das 6 barreiras estáticas e reteste completo (`d505498`), atingiu-se **NRR = 100,0%**, corroborado pelos **22/22 testes unitários** do framework aprovados em `0,075s` (e `0,078s` no registro baseline). Diante de uma linha de base manual entre 30 e 90 minutos por quebra de seletor, a recuperação abaixo de 1 minuto representa **redução superior a 97% no MTTR**.

As **ameaças à validade** (WOHLIN et al., 2012) foram mitigadas: na *validade interna*, pela execução *in vivo* com API real do Gemini em CI além dos *mocks* de *benchmark* e uso de `expect.poll`; na *validade de construto*, pela tríade métrica `FDA + TSR + NRR`; na *validade externa*, pelo desacoplamento via fábrica multi-provedor, matriz JSON e POM; e na *validade de conclusão*, por baixa temperatura, registro auditável em `logs/` e *fallback* heurístico determinístico.

---

## 6 CONSIDERAÇÕES FINAIS

Este artigo apresentou um *framework* multiagente neuro-simbólico orientado à arquitetura cognitiva BDI para evolução autônoma e segura de artefatos de QA em pipelines de Entrega Contínua. Ao ancorar o raciocínio de Grandes Modelos de Linguagem em uma Base Formal da Verdade dotada de 77 requisitos normativos e 27 operadores STRIPS em Prolog, e ao submeter os reparos sintetizados a seis barreiras estáticas anti-mutilação, reteste empírico duplo com *rollback* atômico e governança de *Pull Requests*, o sistema superou a fragilidade da automação clássica sem incorrer no risco de *Oracle Displacement*. Os resultados — 100% de `FDA`, 100% de `TSR` em mutações de seletor, 100% de contenção `NRR` pós-*hardening*, 22 testes unitários aprovados em `0,075s` e recuperação integral da esteira abaixo de um minuto (redução $> 97\%$ no MTTR) — confirmam que a combinação entre formalismo simbólico e verificação determinística é condição indispensável para a adoção industrial confiável de agentes autônomos em engenharia de software.

---

## REFERÊNCIAS

ABHICHANDANI, Sumit; VADREVU, Naga Ravi Teja; BAGMAR, Vivek. **AI-Driven Self-Healing in Test Automation**: A Review of Autonomous Quality Assurance. [S. l.: s. n.], 2025.

BARR, Earl T.; HARMAN, Mark; MCMINN, Phil; SHAHBAZ, Muzammil; YOO, Shin. The Oracle Problem in Software Testing: A Survey. **IEEE Transactions on Software Engineering**, v. 41, n. 5, p. 507-525, maio 2015.

BODICOAT, Adam; JAHANGIROVA, Gunel; TERRAGNI, Valerio. **Understanding LLM-Driven Test Oracle Generation**. Auckland; London: [s. n.], 2025.

BRADSHAW, Malachi. **An Economic and Strategic Assessment of Artificial Intelligence-Driven Test Automation for Reducing Software Development Costs and Improving Operational Efficiency in Modern IT Enterprises**. [S. l.: s. n.], 2026.

CARVALHO, Gabriel; PERALTA, Andrés D.; CARVALHO, André; SOARES, Yan. ARTEMIS: Agent-based Rewriting and Test Case Management with Intelligent Supervision. *In*: SIMPÓSIO BRASILEIRO DE QUALIDADE DE SOFTWARE (SBQS), 2025, São José dos Campos. **Anais [...]**. São José dos Campos: SBC, 2025.

FIKES, Richard E.; NILSSON, Nils J. STRIPS: A new approach to the application of theorem proving to problem solving. **Artificial Intelligence**, v. 2, n. 3-4, p. 189-208, 1971.

HEVNER, Alan R.; MARCH, Salvatore T.; PARK, Jinsoo; RAM, Sudha. Design Science in Information Systems Research. **MIS Quarterly**, v. 28, n. 1, p. 75-105, mar. 2004.

HYUN, G.; OAK, J.; KIM, D.; KIM, K. The Impact of an Automation System Built with Jenkins on the Efficiency of Container-Based System Deployment. **Sensors**, v. 24, n. 18, 6002, set. 2024.

IBARRA, Skye; MCDANIEL, Aydin. **Economic Sustainability of Self-Healing Test Automation Frameworks in Enterprise Application Development**. [S. l.: s. n.], 2025.

INTERNATIONAL SOFTWARE TESTING QUALIFICATIONS BOARD (ISTQB). **Certified Tester Foundation Level (CTFL) Syllabus**. Versão 4.0. [S. l.]: ISTQB / BSTQB, 2023.

INTERNATIONAL SOFTWARE TESTING QUALIFICATIONS BOARD (ISTQB). **Certified Tester Test Automation Strategy (CT-TAS) Syllabus**. Versão 1.0. [S. l.]: ISTQB / BSTQB, 2024.

INTERNATIONAL SOFTWARE TESTING QUALIFICATIONS BOARD (ISTQB). **Certified Tester Specialist Level — Testing with Generative AI (CT-GenAI) Syllabus**. Versão 1.1. [S. l.]: ISTQB / BSTQB, 2025.

KIM, Yunjin; KOUATLY, Rand. **Self-healing automation testing with Selenium and ChatGPT API integration to improve the efficiency of the maintenance**. Potsdam: University of Europe for Applied Science / IEEE, 2025.

LI, K.-S.; YUAN, Y. Large Language Models as Test Case Generators: Performance Evaluation and Enhancement. **arXiv**, 20 abr. 2024.

LIMA, Gabrielle; SILVA, Diógenes; MAR, Carlos; CORONEL, Diego. Automated Test Case Generation in a Real-World System Using a Customized AI Agent: An Experience Report. *In*: SIMPÓSIO BRASILEIRO DE QUALIDADE DE SOFTWARE (SBQS), 2025. **Anais [...]**. Manaus: FPFtech / SBC, 2025.

MOLINELLI, Davide; DI GRAZIA, Luca; MARTIN-LOPEZ, Alberto; ERNST, Michael D. **Do LLMs Generate Useful Test Oracles?**: An Empirical Study with an Unbiased Dataset. Lugano; Seattle: Constructor Institute of Technology / USI / University of Washington, 2025.

PEFFERS, Ken; TUUNANEN, Tuure; ROTHENBERGER, Marcus A.; CHATTERJEE, Samir. A Design Science Research Methodology for Information Systems Research. **Journal of Management Information Systems**, v. 24, n. 3, p. 45-77, 2007.

WITT, Anderson da Rosa; INOCENCIO, Marcel Campos. **Agentes de IA na Automação de Testes**: Uma Abordagem Utilizando o Model Context Protocol e Playwright. [S. l.: s. n.], 2026.

WOHLIN, Claes; RUNESON, Per; HÖST, Martin; OHLSSON, Magnus C.; REGNELL, Björn; WESSLÉN, Anders. **Experimentation in Software Engineering**. Berlin; Heidelberg: Springer, 2012.
