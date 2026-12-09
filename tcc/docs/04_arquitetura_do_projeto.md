# Arquitetura Multiagente, Modelo Cognitivo BDI e Integração Simbólica

> **Projeto:** *Evolução Autônoma de Artefatos de QA: Um Framework de Orquestração Multiagente para a Manutenção Resiliente de Testes em Ciclos de Entrega Contínua*  
> **Autor:** Guilherme Galvão von Schmalz | **Orientador:** Prof. Breno Holanda  
> **Instituição:** UNINASSAU — Engenharia da Computação (Recife, 2026)  
> **Escopo:** Topologia sistêmica macroscópica, modelagem cognitiva BDI (*Belief-Desire-Intention*), decomposição em quatro controladores hierárquicos (Estratégico, Planejador Simbólico Prolog/STRIPS, Tático e Executivo), núcleo LLM agnóstico de provedor e acoplamento com CI/CD em nuvem AWS.

---

## 1. Visão Macroscópica da Arquitetura

A arquitetura do projeto adota uma abordagem **híbrida neuro-simbólica**: combina o raciocínio semântico probabilístico de Grandes Modelos de Linguagem (*Large Language Models* — LLMs) para interpretação de falhas de interface e refatoração de código TypeScript/Playwright com uma **camada simbólica determinística** (especificações normativas, matriz de rastreabilidade e planejador Prolog/STRIPS) e **barreiras algorítmicas rígidas** (*Quality Gates*).

```mermaid
flowchart TB
    subgraph SUT["Sistema Sob Teste e Nuvem AWS"]
        FE["finance-app-frontend"]
        BE["finance-app-backend API"]
        INFRA["finance-app-terraform: VPC, SG, IAM, ECR, S3, EC2"]
        FE --> BE
        INFRA --> FE
        INFRA --> BE
    end

    subgraph CICD["Pipeline CI/CD GitHub Actions"]
        JOB1["Job 1: test-e2e Quality Gate"]
        JOB2["Job 2: build-and-deploy ECR e EC2 via SSM"]
        JOB3["Job 3: merge-self-healing-pr"]
        JOB1 --> JOB2
        JOB1 --> JOB3
        JOB2 --> JOB3
    end

    subgraph PRODUCT["Base Formal e Oraculo em finance-app-product"]
        REQ["master_requirements.md: 77 itens normativos"]
        MATRIX["traceability_matrix.json: 50 refs e 7 specs"]
        PROLOG["operadores_planejador.pl: 27 operadores STRIPS e 46 dinamicos"]
        REQ --- MATRIX
        MATRIX --- PROLOG
    end

    subgraph SMA["Framework Multiagente BDI em finance-self-healing-framework"]
        ORCH["Controlador Estrategico: SelfHealingOrchestrator"]
        ANALYST["Controlador Tatico: AnalystAgent"]
        HEALER["Controlador Tatico: HealerAgent"]
        VERIFIER["Controlador Executivo: VerifierAgent"]
        RUNNER["Controlador Executivo: PlaywrightTestRunner"]
        GIT["Controlador Executivo: GitManager"]
        LLM["Factory Multi-Provedor: Gemini, OpenAI, Claude, Copilot, Custom"]
    end

    subgraph SUITE["Suíte E2E em finance-app-test-automation"]
        SPECS["7 arquivos .spec.ts: 33 testes Playwright"]
        PO["10 Page Objects: BasePage e paginas"]
        SPECS --> PO
    end

    FE -->|Trigger push ou PR| JOB1
    JOB1 -->|Aciona| ORCH
    ORCH --> RUNNER
    RUNNER -->|Executa| SPECS
    SPECS -->|Testa via browser| FE
    ORCH --> ANALYST
    ANALYST -->|Consulta verdade terrestre| PRODUCT
    ANALYST --> LLM
    ORCH --> HEALER
    HEALER --> LLM
    ORCH --> VERIFIER
    VERIFIER -->|Reteste e nao-regressao| RUNNER
    ORCH --> GIT
    GIT -->|Cria branch e PR| SUITE
    GIT -->|Emite outputs de governanca| JOB3
```

---

## 2. Modelagem Cognitiva BDI (*Belief–Desire–Intention*)

A orquestração de agentes segue o paradigma **BDI** (*Belief–Desire–Intention*), separando a percepção do ambiente de execução (crenças), as metas de qualidade e integridade do produto (desejos) e os planos comprometidos sob restrições operacionais (intenções). A **Tabela 1** mapeia cada abstração cognitiva BDI aos artefatos reais implementados em [orchestrator.py](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/orchestrator.py) e módulos auxiliares.

| Dimensão BDI | Definição Formal no Framework | Artefatos e Símbolos de Implementação |
| :--- | :--- | :--- |
| **Beliefs (Crenças)** | Estado observado da execução E2E (falhas, *stack traces*, seletores quebrados, contagens de testes), contrato formal de requisitos e pré/pós-condições STRIPS, estado do repositório Git (*branch* atual / *detached HEAD*) e *feedback* de tentativas anteriores (*Reflexion*). | `TestRunResult` e `TestFailure` em [test_runner.py](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/tools/test_runner.py); `traceability_matrix.json` e `operadores_planejador.pl` em `finance-app-product`; `GitManager.get_current_branch` em [git_manager.py](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/tools/git_manager.py); `previous_attempt_error` em [orchestrator.py](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/orchestrator.py#L181-L183). |
| **Desires (Desejos)** | 1) Não aprovar entregas com *bugs* funcionais reais do SUT (`has_system_bugs == 0`);<br>2) Reparar automaticamente apenas defeitos de *script* / fragilidade de seletores;<br>3) Preservar integralmente a força semântica dos testes (sem deleção de casos ou supressão de asserções). | Expressão `pipeline_passed = all_healed and not has_system_bugs` em [orchestrator.py](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/orchestrator.py#L96-L99); diretivas anti-mutilação em `HealerAgent` e `VerifierAgent._verify_static_rules`. |
| **Intentions (Intenções)** | Comprometimento de ação selecionado após deliberação:<br>- **`FAIL_PIPELINE`**: bloquear autocura se `failure_type == "SYSTEM_BUG"` ou `confidence < 0.70`;<br>- **`HEAL_SCRIPT`**: iniciar laço iterativo até `MAX_HEALING_ATTEMPTS = 2` sobre arquivo canônico resolvido e submeter candidato apenas se aprovado nos portões estático e empírico. | Fluxo de decisão em `SelfHealingOrchestrator._process_failure` e `_execute_healing_loop` ([orchestrator.py](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/orchestrator.py#L136-L239)); limiares em [config.py](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/config.py#L75-L77). |

---

## 3. Os Quatro Controladores Hierárquicos e o Núcleo Semântico LLM

Para evitar acoplamento monolítico entre interpretação de linguagem natural e controle de fluxo em CI/CD, o framework organiza sua operação em **quatro controladores hierárquicos** complementares:

### 3.1 Controlador Estratégico — `SelfHealingOrchestrator`

Implementado em [orchestrator.py](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/orchestrator.py), atua como o coordenador de alto nível do ciclo BDI:
1. **Deliberação de Pipeline (`run_pipeline`):** Invoca a execução inicial da suíte Playwright, coleta o conjunto de falhas e determina o veredito estratégico com base estrita na **Opção A de Segurança**:
   ```python
   # finance-self-healing-framework/orchestrator.py#L96-L99
   # Se houver qualquer BUG REAL DE SISTEMA ou falha não resolvida, a pipeline DEVE falhar (Opção A)
   has_system_bugs = len(self.system_bugs) > 0
   pipeline_passed = all_healed and not has_system_bugs
   ```
2. **Bloqueio de Segurança no Diagnóstico (`_process_failure`):** Antes de acionar qualquer geração de código, verifica se o diagnóstico aponta erro do produto (`action_required == "FAIL_PIPELINE" or failure_type == "SYSTEM_BUG"`) ou baixa confiança (`confidence < MIN_HEALING_CONFIDENCE`, onde `MIN_HEALING_CONFIDENCE = 0.70`), vetando a autocura em ambos os casos.
3. **Orquestração do Ciclo *Reflexion* (`_execute_healing_loop`):** Coordena no máximo `MAX_HEALING_ATTEMPTS = 2` ciclos entre `HealerAgent` e `VerifierAgent`, injetando o erro da tentativa rejeitada via `context_for_healer["previous_attempt_error"] = verifier_feedback`.
4. **Inferência de Escopo e Filtro Pré-Commit (`_infer_scope`, `_commit_verified_fix`):** Revalida todos os candidatos por meio de `self.verifier._verify_static_rules(...)` imediatamente antes da criação de *commits*, garantindo que código mutilado ou rejeitado nunca chegue a uma *branch* remota.
5. **Governança e Telemetria (`_finalize_prs_and_governance`, `_write_github_outputs`, `_save_execution_logs`, `_write_github_step_summary`):** Consolida resultados JSON em `logs/` e emite saídas estruturadas para o *workflow* do GitHub Actions.

---

### 3.2 Planejador Simbólico Prolog/STRIPS e Oráculo de Produto

Residente em [finance-app-product](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-product/planner/operadores_planejador.pl), esta camada fornece a **semântica formal imutável do negócio**. Diferentemente de abordagens baseadas apenas no histórico do DOM (*Record & Replay* ou seletores autocuráveis puros), aqui os pré-requisitos e efeitos esperados de cada ação do sistema são modelados declarativamente em Prolog/STRIPS:

- **Base Declarativa:** [operadores_planejador.pl](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-product/planner/operadores_planejador.pl) define **46 predicados dinâmicos (`:- dynamic`)** e **27 operadores STRIPS (`operador(Acao, PreCondicoes, ListaAdd, ListaDel)`)** cobrindo todos os 7 módulos (`AUT`: 3, `USR`: 3, `TRN`: 6, `DSH`: 3, `CFG`: 2, `CRD`: 7, `HOM`: 2) mais 1 operador auxiliar transversal (`AUX`: `navegar_para_tela`), consolidados em [formalizacao_strips_consolidada.md](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-product/planner/formalizacao_strips_consolidada.md).
- **Exemplos Verificados de Operadores no Domínio:**
  - *Autenticação (`AUT`):* exige estado `desconectado` e credencial válida; adiciona `autenticado(Email)`, `sessao_ativa(Email)`, `token_acesso_valido(Email)`, `usuario_registrado(Email)` e `papel(Email, unassigned)`, removendo `desconectado`:
    ```prolog
    operador(autenticar_google(Email, Credencial),
        [desconectado, credencial_valida(Credencial), email_credencial(Credencial, Email)],
        [autenticado(Email), sessao_ativa(Email), token_acesso_valido(Email), usuario_registrado(Email), papel(Email, unassigned)],
        [desconectado]
    ).
    ```
  - *Transações (`TRN`) e Rastreio de Consistência Analítica:* ao registrar uma transação válida, o operador insere o predicado `resumo_desatualizado(Usuario)`, formalizando que o módulo `DSH` deve recalcular os totais:
    ```prolog
    operador(criar_transacao(Usuario, Id, Desc, Valor, Tipo, Cat, SubCat, Data),
        [autenticado(Usuario), permissao_operacional(Usuario), dados_transacao_validos(Desc, Valor, Tipo, Cat, SubCat, Data)],
        [transacao(Id, Usuario, Desc, Valor, Tipo, Cat, SubCat, Data), resumo_desatualizado(Usuario)],
        []
    ).
    ```
  - *Cartões de Crédito (`CRD`) e Navegação Auxiliar (`AUX`):* controla transições determinísticas de estado de fatura e troca explícita de tela para prevenir *deadlocks* de planejamento:
    ```prolog
    operador(alternar_status_fatura(Usuario, FaturaId, StatusAntigo, NovoStatus),
        [autenticado(Usuario), permissao_operacional(Usuario), fatura_cartao(FaturaId, Usuario, Desc, Vencimento, StatusAntigo, Total)],
        [fatura_cartao(FaturaId, Usuario, Desc, Vencimento, NovoStatus, Total)],
        [fatura_cartao(FaturaId, Usuario, Desc, Vencimento, StatusAntigo, Total)]
    ).

    operador(navegar_para_tela(Usuario, TelaOrigem, TelaDestino),
        [autenticado(Usuario), permissao_operacional(Usuario), tela_ativa(Usuario, TelaOrigem)],
        [tela_ativa(Usuario, TelaDestino)],
        [tela_ativa(Usuario, TelaOrigem)]
    ).
    ```
- **Integração com o Núcleo LLM:** Quando ocorre uma falha em teste, o `AnalystAgent` não pergunta livremente ao LLM *"o que pode ter dado errado?"*. Em vez disso, carrega [traceability_matrix.json](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-product/traceability_matrix.json) (`_load_matrix`) e injeta os requisitos, *User Stories*, contratos de seletores e estados STRIPS pertinentes (`_get_ground_truth`) no contexto de inferência. Dessa forma, o LLM atua como **revisor semântico ancorado na verdade terrestre**, diferenciando desvios de contrato de negócio (*bug* de sistema) de desvios de implementação de interface (defeito de *script*).

---

### 3.3 Controlador Tático — `AnalystAgent` e `HealerAgent`

Responsável pelo raciocínio diagnóstico e pela síntese de correções:
- **`AnalystAgent`** ([analyst_agent.py](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/agents/analyst_agent.py)):
  - Mapeia o arquivo `.spec.ts` com falha aos módulos, requisitos e artefatos STRIPS via `_load_matrix` e `_get_ground_truth`.
  - Resolve o alvo arquitetural real da manutenção por meio de `_resolve_canonical_path` (linha 221): caso a falha decorra de um seletor encapsulado em um *Page Object*, aponta a correção para a classe POM canônica (ex.: [HomePage.ts](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-test-automation/pages/HomePage.ts)) em vez de duplicar código no `.spec.ts`.
  - Interpreta o veredito estruturado do LLM e dispõe de mecanismo determinístico de *fallback* heurístico (`_parse_analysis_response`, linhas 313–334) capaz de classificar com alta precisão falhas de localizador (`0.92` de confiança para `SCRIPT_DEFECT`) versus anomalias funcionais (`0.95` para `SYSTEM_BUG`).
- **`HealerAgent`** ([healer_agent.py](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/agents/healer_agent.py)):
  - Opera sob instruções explícitas de integridade (*anti-mutilation rules*), com proibição normativa de remover casos de teste, apagar asserções `expect(...)`, inserir `test.skip` ou substituir verificações reais por *mocks* forjados (`route.fulfill`).
  - Na segunda iteração do ciclo (`attempt = 2`), recebe integralmente o diagnóstico de rejeição do `VerifierAgent` (`previous_attempt_error`) para corrigir a própria proposta de código (*Reflexion*).

---

### 3.4 Controlador Executivo — `PlaywrightTestRunner`, `VerifierAgent` e `GitManager`

Materializa o contato seguro com o sistema de arquivos, o navegador e o controle de versão:
- **`PlaywrightTestRunner`** ([test_runner.py](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/tools/test_runner.py)): Abstrai a execução do Playwright CLI em ambientes Windows (`use_shell = (sys.platform == "win32")`) e Linux (`shell=False`), aplica escape automático de metacaracteres RegExp no parâmetro `-g` (`escaped_grep`), remove JSONs residuais antes de cada rodada, extrai falhas recursivamente (`_extract_failures_from_suites`) e aciona guarda contra execuções vazias (*Zero Tests Executed*).
- **`VerifierAgent`** ([verifier_agent.py](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/agents/verifier_agent.py)): Submete o código gerado a **6 barreiras estáticas anti-mutilação** (`_verify_static_rules`) seguidas de **validação empírica em duas etapas** (reteste cirúrgico no caso falho + reteste completo de não-regressão na suíte do arquivo), executando *rollback* automático para o *backup* em memória se qualquer regra ou teste regressivo falhar.
- **`GitManager`** ([git_manager.py](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/tools/git_manager.py)): Gerencia o fluxo Git em ambiente CI/CD com suporte a *detached HEAD* (`get_current_branch`), isolamento em *branch* de autocura (`get_healing_branch_name`, `ensure_session_branch`, `checkout_branch_from_base`), adição seletiva de arquivos (`commit_file`), criação automática de Pull Requests (`push_and_create_pr`) e *merge* programático (`merge_pr`).

---

## 4. Fluxo de Interação Entre Controladores e Núcleo LLM

O diagrama de sequência abaixo detalha a interação temporal entre a *pipeline* de CI/CD, os quatro controladores e o provedor LLM durante um ciclo completo de falha e autocura:

```mermaid
sequenceDiagram
    autonumber
    participant CI as GitHub Actions deploy.yml
    participant Strat as Controlador Estrategico SelfHealingOrchestrator
    participant Runner as Controlador Executivo PlaywrightTestRunner
    participant Oracle as Oraculo Product e Prolog/STRIPS
    participant TactA as Controlador Tatico AnalystAgent
    participant LLM as Nucleo Semantico LLM Provider
    participant TactH as Controlador Tatico HealerAgent
    participant Verif as Controlador Executivo VerifierAgent
    participant Git as Controlador Executivo GitManager

    CI->>Strat: Executa orquestrador no job test-e2e
    Strat->>Runner: Executa suite Playwright completa
    Runner-->>Strat: Retorna TestRunResult com TestFailure
    Strat->>TactA: Solicita diagnostico da falha
    TactA->>Oracle: Consulta traceability_matrix, master_requirements e operadores Prolog
    Oracle-->>TactA: Retorna verdade terrestre e mapeamento canonico
    TactA->>LLM: Solicita classificacao semantica vs Oraculo
    LLM-->>TactA: JSON com failure_type, action_required, confidence, target_file
    TactA-->>Strat: Entrega diagnostico + caminho canonico resolvido

    alt failure_type == SYSTEM_BUG ou confidence < 0.70
        Strat-->>CI: Aborta autocura, mantem pipeline vermelha FAIL_PIPELINE
    else SCRIPT_DEFECT com confidence >= 0.70
        loop attempt de 1 ate MAX_HEALING_ATTEMPTS igual a 2
            Strat->>TactH: Solicita reparo com erro + Oraculo + previous_attempt_error
            TactH->>LLM: Gera patch semantico preservando assercoes
            LLM-->>TactH: Codigo TypeScript candidato
            TactH-->>Strat: Entrega patch extraido
            Strat->>Verif: Valida 6 guardrails + reteste cirurgico + reteste completo
            alt Guardrail violado ou falha no reteste
                Verif->>Verif: Rollback atomico para backup original
                Verif-->>Strat: status rejected com feedback para Reflexion
            else Aprovado estatica e empiricamente
                Verif-->>Strat: status verified
            end
        end
        Strat->>Verif: Revalidacao final estatica pre-commit
        Strat->>Git: Commit cirurgico em branch isolada + push_and_create_pr
        Git-->>CI: Emite outputs de PR e status para build-and-deploy e merge-self-healing-pr
    end
```

---

## 5. Núcleo LLM Agnóstico de Provedor e Estratégia de Resiliência

Para garantir reprodutibilidade científica e independência de fornecedor (*vendor lock-in*), a camada cognitiva foi encapsulada atrás da fábrica [LLMProviderFactory](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/providers/factory.py), suportando **5 famílias de provedores**:
1. **`gemini`** (padrão configurado em [config.py](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/config.py#L58), utilizando `"gemini-3.1-flash-lite"`);
2. **`openai`** (modelos GPT);
3. **`claude` / `anthropic`**;
4. **`copilot` / `github` / `github-models`**;
5. **`custom` / `ollama` / `local`** (execução *on-premise* / modelos abertos).

A fábrica disponibiliza ainda detecção automática de credenciais disponíveis (`auto_detect_provider`). No provedor padrão ([gemini_provider.py](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/providers/gemini_provider.py)), a resiliência contra indisponibilidade de cota, *rate limits* ou depreciação de modelos é implementada em três níveis:
- **Cascata de 7 candidatos de modelo (`_get_candidate_models`):** percorre sequencialmente `[self.model, "gemini-3.1-flash-lite", "gemini-3.5-flash-lite", "gemini-2.5-flash-lite", "gemini-2.5-flash", "gemini-2.0-flash", "gemini-1.5-flash"]`;
- **Cascata dupla de SDK:** tenta inicialmente o cliente moderno `google.genai` e realiza *fallback* para `google.generativeai`;
- **Degradação graciosa (`_fallback_response`):** caso todas as chamadas externas de LLM falhem, retorna sinalização segura para que o `AnalystAgent` execute o *fallback* heurístico determinístico sem derrubar o orquestrador com exceções não tratadas.

---

## 6. Integração com a *Pipeline* de CI/CD e Infraestrutura AWS

Conforme definido em [deploy.yml](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-frontend/.github/workflows/deploy.yml), a arquitetura multiagente está embutida diretamente no ciclo de entrega contínua do *MonetizAI* em **3 *jobs* encadeados**:
1. **`test-e2e` (Quality Gate):** executa a suíte Playwright e, em caso de falha, aciona o `SelfHealingOrchestrator` com acesso aos segredos de LLM e aos repositórios de produto e automação.
2. **`build-and-deploy`:** condicionado à aprovação do *Quality Gate*, constrói as imagens Docker e realiza o *deploy* automatizado na infraestrutura AWS provisionada pelo Terraform (`vpc`, `security_group`, `iam`, `ecr`, `s3`, `ec2` em ambiente `prod`), comunicando-se via **Amazon ECR** e **AWS Systems Manager (SSM)**.
3. **`merge-self-healing-pr`:** executa governança automatizada sobre o *Pull Request* aberto pelo `GitManager`, promovendo o *merge* das correções de teste verificadas sem intervenção manual quando não há *bugs* reais de sistema pendentes.
