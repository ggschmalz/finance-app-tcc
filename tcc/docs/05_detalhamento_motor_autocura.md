# Detalhamento do Motor de Autocura (*Self-Healing*), Confiança e *Quality Gates*

> **Projeto:** *Evolução Autônoma de Artefatos de QA: Um Framework de Orquestração Multiagente para a Manutenção Resiliente de Testes em Ciclos de Entrega Contínua*  
> **Autor:** Guilherme Galvão von Schmalz | **Orientador:** Prof. Breno Holanda  
> **Instituição:** UNINASSAU — Engenharia da Computação (Recife, 2026)  
> **Escopo:** Mecânica detalhada do motor de autocura em [finance-self-healing-framework](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/orchestrator.py), abrangendo captura de estado DOM e telemetria via Playwright, diagnóstico diferencial frente ao Oráculo, cálculo e limiar de confiança, geração semântica com laço *Reflexion*, as 6 barreiras estáticas anti-mutilação, retestes empíricos com *rollback* atômico e governança de PRs em 3 níveis.

---

## 1. Ciclo de Vida Completo do Motor de Autocura

O motor de autocura (*self-healing engine*) opera como um **pipeline determinístico-cognitivo em cinco estágios**: (1) Captura de Telemetria e Estado DOM/Acessibilidade; (2) Diagnóstico Diferencial vs. Oráculo; (3) Portão de Elegibilidade e Confiança; (4) Síntese Semântica em Ciclo *Reflexion*; e (5) *Quality Gates* Estático/Empírico e Governança de PR.

```mermaid
flowchart TD
    A["Execucao Playwright: PlaywrightTestRunner"] --> B{"Zero Tests Executed?"}
    B -->|Sim| Z["Bloqueio de seguranca: evita falso positivo"]
    B -->|Nao| C{"Ha TestFailure na suite?"}
    C -->|Nao| OK["Pipeline Aprovada: Build e Deploy"]
    C -->|Sim| D["AnalystAgent: Leitura de Telemetria + Oraculo Product"]
    D --> E{"Classificacao e Confianca"}
    E -->|SYSTEM_BUG ou FAIL_PIPELINE| BUG["Veto absoluto: nunca autocurar bug de sistema"]
    E -->|SCRIPT_DEFECT com confidence < 0.70| HOLD1["HOLD: Suspensao por baixa confianca"]
    E -->|SCRIPT_DEFECT com confidence >= 0.70| CAN["Resolve alvo canonico: Page Object vs Spec"]
    CAN --> LOOP["Inicio do ciclo Reflexion: attempt = 1..2"]
    LOOP --> HEAL["HealerAgent gera patch semantico com regra anti-mutilacao"]
    HEAL --> SG["VerifierAgent: 6 Barreiras Estaticas _verify_static_rules"]
    SG -->|Rejeitado| RB1["Rollback + Injeta feedback em previous_attempt_error"]
    SG -->|Aprovado| RE1["Reteste Cirurgico com -g escaped_grep"]
    RE1 -->|Falhou| RB1
    RE1 -->|Passou| RE2["Reteste Completo do Arquivo sem -g: Nao-Regressao"]
    RE2 -->|Regressao detectada| RB1
    RB1 --> CHECK{"attempt < MAX_HEALING_ATTEMPTS = 2?"}
    CHECK -->|Sim| LOOP
    CHECK -->|Nao| HOLD2["HOLD: Esgotamento de tentativas, last_healed_code = None"]
    RE2 -->|Passou 100%| PRE["Revalidacao estatica pre-commit no Orchestrator"]
    PRE -->|Reprovado| DROP["Candidato descartado: nenhum PR aberto"]
    PRE -->|Aprovado| GOV{"Governanca Final: has_system_bugs == 0?"}
    GOV -->|Sim: PROMOTE| PR1["GitManager cria branch, commit, PR e habilita auto-merge"]
    GOV -->|Nao: Cenário Misto| PR2["PR de reparo criado, mas pipeline permanece vermelha FAIL_PIPELINE"]
```

---

## 2. Leitura de Estado da Página (DOM / Acessibilidade) e Telemetria Playwright

Diferentemente de extensões acopladas em tempo de execução (*browser proxies* que escondem quebras localmente sem corrigir o código-fonte), este framework observa o estado do DOM e da renderização por meio da **telemetria estruturada do Playwright** combinada com os **contratos semânticos do domínio**, executada em [test_runner.py](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/tools/test_runner.py):

1. **Higienização Pré-Execução:** O `PlaywrightTestRunner` remove artefatos JSON obsoletos antes de disparar o comando CLI, evitando leitura contaminada de execuções prévias.
2. **Isolamento Multiplataforma e Escape de Filtros:** Executa `npx playwright test` com `use_shell = (sys.platform == "win32")` (`shell=False` em ambiente POSIX/Linux no CI) e aplica escape automático de metacaracteres RegExp na flag `-g`:
   ```python
   # tools/test_runner.py#L52-L53
   escaped_grep = re.sub(r'([.\+*?^$(){}[\]|])', r'\\\1', test_grep.strip())
   cmd.extend(["-g", escaped_grep])
   ```
   Isso impede falhas silenciosas de filtragem quando títulos de cenários contêm parênteses, colchetes ou códigos normativos (como identificadores `US-*` e `RN-*`).
3. **Extração Recursiva de Falhas (`_extract_failures_from_suites`):** Percorre a árvore JSON de resultados do Playwright e encapsula cada quebra em objetos `TestFailure` dentro de `TestRunResult`, preservando o título do caso de teste, arquivo de origem, *stack trace* e mensagem de erro do motor de busca de elementos no DOM.
4. **Detecção de Sinais de Mutação de DOM e Acessibilidade:** Na inspeção da telemetria, [analyst_agent.py](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/agents/analyst_agent.py#L313-L323) monitora diretamente marcadores de falha na árvore DOM e na árvore de acessibilidade (*Accessibility Tree*) do Playwright, tais como:
   - `"waiting for getbyrole"`
   - `"waiting for locator"`
   - `"waiting for getbytext"`
   - `"waiting for getbyplaceholder"`
   - `"timeouterror: locator"`
   - `"strict mode violation"`
   - `"seletor quebrado"` / `"mutação no dom"` / `"script_defect"`
5. **Guarda contra Execução Vazia (*Zero Tests Executed*):** Caso `total_tests == 0 and not failures` ([test_runner.py](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/tools/test_runner.py#L98)), o executor bloqueia a falsa aprovação da rodada, prevenindo cenários em que um filtro inválido ou sintaxe quebrada resultaria em retorno zero de falhas.

---

## 3. Diagnóstico Frente ao Oráculo e Cálculo de Métricas de Confiança

### 3.1 Separação Ontológica: `SCRIPT_DEFECT` vs. `SYSTEM_BUG`

A decisão central do [AnalystAgent](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/agents/analyst_agent.py) consiste em cruzar a telemetria de erro com a **Verdade Terrestre** carregada via `_load_matrix` e `_get_ground_truth`:
- **Especificação normativa:** 77 itens (`41 RF`, `24 RN`, `12 RT`) e 5 diretivas `ACT_ERROR_*` em [master_requirements.md](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-product/requirements/master_requirements.md);
- **Contratos semânticos de interface:** 44 mapeamentos oficiais de seletores semânticos (Seção 7 de `master_requirements.md`);
- **Semântica formal de estados:** 27 operadores STRIPS e 46 predicados dinâmicos em [operadores_planejador.pl](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-product/planner/operadores_planejador.pl);
- **Rastreabilidade:** 50 referências vinculando os 7 `.spec.ts` em [traceability_matrix.json](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-product/traceability_matrix.json).

Com base nesse cruzamento, toda falha é classificada exclusivamente em uma de duas categorias:
- **`SCRIPT_DEFECT` (`action_required = "HEAL_SCRIPT"`):** A funcionalidade e o estado de negócio permanecem íntegros segundo o Oráculo, mas houve evolução visual, alteração de classe CSS, troca de rótulo secundário ou ambiguidade (`strict mode violation`) que invalidou o localizador do teste ou Page Object.
- **`SYSTEM_BUG` (`action_required = "FAIL_PIPELINE"`):** A aplicação violou uma pré-condição, pós-condição STRIPS ou regra de negócio (ex.: erro HTTP 500, falha de permissão RBAC, erro no cálculo de fatura M+1 ou quebra de redirecionamento de sessão). Conforme [orchestrator.py](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/orchestrator.py#L136-L137), **um `SYSTEM_BUG` jamais pode ser autocurado**, pois adaptar o teste mascararia um defeito real em produção.

### 3.2 Cálculo, *Fallback* Heurístico e Limiar de Confiança (`MIN_HEALING_CONFIDENCE`)

O índice de confiança operacional (`confidence` no intervalo `[0.0, 1.0]`) é computado em **duas camadas complementares**:

1. **Avaliação Semântica pelo Núcleo LLM (`AnalystAgent.run`):** O modelo linguístico emite um objeto JSON contendo `failure_type`, `action_required`, `confidence`, `reasoning` e `target_file` com base na aderência entre o *stack trace* da falha e as regras/contratos fornecidos pelo Oráculo.
2. **Mecanismo de *Fallback* Heurístico Determinístico (`_parse_analysis_response`):** Caso o provedor LLM falhe após esgotar a cascata de modelos ou retorne payload inválido, [analyst_agent.py](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/agents/analyst_agent.py#L313-L334) computa a classificação e a confiança deterministicamente a partir da assinatura de telemetria:
   ```python
   # agents/analyst_agent.py#L325-L334
   if is_locator_timeout:
       failure_type = "SCRIPT_DEFECT"
       action = "HEAL_SCRIPT"
       confidence = 0.92
   else:
       failure_type = "SYSTEM_BUG"
       action = "FAIL_PIPELINE"
       confidence = 0.95
   ```
3. **Bloqueio por Limiar de Confiança ([config.py](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/config.py#L76)):** O valor mínimo aceito para autorizar mutação automática no repositório é **`MIN_HEALING_CONFIDENCE = 0.70`**. No controlador estratégico ([orchestrator.py](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/orchestrator.py#L155-L157)), diagnósticos abaixo desse patamar acionam parada segura:
   ```python
   if confidence < MIN_HEALING_CONFIDENCE:
       print(f"⚠️ Confiança de autocura ({confidence:.2f}) abaixo do limiar mínimo ({MIN_HEALING_CONFIDENCE:.2f}).")
       print("⛔ Autocura suspensa por segurança para revisão manual.")
   ```

---

## 4. Resolução Canônica e Ciclo *Reflexion* de Reparo Semântico

Quando o diagnóstico aprova a intervenção (`SCRIPT_DEFECT` com `confidence >= 0.70`), o framework segue dois princípios de engenharia de testes:

### 4.1 Resolução Canônica do Alvo (`_resolve_canonical_path`)

Implementada em [analyst_agent.py](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/agents/analyst_agent.py#L221), a resolução canônica evita que correções de seletores contaminem os arquivos de especificação `.spec.ts` com código duplicado. Se o erro origina-se de um atributo encapsulado em um *Page Object* (POM), o alvo da autocura é direcionado ao arquivo POM correspondente (como [HomePage.ts](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-test-automation/pages/HomePage.ts)).

**Caso Real Documentado (PR #10 / commit `cb7e7d4`, integrado via `a720e72`):**
- **Antes da autocura (commit `3168a35`):** Seletor estrutural acoplado a classes utilitárias CSS:
  ```typescript
  this.sidebarNavLinks = page.locator('aside nav a span.uppercase');
  ```
- **Candidato gerado e aprovado em [HomePage.ts](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-test-automation/pages/HomePage.ts#L29-L31):** Migração para localizadores semânticos baseados na árvore ARIA (*WAI-ARIA roles*), alinhados à Seção 7 de [master_requirements.md](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-product/requirements/master_requirements.md):
  ```typescript
      // Refatorado para utilizar localizadores semânticos resilientes
      this.sidebarNav = page.getByRole('navigation');
      this.sidebarNavLinks = this.sidebarNav.getByRole('link');
  ```

### 4.2 Laço Iterativo *Reflexion* (`MAX_HEALING_ATTEMPTS = 2`)

Em [orchestrator.py](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/orchestrator.py#L175-L183), o [HealerAgent](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/agents/healer_agent.py) opera sob o padrão cognitivo **Reflexion**:
- Na **Tentativa 1**, recebe o código original do arquivo canônico, a falha Playwright e o contexto do Oráculo, aplicando diretivas de sistema restritivas anti-mutilação.
- Se o `VerifierAgent` rejeitar a proposta (seja por violação estática, falha no reteste cirúrgico ou regressão), o feedback exato da rejeição é injetado em `context_for_healer["previous_attempt_error"] = verifier_feedback`.
- Na **Tentativa 2** (limite máximo configurado por `MAX_HEALING_ATTEMPTS = 2`), o `HealerAgent` refina o reparo utilizando o erro anterior como sinal corretivo explícito. Caso a tentativa 2 também seja rejeitada, `last_healed_code` é explicitamente anulado (`None` na linha 239 de `orchestrator.py`), impedindo a promoção de código inválido.

---

## 5. *Quality Gates*: Barreiras Estáticas, Reteste Empírico e *Rollback*

A contribuição de maior rigor de segurança do motor encontra-se em [verifier_agent.py](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/agents/verifier_agent.py), que blinda a suíte contra o fenômeno conhecido na literatura de LLMs para QA como **mutilação ou gamificação de testes** (*test tampering / reward hacking*, onde um agente faz o teste passar enfraquecendo ou apagando verificações).

### 5.1 As 6 Barreiras Estáticas Anti-Mutilação (`_verify_static_rules`)

Antes mesmo de gastar ciclos de navegador no Playwright, todo candidato produzido pelo `HealerAgent` precisa passar integralmente pelas regras implementadas entre as linhas 155 e 206 de [verifier_agent.py](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/agents/verifier_agent.py):

| Barreira | Regra Verificada em `_verify_static_rules` | Mecanismo Técnico / Expressão Observada | Ameaça Mitigada |
| :---: | :--- | :--- | :--- |
| **1** | Proibição de esperas fixas e código truncado (`L157–L159`) | Bloqueia `"waitForTimeout" in code` e exige `len(code.strip()) >= 50` | *Flakiness* temporal artificial (*sleeps*) ou saída incompleta do LLM que corrompa o arquivo |
| **2** | Preservação integral dos títulos de teste (`L167`) | Compara `_extract_test_titles(original_code)` vs. `_extract_test_titles(code)` via regex `(?:test\|it)(?:\.(?:only\|skip\|fixme))?\s*\(\s*(['"`])(.*?)\1` | Deleção silenciosa ou renomeação de casos de teste que estavam falhando |
| **3** | Conservação quantitativa de asserções (`L178`) | Compara `_count_assertions(original_code)` vs. `_count_assertions(code)` via `\bexpect(?:\.poll)?\s*\(` | Supressão de `expect(...)` para forçar aprovação vazia |
| **4** | Proibição de neutralização por `skip`/`fixme` (`L189`) | Compara contagem de `\b(?:test\|it)\.(?:skip\|fixme)\b` entre original e candidato | Pular testes falhos com `test.skip` / `test.fixme` |
| **5** | Bloqueio de testes comentados (`L195`) | Compara ocorrência de `(?://\|/\*)\s*(?:test\|it)\s*\(` | Comentar blocos `test(...)` ou `it(...)` para evitar execução |
| **6** | Proibição de injeção de *mocks* forjados (`L201`) | Compara contagem de `route\.fulfill\s*\(\s*\{[^}]*?(?:body\|json)` (`re.DOTALL`) | Interceptar rede e forjar respostas JSON para mascarar falhas de servidor ou lógica |

### 5.2 Validação Empírica em Duas Etapas e *Rollback* Atômico (`VerifierAgent.run`)

Aprovado estaticamente, o candidato é gravado temporariamente mantendo uma cópia integral em memória (`backup_code`) e submetido a duas provas empíricas no `PlaywrightTestRunner`:
1. **Reteste Cirúrgico:** Executa exclusivamente o caso de teste alvo via `-g <escaped_grep>`, confirmando que a correção resolveu o ponto de falha.
2. **Reteste Completo de Não-Regressão ([verifier_agent.py](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/agents/verifier_agent.py#L81-L90)):** Executa todo o arquivo `.spec.ts` com `test_grep=None`. Caso `not full_suite_result.passed` ou `full_suite_result.failed_tests > 0`, o agente realiza **rollback atômico imediato** restaurando `target_file.write_text(backup_code, encoding="utf-8")` e rejeita o candidato.

### 5.3 Defesa em Profundidade Pré-Commit ([orchestrator.py](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/orchestrator.py#L375-L383))

Como camada final antes da integração com o `GitManager`, o método de consolidação do orquestrador reexecuta `self.verifier._verify_static_rules(cand["candidate_code"], original_code=orig_code)` sobre todos os candidatos coletados. Qualquer violação residual é interceptada com descarte imediato (*"Nenhum PR será aberto para código mutilado"*).

---

## 6. Matriz de Governança de PRs em Três Níveis

A decisão de entrega contínua combina o resultado do motor de autocura com a invariante estratégica **Opção A** (`pipeline_passed = all_healed and not has_system_bugs` em [orchestrator.py](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/orchestrator.py#L96-L99)) e com o *workflow* [deploy.yml](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-frontend/.github/workflows/deploy.yml):

| Nível de Governança | Condições Exatas de Acionamento | Comportamento do `GitManager` e da *Pipeline* CI/CD | Evidência Empírica Associada |
| :--- | :--- | :--- | :--- |
| **`PROMOTE`** *(Promoção Autônoma)* | `SCRIPT_DEFECT` puro (`has_system_bugs == 0`), `confidence >= 0.70`, aprovado nas 6 regras estáticas + reteste cirúrgico + reteste completo + revalidação pré-commit | `GitManager` cria *branch* dedicada (`get_healing_branch_name`), realiza `commit_file` cirúrgico, abre PR (`push_and_create_pr`) e habilita o *job* `merge-self-healing-pr` e o *deploy* em AWS | Cenário 2 (*UI Drift*) e autocura real em [HomePage.ts](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-app-test-automation/pages/HomePage.ts) via PR #10 (`cb7e7d4` / `a720e72`) e PR #14 (CI *run* `43360198089`) |
| **`HOLD`** *(Retenção / Revisão Humana)* | `confidence < 0.70` **OU** esgotamento de `MAX_HEALING_ATTEMPTS = 2` **OU** cenário misto (`SCRIPT_DEFECT` reparado em paralelo a um `SYSTEM_BUG` pendente) | Nenhuma alteração inválida é comitada (`last_healed_code = None`); em cenário misto, eventuais PRs válidos permanecem isolados e a *pipeline* **falha** (`pipeline_passed = False`), bloqueando `build-and-deploy` | Cenário 3 (*Funcionalidade Mista* — [execution_latest.json](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/logs/execution_latest.json)) e Cenário 1 (*Bug Real*) |
| **`ROLLBACK`** *(Reversão / Veto Absoluto)* | Tentativa de cura sobre `SYSTEM_BUG`, violação de qualquer das 6 barreiras estáticas (`waitForTimeout`, perda de testes, remoção de `expect`, `skip`, comentário ou `route.fulfill`), regressão no arquivo inteiro ou `Zero Tests Executed` | `VerifierAgent` restaura `backup_code` no disco imediatamente; `SelfHealingOrchestrator` aborta o ciclo de reparo (`FAIL_PIPELINE`) ou descarta o candidato no portão pré-commit | Coberto formalmente pelos **22 testes unitários** (`tests/` — incluindo 5 testes dedicados em [test_verifier_guardrails.py](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/tests/test_verifier_guardrails.py)) |
