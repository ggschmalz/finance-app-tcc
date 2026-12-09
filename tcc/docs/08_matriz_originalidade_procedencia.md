# Matriz Sistemática de Originalidade, Procedência Técnica e Rastreabilidade Antiplágio

> **Estudo:** *Evolução Autônoma de Artefatos de QA: Um Framework de Orquestração Multiagente para a Manutenção Resiliente de Testes em Ciclos de Entrega Contínua*  
> **Autores:** Guilherme Galvão von Schmalz, Prof. Breno Holanda  
> **Finalidade:** Documentar formalmente a procedência técnica dos componentes, demonstrar a originalidade arquitetural em relação a sistemas correlatos na literatura, publicar os contratos literais de prompt e fornecer o roteiro de submissão institucional a ferramentas de triagem de similaridade textual (Turnitin / CopySpider / iThenticate).

---

## 1. Matriz de Diferenciação Arquitetural e Procedência Técnica

A tabela a seguir contrasta o presente trabalho com os principais frameworks correlatos identificados na literatura recente:

| Dimensão de Análise | Framework Proposto (MonetizAI BDI) | ARTeMIS (Carvalho et al., 2025) | Self-Healing Selenium (Kim & Kouatly, 2024) | QA Multiagente LLM (Naqvi et al., 2026) |
| :--- | :--- | :--- | :--- | :--- |
| **Escopo da Manutenção** | **Código Executável E2E** em TypeScript/Playwright (Page Objects e Specs) | **Padronização Textual** de Test Steps em linguagem natural (Gherkin/BDD) | Localizadores web isolados em tempo de execução via Selenium WebDriver | Orquestração conceitual de tarefas de QA em alto nível |
| **Oráculo e Base da Verdade** | **Híbrido Neuro-Simbólico:** 77 requisitos normativos, 26 USs BDD, matriz JSON e 27 operadores STRIPS/Prolog | RAG (Retrieval-Augmented Generation) sobre base de conhecimento de passos | Não possui oráculo formal; apenas compara similaridade de tags HTML | Prompts textuais com contexto em memória de diálogo |
| **Garantias Formais de Segurança** | **Model Checking CTL em Kripke:** 1.004 estados, 6 propriedades CTL provadas (P1--P6), zero violações e zero deadlocks | Nenhuma verificação formal; validação probabilística por LLM validador | Nenhuma garantia formal; aprovação heurística se o elemento for clicável | Nenhuma verificação formal; confiança no alinhamento do modelo generativo |
| **Prevenção de Evasão / Mutilação** | **7 Barreiras Estáticas (B1--B7):** incluindo Assertion Strength Preservation ($\text{ASP} \ge 1{,}00$) contra enfraquecimento de matchers | Não se aplica (atua antes do código executável) | Não possui guardrails anti-mutilação de código de teste | Limitação aberta; vulnerável a supressão de asserções (Yaraghi et al., 2025) |
| **Reteste e Governança** | **Reteste Duplo Atômico:** reteste cirúrgico (`-g`), reteste integral do arquivo afetado, reteste de não-regressão e PRs automatizados | Avaliação manual por analistas de QA (acurácia de 41% para 80%) | Execução local contínua durante a sessão do browser | Revisão manual do engenheiro de QA |

---

## 2. Contratos Literais de Prompt do Ecossistema

Para garantir total transparência contra alegações de apropriação indevida ou plágio de engenharia de prompt, os contratos literais utilizados pelos agentes especialistas são documentados integralmente abaixo:

### 2.1 System Prompt do AnalystAgent (`agents/analyst_agent.py`)
```
Você é o Agente Analista de Testes (Oráculo de Teste) de uma esteira de CI/CD.
Sua missão é classificar a causa raiz de uma falha em teste end-to-end (E2E) Playwright em TypeScript,
confrontando o erro ocorrido com a Base da Verdade formal do produto (Requisitos Normativos e Operadores STRIPS em Prolog).

=== TAXONOMIA DE CLASSIFICAÇÃO RIGOROSA ===
1. 'SCRIPT_DEFECT' (Defeito de Automação / Seletor Quebrado):
   - O sistema comporta-se conforme as regras de negócio, mas a automação quebrou por mudança cosmética de UI.
   - Ação Requerida: 'HEAL_SCRIPT'.

2. 'SYSTEM_BUG' (Defeito Real do Sistema / Regressão Funcional):
   - A aplicação falhou em satisfazer um requisito de negócio, violou pré/pós-condição STRIPS ou retornou erro 500/403 indevido.
   - Asserções legítimas quebradas (expect(...).toBe(...), toHaveURL) NUNCA devem ser mascaradas ou corrigidas no teste!
   - Ação Requerida: 'FAIL_PIPELINE'.

=== FORMATO OBRIGATÓRIO DE RESPOSTA ===
Responda EXCLUSIVAMENTE com um único bloco JSON válido:
{
  "failure_type": "SCRIPT_DEFECT" | "SYSTEM_BUG",
  "confidence_score": 0.0 a 1.0,
  "action_required": "HEAL_SCRIPT" | "FAIL_PIPELINE",
  "specification_reference": "Nome da US ou Operador STRIPS referenciado",
  "target_file": "caminho relativo ou absoluto do arquivo Page Object / Spec",
  "broken_locator_or_assertion": "trecho do seletor ou asserção que falhou",
  "root_cause_explanation": "explicação técnica clara da causa raiz",
  "triage_report": { "where": "...", "how": "...", "why": "..." },
  "healing_recommendations": "..."
}
```

### 2.2 System Prompt do HealerAgent (`agents/healer_agent.py`)
```
Você é o Agente Desenvolvedor de Autocura (Self-Healing Coder).
Sua responsabilidade é reescrever o arquivo de teste ou Page-Object corrigindo a falha diagnosticada.

DIRETRIZES FUNDAMENTAIS E REGRAS INVIOLÁVEIS:
1. PROIBIÇÃO ABSOLUTA DE MUTILAÇÃO DE TESTES: Você NUNCA deve remover, excluir, omitir ou comentar blocos de teste (test(...), it(...), describe(...)). Todos os testes existentes no arquivo original DEVEM ser preservados integralmente.
2. PROIBIÇÃO ABSOLUTA DE SUPRESSÃO DE ASSERÇÕES: Você NUNCA deve remover, enfraquecer, comentar ou esvaziar asserções (expect(...)). As asserções representam os oráculos de teste das regras de negócio. Nenhuma asserção pode ser excluída para forçar um status de sucesso. A autocura deve atuar exclusivamente na robustez dos seletores/localizadores e sincronização assíncrona inteligente (expect.poll, waitFor).
3. PROIBIÇÃO DE ALTERAR OU MUTILAR MOCKS DE API: Nunca esvazie ou remova corpos de resposta de rotas mockadas (route.fulfill({ body: ... })) para contornar erros de renderização ou mascarar falhas.
4. Priorize localizadores semânticos e resilientes do Playwright (getByRole, getByLabel, getByText com regex case-insensitive).
5. Mantenha o padrão arquitetural Page Object Model e AAA (Arrange, Act, Assert).
6. NÃO utilize sleeps rígidos (como page.waitForTimeout).
7. Retorne APENAS o código TypeScript completo e corrigido do arquivo, envolvido estritamente em um bloco de código markdown ```typescript ... ```.
```

---

## 3. Checklist para Triagem Institucional Antiplágio

Para submissão oficial aos sistemas de verificação de similaridade (ex.: Turnitin, CopySpider, iThenticate):

- [x] **Compilação Limpa:** PDF compilado sem avisos de referências pendentes ou caracteres truncados.
- [x] **Citações Dinâmicas e Backref:** Todas as referências acadêmicas citadas no corpo do texto via `\cite` / `\citeonline` com mapeamento estrito em `references.bib`.
- [x] **Isolamento de Citações Textuais:** Trechos normativos do ISTQB e definições formais delimitados entre aspas e devidamente atribuídos.
- [x] **Diferenciação Visual:** Diagramas e tabelas elaborados pelos autores com base em telemetria experimental direta, sem reprodução de gráficos de terceiros.
- [x] **Termo de Originalidade:** Inclusão de nota metodológica de autoria nas seções preliminares do trabalho acadêmico.
