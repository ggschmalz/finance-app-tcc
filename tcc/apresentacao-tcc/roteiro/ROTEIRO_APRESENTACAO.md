### 1. Análise de Alinhamento: Monografia vs. Apresentação

Os dois documentos apresentam **alta consistência técnica e narrativa**: todos os números-chave, métricas, nomes de agentes, experimentos (*runs* do GitHub Actions) e resultados da verificação formal batem exatamente entre o texto final e os 18 slides.

**Pontos fortes da sua defesa:**

* **Rigor metodológico (DSR na prática):** O incidente real do **PR #14** (em que o LLM tentou apagar 73 linhas sob corrida assíncrona) é o grande trunfo da apresentação, pois prova empiricamente o problema da literatura (*test deletion*) e justifica o endurecimento com as barreiras **B1–B7**.


* **Honestidade científica:** Tanto a monografia quanto os slides delimitam claramente que a redução de **> 97% no MTTR** é uma *estimativa* frente à literatura (30–90 min), e não um experimento com grupo de controle humano.


* **Dupla validação:** Combinar validação empírica em nuvem (GitHub Actions + AWS + Chromium real) com verificação formal (Kripke + CTL) diferencia o trabalho de projetos meramente exploratórios com LLMs.



**Pontos de atenção para a sua fala (onde a banca pode cobrar):**

* **Slide 10 ("5 LLMs / 30 Testes SMA"):** Deixe claro na fala que "5 LLMs" refere-se às **5 famílias de provedores** abstraídas pela `LLMProviderFactory` (Gemini, OpenAI, Claude, Copilot e Ollama), e que os **30 testes internos** validam o núcleo do framework (distintos dos **33 testes E2E** do MonetizAI).


* **Provedores reais vs. determinísticos:** Deixe transparente que o modelo em nuvem (`gemini-3.1-flash-lite`) rodou ponta a ponta nas **3 runs do GitHub Actions** e na **telemetria diagnóstica de U1–U5** (média de 2,18s), enquanto o benchmark **C1–C3** e a síntese de patch em **U1–U5** usaram provedores determinísticos para reprodutibilidade.


* **Limites técnicos explícitos:** Esteja pronto para reconhecer, sem hesitar, os três limites documentados na Seção 6.5: uso de `page.route` (isola frontend, mas não testa persistência real no PostgreSQL), barreira **B7 (ASP)** no nível léxico-estrutural (não AST completo) e validação em um único SUT (MonetizAI).



---

### 2. Roteiro de Apresentação (18 Slides — Meta: 15 a 18 minutos)

| Slide | Tempo | Foco da Fala (O que enfatizar) |
| --- | --- | --- |
| **1. Capa** | 0:30 | Cumprimente a banca (Prof. Breno Holanda, Prof. Dr. Breno Miranda e Prof. Me. David Wilber). Apresente o título e já antecipe a tese: unir IA generativa com rigor simbólico para manter testes E2E sem mascarar bugs. |
| **2. Roteiro** | 0:30 | Passe rapidamente pelos 4 blocos: do problema operacional (*Maintenance Tax* e *Oracle Displacement*) até a arquitetura BDI/Prolog e os resultados em nuvem na AWS. |
| **3. O Tema** | 1:00 | Contextualize a dor: testes consomem 25%–40% do orçamento e **60%–80%** do esforço de automação vira manutenção reativa (*Maintenance Tax*). Explique o paradoxo: interfaces evoluem rápido, mas seletores CSS/XPath estáticos quebram sem haver bug real. |
| **4. O Problema** | 1:30 | Mostre os dois extremos: a automação clássica paralisa o CI/CD (MTTR de 30–90 min), mas a IA generativa irrestrita gera **Oracle Displacement** (~70% de convergência superficial à custa de enfraquecer asserções ou deletar testes). Leia a **Questão de Pesquisa** no rodapé. |
| **5. Justificativa** | 1:00 | Apresente a **Hipótese Central**: a IA generativa cura quebras de UI em tempo real, mas quem decide se pode curar é um Oráculo Simbólico (BDI + STRIPS/Prolog). Destaque os 3 pilares: economia, confiabilidade de negócio e governança auditável (HOLD). |
| **6. Objetivos** | 1:00 | Enuncie o Objetivo Geral e conecte os 5 objetivos específicos em sequência lógica: Triagem (OE1) → Núcleo BDI/CTL (OE2) → Cura em POM (OE3) → Quality Gates B1–B7 (OE4) → Validação no MonetizAI (OE5). |
| **7. Base Científica** | 1:00 | Mostre que cada decisão do framework nasceu da literatura: Oráculo formal (Barr; Molinelli), separação Rewriter/Validator do **ARTEMIS** (elevou acurácia de 41% para 80%), proteção de força de asserção (Lee; Yaraghi) e planejamento BDI/STRIPS (Fikes & Nilsson; Meneguzzi). |
| **8. Posicionamento** | 1:00 | Use a tabela para contrastar as 3 abordagens. Enfatize os diferenciais exclusivos do framework proposto: triagem via oráculo antes de editar código, barreira B7 ($ASP \ge 1,00$), prova formal CTL e governança de PR em 3 níveis. |
| **9. Metodologia DSR** | 1:00 | Explique o ciclo de 6 etapas da *Design Science Research* (Peffers et al.) materializado em **132 commits**. Destaque o quadro inferior: o incidente real do **PR #14** retroalimentou o ciclo DSR e originou as barreiras B1–B7. |
| **10. MonetizAI** | 1:00 | Apresente o ambiente experimental: plataforma financeira real em **7 repositórios** (React 19, Django 6, Terraform AWS), com **33 testes E2E (96 asserções)** em 10 classes POM e **77 regras normativas / 26 US / 27 operadores STRIPS**. Explique as 3 frentes de avaliação. |
| **11. Arquitetura BDI** | 1:30 | Percorra o fluxo da esquerda para a direita: Falha no Playwright → **AnalystAgent** (cruza com BDD+STRIPS; se `SYSTEM_BUG`, veta e bloqueia o deploy) → **HealerAgent** (refatora o Page Object canônico para WAI-ARIA com laço *Reflexion* $\le 2\times$) → **VerifierAgent** (B1–B7 + reteste) → **GitManager** (PROMOTE/HOLD/ROLLBACK). |
| **12. Blindagem e CTL** | 1:30 | Detalhe as 7 barreiras (destaque **B1** zero sleep, **B2/B3** anti-deleção e **B7** força de asserção $ASP \ge 1,00$). Em seguida, destaque a prova formal: **1.004 estados alcançáveis** em Kripke, **6 propriedades CTL** e **0 violações**, mais o reteste duplo com rollback atômico. |
| **13. Painel Executivo** | 1:00 | Pause para consolidar os grandes números: **100% FDA**, **100% TSR**, **100% contenção anti-mutilação**, **55,55s** em CI/CD real, **> 97% redução estimada de MTTR** e **1.004/0** em Kripke/CTL. |
| **14. Runs In Vivo** | 1:30 | Conte a história das 3 execuções reais no GitHub Actions (`gemini-3.1-flash-lite`): **Run 1** (cenário misto: curou 2/2 UI e bloqueou 1 bug real na AWS em 55,55s), **Run 2** (PR #10: refatorou para WAI-ARIA e fez auto-merge) e **Run 3** (PR #14: conteve em HOLD a tentativa de apagar 73 linhas). |
| **15. Suíte Live e U1–U5** | 1:00 | Mostre a generalização em Chromium real: baseline **33/33** (84,75s) e os 5 cenários adversariais inéditos. Destaque **U1** (Reflexion corrigiu veto de B1 na tentativa 2), **U4** (veto de RBAC como `SYSTEM_BUG`) e **U5** (B7 barrou downgrade `toHaveValue` → `toBeTruthy` com $ASP = 0,92$). |
| **16. Impacto no MTTR** | 1:00 | Compare etapa por etapa (manual 30–90+ min vs. autônomo 42,45s–55,55s). Reforce o quadro inferior de **Transparência Científica**: é uma estimativa frente à literatura, com protocolo para grupo de controle humano já definido. |
| **17. Conclusões** | 1:00 | Feche com a mensagem central: *"Autonomia confiável é autonomia delimitada"*. Liste os 4 próximos passos do roadmap (grupo de controle humano, AST TypeScript + *mutation score*, multi-SUT sem `page.route`, e SLMs locais + *least-privilege* contra *prompt injection*). |
| **18. Encerramento** | 0:30 | Agradeça à família, orientador, instituição e banca. Aponte o QR Code do GitHub e passe a palavra para a arguição.

 |

---

### 3. Guia de Revisão Rápida (Para ter na ponta da língua)

#### Números-Chave do Projeto

* **Ecossistema:** 7 repositórios Git, 132 commits (maio–nov/2026).


* **Oráculo Formal:** 77 itens normativos (41 RF, 24 RN, 12 RT), 26 Histórias de Usuário BDD, 27 operadores STRIPS em Prolog (46 predicados dinâmicos) e `traceability_matrix.json`.


* **Suíte E2E (MonetizAI):** 33 testes, 96 asserções (`expect`/`expect.poll`), 10 classes POM, 7 arquivos `.spec.ts` (baseline live: 33/33 em **84,75s**).


* **Parâmetros do Motor BDI:** `MIN_HEALING_CONFIDENCE = 0,70`; `MAX_HEALING_ATTEMPTS = 2`; temperatura do `AnalystAgent = 0,1`; fallback heurístico determinístico (`SCRIPT_DEFECT = 0,92`, `SYSTEM_BUG = 0,95`).


* **Verificação Formal:** 192 estados iniciais → **1.004 estados alcançáveis** e 1.004 transições (profundidade máx. 9), **6 propriedades CTL (P1–P6)**, 0 deadlocks, 0 violações; **30/30** testes internos em **0,138s**.



#### Taxonomia de Falhas (F1–F4)

* **F1 (Alucinação/Mutilação pela IA):** Veto pelas barreiras B1–B7 + rollback atômico.
* **F2 (Quebra Sintática de Localizador):** `SCRIPT_DEFECT` → elegível para autocura canônica em POM.
* **F3 (Divergência / Baixa Confiança < 0,70 ou tentativas esgotadas):** Retenção em **HOLD** (*human-in-the-loop*).
* **F4 (Regressão Funcional Real):** `SYSTEM_BUG` → `FAIL_PIPELINE` (bloqueia deploy sem tocar no teste).



#### As 7 Barreiras Estáticas (`VerifierAgent`)

* **B1:** Bloqueia `waitForTimeout` e código truncado (`len < 50`).
* **B2:** Conserva exatamente os títulos de blocos `test()`/`it()`.
* **B3:** Mantém a contagem mínima de chamadas `expect()`/`expect.poll()`.
* **B4:** Proíbe `test.skip` e `test.fixme`.
* **B5:** Bloqueia testes comentados (`//` ou `/*`).
* **B6:** Garante integridade de mocks em `route.fulfill` (`body`/`json`).
* **B7 (ASP):** Pondera matchers em 3 níveis (peso 3: `toHaveText`, `toHaveValue`, `toBe`, `toEqual`; peso 2: `toBeVisible`, `toMatch`; peso 1: `toBeTruthy`, `toBeDefined`), exigindo $ASP = S_{\text{curado}} / S_{\text{original}} \ge 1,00$, sem perda de `.not` nem wildcards vazios.



#### As 6 Propriedades Formais CTL (Kripke)

* **P1:** `PROMOTE` só ocorre se tudo foi curado e não há `SYSTEM_BUG`.
* **P2:** Nenhum erro classificado como `SYSTEM_BUG` é curado.
* **P3:** Nenhum patch rejeitado pelo verificador chega a `PROMOTE`.
* **P4:** Baixa confiança (< 0,70) nunca é curada automaticamente.
* **P5:** Terminação garantida (`AF terminal`).
* **P6:** Limite estrito de no máximo 2 tentativas (`attempts <= 2`).



---

### 4. Possíveis Perguntas da Banca (e Como Responder)

1. **"Você não está trocando o *Maintenance Tax* dos testes pelo *Maintenance Tax* de manter 77 regras e 27 operadores STRIPS em Prolog?"**
* *Como responder:* Excelente ponto. O oráculo formal evolui apenas quando há mudança real de **regra de negócio** (o que já exige atualização de especificação/BDD no ciclo ágil), enquanto quebras de seletores ocorrem em refatorações visuais, CSS e acessibilidade muito mais frequentes. Além disso, a matriz de rastreabilidade pode ser gerada/atualizada de forma semi-automática a partir das Histórias de Usuário já mantidas pelo time de produto.


2. **"Por que usar `page.route` para mockar o backend nos testes E2E? Isso não reduz o realismo do teste?"**
* *Como responder:* Essa é uma delimitação explícita na Seção 4.2 e nas Ameaças à Validade. O uso de `page.route` foi uma decisão deliberada para eliminar *flakiness* de rede/latência externa no CI/CD e isolar com precisão mutações de UI e contratos de estado no frontend. A execução contra banco PostgreSQL real sem interceptação está mapeada no roadmap (Trabalho Futuro #3).




3. **"Como você afirma uma redução > 97% no MTTR se não cronometrou humanos fazendo o mesmo reparo?"**
* *Como responder:* A monografia e o slide 16 deixam claro que esse valor é uma **estimativa operacional** baseada na faixa de referência da literatura (30 a 90 minutos por incidente, segundo Alégroth et al., 2016) comparada aos 42,45s–55,55s observados no GitHub Actions. A aferição estatística pareada com grupo de controle humano (seguindo Wohlin et al., 2012) é o item #1 dos trabalhos futuros.




4. **"A barreira B7 (ASP) garante 100% que o LLM não vai burlar uma asserção?"**
* *Como responder:* Não 100% em sentido semântico universal, e isso está registrado na Seção 5.2 e na Validade de Construto. A B7 atua no nível léxico-estrutural (impedindo trocas diretas como `toHaveValue` → `toBeTruthy`, como provado no cenário U5 com $ASP = 0,92$). Por isso ela não opera sozinha: é combinada com reteste integral do arquivo, rollback atômico e revisão humana (`HOLD`). A evolução para análise de fluxo de dados em AST TypeScript e *mutation score* é o item #2 do roadmap.




5. **"E se uma página web tiver um texto malicioso no DOM tentando fazer *prompt injection* no agente?"**
* *Como responder:* Na Seção 5.4, distinguimos a segurança do *patch* (B1–B7) da segurança operacional do agente em tempo de execução (citando *Progent* e *OpenAgentSafety*). Hoje o `GitManager` já restringe o *staging* cirurgicamente ao arquivo de teste, mas não há ainda um kernel formal de controle dinâmico de privilégios (*least-privilege tool-use*) contra *prompt injection* indireto — essa é a quarta frente do nosso roadmap.





Se quiser, podemos agora simular uma rodada rápida de arguição da banca (eu faço as perguntas como examinador e avalio suas respostas) ou ajustar o texto de fala de algum slide específico que você ache mais denso.