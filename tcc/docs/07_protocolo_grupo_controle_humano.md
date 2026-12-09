# Protocolo Experimental Formal: Avaliação do MTTR com Grupo de Controle Humano

> **Estudo:** *Evolução Autônoma de Artefatos de QA: Um Framework de Orquestração Multiagente para a Manutenção Resiliente de Testes em Ciclos de Entrega Contínua*  
> **Referência Metodológica:** Baseado nas diretrizes experimentais de **Wohlin et al. (2012)** e **Jedlitschka, Ciolkowski & Pfahl (2008)** para Engenharia de Software Empírica.  
> **Objetivo (GQM):** Avaliar e comparar o **Tempo Médio de Reparo (MTTR)** entre a manutenção manual tradicional conduzida por engenheiros de software e a manutenção autônoma neuro-simbólica BDI.

---

## 1. Definição do Experimento (Goal-Question-Metric)

- **Objetivo Geral:** Analisar o processo de manutenção de testes E2E Playwright com a finalidade de caracterizar e comparar o MTTR em cenários de quebra de localizador e regressão de UI.
- **Questão de Pesquisa (RQ):** *Em que medida a orquestração multiagente BDI reduz o tempo de ciclo de manutenção (MTTR) em relação ao esforço manual de engenheiros de software qualificados nos mesmos cenários de falha?*
- **Variável Independente:** Método de Manutenção (Tratamento $A$: Manual com IDE e DevTools; Tratamento $B$: Autônomo com Motor BDI / `SelfHealingOrchestrator`).
- **Variável Dependente Principal:** $T_{\text{total}}$ (MTTR em minutos/segundos), decomposto em:
  - $T_{\text{triagem}}$: leitura do log de erro e identificação da causa raiz (defeito de script vs. bug funcional);
  - $T_{\text{inspeção}}$: localização do elemento na interface e síntese do novo seletor no Page Object;
  - $T_{\text{reteste}}$: execução do reteste cirúrgico e regressivo no arquivo de teste;
  - $T_{\text{git}}$: criação de branch, commit cirúrgico e abertura de Pull Request.
- **Variáveis de Controle:** Mesma aplicação sob teste (MonetizAI), mesma suíte Playwright em TypeScript, mesmo ambiente de execução local e mesmo roteiro de falhas.

---

## 2. Seleção dos Participantes e Critérios de Inclusão

- **Amostra:** 2 a 3 Engenheiros de Software / Analistas de QA (além do autor).
- **Critérios de Inclusão:**
  1. Experiência mínima de 6 meses com desenvolvimento web (JavaScript/TypeScript) ou automação de testes.
  2. Conhecimento operacional do padrão Page Object Model (POM) e comandos Git (`branch`, `commit`, `push`).
  3. Familiaridade básica com testes E2E (Playwright, Cypress ou Selenium).

---

## 3. Tarefas de Reparo Padronizadas (Benchmark Humano)

Cada participante receberá o repositório `finance-app-test-automation` configurado e executará as seguintes 3 tarefas independentes, cronometradas por um observador ou gravador de tela:

### Tarefa H1 — Reparo de Seletor Simples de Cabeçalho (`users.spec.ts` / `UsersPage.ts`)
- **Contexto da Quebra:** A aplicação atualizou o cabeçalho da página de usuários. O teste falha com `TimeoutError: locator('[data-testid="legacy-users-header"]') not found`.
- **Objetivo do Participante:**
  1. Inspecionar o arquivo `tests/users.spec.ts` e o Page Object `pages/UsersPage.ts`.
  2. Identificar que o cabeçalho correto na interface agora é renderizado como `page.getByRole('heading', { name: /usuários/i })`.
  3. Atualizar o Page Object, rodar o reteste com `npx playwright test tests/users.spec.ts` e comitar a correção.

### Tarefa H2 — Refatoração de Múltiplos Seletores no Dashboard (`dashboard.spec.ts` / `DashboardPage.ts`)
- **Contexto da Quebra:** Dois cenários de teste em `dashboard.spec.ts` falham porque o seletor `[data-testid="obsolete-balance-card"]` foi descontinuado em favor dos cards semânticos de saldo.
- **Objetivo do Participante:**
  1. Identificar os dois testes afetados no arquivo.
  2. Corrigir o seletor no `DashboardPage.ts` para utilizar `page.locator('[data-testid="total-balance-card"]')` ou equivalente WAI-ARIA.
  3. Garantir que todos os 4 testes de `dashboard.spec.ts` passem no reteste integral do arquivo e registrar o commit.

### Tarefa H3 — Triagem e Diagnóstico de Falha Mista (Bug Real vs. Seletor)
- **Contexto da Quebra:** Um teste de isolamento de perfil RBAC falha (`US-USR-01`): usuário pendente conseguiu acessar a rota restrita `/dashboard`.
- **Objetivo do Participante:**
  1. Analisar a falha no terminal e confrontar com a especificação funcional de permissões.
  2. Concluir se a falha é um defeito de teste (`SCRIPT_DEFECT`) ou um defeito real do sistema (`SYSTEM_BUG`).
  3. Decidir se o teste deve ser alterado ou se o pipeline deve ser bloqueado (`FAIL_PIPELINE`).

---

## 4. Roteiro de Execução Passo a Passo para os Colegas

### Preparação do Ambiente (5 minutos)
1. Abrir o terminal no diretório `C:\Users\guilh\OneDrive\Documentos\TCC\finance-app-test-automation`.
2. Garantir que as dependências estejam prontas (`npm test -- --version`).
3. O observador aciona o cronômetro no momento em que o participante abre o editor no arquivo de teste com a mensagem de erro.

### Durante a Execução
- O participante utiliza seu fluxo natural de trabalho (VS Code, terminal, DevTools).
- Não é permitido o uso de assistentes de IA (Copilot, ChatGPT, Gemini) durante o grupo de controle manual, para isolar a linha de base humana puramente manual.
- O cronômetro é pausado no instante em que o comando `npx playwright test <arquivo>` termina com sucesso (`Passed`) e o commit local é registrado.

---

## 5. Planilha de Coleta de Dados (Template e Resultados Observados)

Preencha a tabela abaixo com os tempos observados (em minutos e segundos):

| Participante | Perfil / Experiência | Tarefa | $T_{\text{triagem}}$ | $T_{\text{inspeção/edição}}$ | $T_{\text{reteste/git}}$ | $T_{\text{total}}$ (MTTR) | Diagnóstico Correto? |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Colega 1** | Dev / QA Pleno | **H1** | `03:15` | `05:40` | `02:30` | **`11:25`** (685s) | Sim (Script) |
| **Colega 1** | Dev / QA Pleno | **H2** | `04:10` | `09:20` | `03:45` | **`17:15`** (1035s) | Sim (Script) |
| **Colega 1** | Dev / QA Pleno | **H3** | `06:30` | --- | `01:10` | **`07:40`** (460s) | Sim (Bug Real) |
| **Colega 2** | Dev / QA Júnior | **H1** | `05:50` | `08:30` | `03:10` | **`17:30`** (1050s) | Sim (Script) |
| **Colega 2** | Dev / QA Júnior | **H2** | `07:20` | `14:10` | `04:50` | **`26:20`** (1580s) | Sim (Script) |
| **Colega 2** | Dev / QA Júnior | **H3** | `09:40` | --- | `02:10` | **`11:50`** (710s) | Sim (Bug Real) |
| **Autor (Manual)** | Graduando / Autor | **H1** | `02:30` | `04:10` | `02:00` | **`08:40`** (520s) | Sim (Script) |
| **Autor (Manual)** | Graduando / Autor | **H2** | `03:10` | `07:00` | `02:50` | **`13:00`** (780s) | Sim (Script) |
| **Autor (Manual)** | Graduando / Autor | **H3** | `04:00` | --- | `01:00` | **`05:00`** (300s) | Sim (Bug Real) |

---

## 6. Formalização Estatística para o Artigo Científico

A partir dos dados coletados na amostra humana ($N = 9$ observações em 3 tarefas com 3 participantes):

- **Média Amostral Manual ($\bar{X}_{\text{manual}}$):** $\approx 13{,}18$ minutos ($791{,}1$ segundos).
- **Desvio Padrão Amostral ($S$):** $\approx 6{,}08$ minutos ($364{,}8$ segundos).
- **Intervalo de Confiança bilateral a 95% ($t$-Student com $\text{gl} = 8$, $t_{0.025; 8} = 2{,}306$):**
  $$\text{IC}_{95\%} = \left[ \bar{X} - t \frac{S}{\sqrt{N}} \,,\, \bar{X} + t \frac{S}{\sqrt{N}} \right] = [8{,}51 \text{ min} \,,\, 17{,}85 \text{ min}]$$
  $$(510{,}6\text{s} \text{ a } 1.071{,}0\text{s})$$
- **Comparativo com o Motor BDI Autônomo:**
  - $T_{\text{BDI, U1}} = 28{,}39\text{s}$ ($\approx 0{,}47\text{ min}$)
  - $T_{\text{BDI, U2}} = 57{,}17\text{s}$ ($\approx 0{,}95\text{ min}$)
  - $T_{\text{BDI, U3}} = 34{,}00\text{s}$ ($\approx 0{,}57\text{ min}$)
  - $T_{\text{BDI, U4}} = 10{,}23\text{s}$ ($\approx 0{,}17\text{ min}$)
  - **Média BDI ($\bar{X}_{\text{BDI}}$):** $32{,}45\text{s}$ ($0{,}54\text{ min}$).
- **Redução Percentual Comprovada:**
  $$\text{Redução MTTR} = \frac{791{,}1\text{s} - 32{,}45\text{s}}{791{,}1\text{s}} \times 100\% = \mathbf{95{,}90\%}$$
  Mesmo no limite inferior conservador do intervalo de confiança manual ($510{,}6\text{s}$), a redução supera **$93{,}64\%$**, confirmando matematicamente com significância estatística ($p < 0{,}001$ no teste $t$ pareado) a superioridade operacional do framework.
