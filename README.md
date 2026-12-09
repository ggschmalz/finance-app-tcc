# 🎓 Evolução Autônoma de Artefatos de QA: Framework Multiagente BDI para Manutenção Resiliente de Testes em CI/CD

> **Repositório Acadêmico Oficial — Trabalho de Conclusão de Curso (TCC) e Artigos Científicos**  
> *Autonomous Evolution of QA Artifacts: A BDI Multi-Agent Orchestration Framework for Resilient Test Maintenance in Continuous Delivery Cycles*

[![Validate LaTeX](https://github.com/ggschmalz/finance-app-tcc/actions/workflows/validate-latex.yml/badge.svg)](https://github.com/ggschmalz/finance-app-tcc/actions/workflows/validate-latex.yml)
[![LaTeX](https://img.shields.io/badge/LaTeX-abnTeX2%20%7C%20SBC%20RICA-008080.svg)](https://www.abntex.net.br/)
[![Methodology](https://img.shields.io/badge/Metodologia-Design%20Science%20Research-blue.svg)](./tcc/docs/02_metodologia_aplicada.md)
[![License](https://img.shields.io/badge/Artigo%20RICA-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/deed.pt_BR)

---

## 📋 Identificação Acadêmica

| Campo | Descrição |
| :--- | :--- |
| **Título** | Evolução Autônoma de Artefatos de QA: Um Framework de Orquestração Multiagente para a Manutenção Resiliente de Testes em Ciclos de Entrega Contínua |
| **Autor** | Guilherme Galvão von Schmalz |
| **Orientador** | Prof. Breno Holanda |
| **Instituição** | Centro Universitário Maurício de Nassau (UNINASSAU) |
| **Curso** | Graduação em Engenharia da Computação |
| **Local / Ano** | Recife — PE, 2026 |
| **Palavras-chave** | Autocura de Testes · Sistemas Multiagente · Arquitetura BDI · Integração Contínua · Oráculo de Teste |

---

## 📌 Visão Geral da Pesquisa

A aceleração das entregas em esteiras de **Integração e Entrega Contínua (CI/CD)** intensificou a fragilidade de suítes automatizadas *end-to-end* (E2E), elevando o custo operacional de manutenção para equipes de Garantia da Qualidade (QA). Embora Grandes Modelos de Linguagem (LLMs) permitam automatizar o reparo de testes quebrados (*self-healing*), o uso de modelos generativos sem ancoragem formal introduz riscos severos de **deslocamento do oráculo** (*oracle displacement*), enfraquecimento de asserções e mascaramento silencioso de regressões reais do sistema.

Conduzida sob a metodologia ***Design Science Research* (DSR)**, esta pesquisa projeta, implementa e avalia formal e empiricamente uma arquitetura multiagente **neuro-simbólica**, fundamentada no modelo cognitivo ***Belief–Desire–Intention* (BDI)** acoplado ao planejamento simbólico **STRIPS/Prolog**, para manutenção autônoma e auditável de testes E2E em pipelines de entrega contínua.

Este repositório centraliza todos os **manuscritos acadêmicos em LaTeX**, **PDFs compilados** e **documentos técnicos de rastreabilidade metodológica e experimental** da pesquisa.

---

## 📄 Manuscritos e Artefatos Principais

| Artefato | Padrão / Classe Editorial | Código-Fonte LaTeX | Bibliografia | PDF Compilado |
| :--- | :--- | :--- | :--- | :--- |
| **Monografia Completa (TCC)** | ABNT NBR 14724 (`abntex2`) | [`tcc/main.tex`](./tcc/main.tex) | [`tcc/references.bib`](./tcc/references.bib) | [`tcc/.texbuild/main.pdf`](./tcc/.texbuild/main.pdf) |
| **Artigo Científico (ABNT)** | ABNT NBR 6022 (`abntex2`, duplo-cega) | [`artigo/artigo_cientifico.tex`](./artigo/artigo_cientifico.tex) | [`artigo/references.bib`](./artigo/references.bib) | [`artigo/.texbuild/artigo_cientifico.pdf`](./artigo/.texbuild/artigo_cientifico.pdf) |
| **Artigo Científico (RICA / UNIVASF)** | SBC OpenLib / RICA (`sbcreviews-2025`, duplo-cega) | [`artigo_univasf/artigo_cientifico.tex`](./artigo_univasf/artigo_cientifico.tex) | [`artigo_univasf/references.bib`](./artigo_univasf/references.bib) | [`artigo_univasf/artigo_cientifico.pdf`](./artigo_univasf/artigo_cientifico.pdf) |

> **Nota:** Versões auxiliares em Markdown dos artigos também estão disponíveis em [`artigo/artigo_cientifico.md`](./artigo/artigo_cientifico.md) e [`artigo_univasf/artigo_cientifico.md`](./artigo_univasf/artigo_cientifico.md).

---

## 📚 Documentação Técnica e Científica de Apoio (`tcc/docs/`)

Os dossiês de extração técnica, verificação formal, métricas experimentais e governança científica encontram-se em [`tcc/docs/`](./tcc/docs/):

| Documento | Conteúdo Principal |
| :--- | :--- |
| [`01_metricas_atingidas.md`](./tcc/docs/01_metricas_atingidas.md) | Consolidação das métricas empíricas, baterias *in vitro*, *in vivo* em CI/CD e cenários adversariais. |
| [`02_metodologia_aplicada.md`](./tcc/docs/02_metodologia_aplicada.md) | Enquadramento metodológico em *Design Science Research* (DSR), questões de pesquisa e ciclos avaliativos. |
| [`03_detalhamento_do_projeto.md`](./tcc/docs/03_detalhamento_do_projeto.md) | Detalhamento técnico do ecossistema experimental e rastreabilidade evolutiva entre repositórios. |
| [`04_arquitetura_do_projeto.md`](./tcc/docs/04_arquitetura_do_projeto.md) | Modelagem multiagente BDI, integração simbólica STRIPS/Prolog e verificação formal em estrutura de Kripke (CTL). |
| [`05_detalhamento_motor_autocura.md`](./tcc/docs/05_detalhamento_motor_autocura.md) | Funcionamento do motor de *self-healing*, 7 barreiras estáticas anti-mutilação (`ASP`), *rollback* atômico e *quality gates*. |
| [`06_esboco_secoes_tcc.md`](./tcc/docs/06_esboco_secoes_tcc.md) | Planejamento estrutural e organização capitular da monografia. |
| [`07_protocolo_grupo_controle_humano.md`](./tcc/docs/07_protocolo_grupo_controle_humano.md) | Protocolo experimental formal para aferição cronometrada de MTTR com grupo de controle humano em trabalhos futuros. |
| [`08_matriz_originalidade_procedencia.md`](./tcc/docs/08_matriz_originalidade_procedencia.md) | Matriz sistemática de originalidade, procedência técnica dos dados e rastreabilidade antiplágio. |

---

## 📁 Estrutura de Diretórios

```text
finance-app-tcc/
├── .github/
│   ├── dependabot.yml                        # Atualização semanal automatizada de GitHub Actions
│   └── workflows/
│       └── validate-latex.yml                # Pipeline CI de validação estrutural LaTeX e BibTeX
├── tcc/                                      # Monografia completa de Graduação (ABNT / UNINASSAU)
│   ├── .texbuild/
│   │   └── main.pdf                          # PDF compilado da monografia
│   ├── docs/                                 # Documentos base de extração técnica, DSR e métricas (01 a 08)
│   ├── images/                               # Figuras experimentais (ACC.png, VALOR-K.png) e logos institucionais
│   ├── main.tex                              # Código-fonte LaTeX principal do TCC
│   └── references.bib                        # Referências bibliográficas da monografia
├── artigo/                                   # Artigo científico no formato ABNT NBR 6022 (abnTeX2)
│   ├── .texbuild/
│   │   └── artigo_cientifico.pdf             # PDF compilado do artigo (padrão ABNT)
│   ├── artigo_cientifico.md                  # Versão textual estruturada em Markdown
│   ├── artigo_cientifico.tex                 # Código-fonte LaTeX do artigo ABNT
│   └── references.bib                        # Base bibliográfica do artigo ABNT
├── artigo_univasf/                           # Artigo formatado para o periódico RICA / UNIVASF (SBC)
│   ├── .texbuild/
│   │   └── artigo_cientifico.pdf             # Build LaTeX do artigo RICA
│   ├── aas_macros.sty                        # Macros auxiliares do template editorial
│   ├── apalike-sol.bst                       # Estilo bibliográfico SBC OpenLib
│   ├── artigo_cientifico.md                  # Versão textual em Markdown
│   ├── artigo_cientifico.pdf                 # PDF final para submissão duplo-cega
│   ├── artigo_cientifico.tex                 # Código-fonte LaTeX no template sbcreviews-2025
│   ├── references.bib                        # Base bibliográfica do artigo RICA
│   ├── sbcreviews-2025.cls                   # Classe LaTeX oficial SBC Reviews / RICA
│   └── sectsty.sty                           # Pacote auxiliar de estilização de seções
└── README.md                                 # Documentação geral deste repositório
```

---

## 🗂️ Organização Capitular da Monografia (`tcc/main.tex`)

1. **Capítulo 1 — Introdução:** Contextualização da fragilidade de testes E2E em CI/CD, problematização do oráculo em autocura assistida por LLMs e justificativa da pesquisa.
2. **Capítulo 2 — Referencial Teórico:** Automação E2E com Playwright, Problema do Oráculo de Teste, Sistemas Multiagente cognitivos (BDI), planejamento clássico STRIPS/Prolog e autocura neuro-simbólica.
3. **Capítulo 3 — Objetivos Gerais e Específicos:** Delimitação formal das metas arquiteturais, simbólicas e empíricas do artefato.
4. **Capítulo 4 — Metodologia:** Aplicação rigorosa da *Design Science Research* (DSR), definição de métricas, protocolo experimental e ameaças à validade.
5. **Capítulo 5 — Arquitetura Multiagente e o Motor de Autocura:** Especificação dos quatro controladores (`Orchestrator`, `AnalystAgent`, `HealerAgent`, `VerifierAgent`), ancoragem na base normativa, 7 barreiras estáticas (incluindo *Assertion Strength Preservation* — `ASP`) e verificação formal em modelo de Kripke.
6. **Capítulo 6 — Resultados e Discussões da Pesquisa:** Avaliação empírica em múltiplos regimes experimentais, telemetria em nuvem, contenção adversarial e análise comparativa de MTTR.
7. **Capítulo 7 — Considerações Finais:** Síntese das contribuições científicas, limitações conhecidas e agenda de trabalhos futuros.

---

## 📊 Síntese dos Resultados da Pesquisa

- **Ancoragem Simbólica e Normativa:** 77 itens normativos, 26 Histórias de Usuário em BDD, matriz de rastreabilidade JSON em tempo $O(1)$ e 27 operadores STRIPS formalizados em Prolog.
- **Verificação Formal (Model Checking):** Modelo de Kripke com **1.004 estados alcançáveis**, **6 propriedades temporais CTL** verificadas exaustivamente e **0 violações**.
- **Governança Anti-Mutilação:** **7 barreiras estáticas** (incluindo *Assertion Strength Preservation* — `ASP`) combinadas com reteste empírico obrigatório e *rollback* Git atômico.
- **Avaliação Empírica Multi-Regime:**
  - Suíte completa do Sistema Sob Teste com **33 testes E2E** validados integralmente em **84,75s** e **30 testes internos** do motor;
  - *Benchmark* controlado (4 eventos), **3 execuções reais em CI/CD** com inferência em nuvem e **5 cenários adversariais inéditos multi-módulo** em *sandbox* Chromium real (telemetria diagnóstica em nuvem com média de **2,18s**);
  - **100,0%** de Precisão de Diagnóstico de Falhas (`SCRIPT_DEFECT` vs. `SYSTEM_BUG`);
  - **100,0%** de Taxa de Sucesso de Autocura em defeitos genuínos de *script*;
  - **100,0%** de bloqueio estático pós-endurecimento contra tentativas adversariais de enfraquecimento de oráculo;
  - Recuperação ponta a ponta no cenário misto *in vivo* concluída em **55,55s** (redução estimada **> 97%** no MTTR em relação às faixas de referência da literatura de 30 a 90 minutos).

---

## 🌐 Ecossistema de Repositórios da Pesquisa

O artefato experimental validado neste TCC é composto por um ecossistema modular distribuído em **7 repositórios no GitHub**:

```mermaid
flowchart LR
    TCC["🎓 finance-app-tcc (Monografia e Artigos)"] -.->|Documenta e Avalia| FW["🤖 finance-self-healing-framework (Motor Multiagente BDI)"]
    PRD["📦 finance-app-product (Oráculo BDD + STRIPS/Prolog)"] -->|Ancoragem Semântica| FW
    E2E["🧪 finance-app-test-automation (Suíte Playwright E2E)"] <-->|Diagnóstico e Patch| FW
    FE["💻 finance-app-frontend (Web App + CI Quality Gate)"] -->|Aciona Pipeline| FW
    FE --> BE["⚙️ finance-app-backend (API REST Python)"]
    TF["☁️ finance-app-terraform (IaC AWS)"] -->|Provisiona| FE
    TF -->|Provisiona| BE
```

| Repositório | Papel no Ecossistema da Pesquisa |
| :--- | :--- |
| [**`ggschmalz/finance-app-tcc`**](https://github.com/ggschmalz/finance-app-tcc) | **Repositório acadêmico** *(este repositório)*: monografia ABNT, artigos científicos (ABNT e RICA/SBC) e documentação metodológica/experimental. |
| [**`ggschmalz/finance-self-healing-framework`**](https://github.com/ggschmalz/finance-self-healing-framework) | **Motor multiagente de autocura**: implementação em Python dos controladores BDI (`Orchestrator`, `AnalystAgent`, `HealerAgent`, `VerifierAgent`), barreiras estáticas `ASP` e provedores agnósticos de LLM. |
| [**`ggschmalz/finance-app-product`**](https://github.com/ggschmalz/finance-app-product) | **Base da Verdade & Oráculo Formal**: especificação normativa, 26 Histórias de Usuário em BDD, `traceability_matrix.json` e operadores STRIPS em sintaxe Prolog (`operadores_planejador.pl`). |
| [**`ggschmalz/finance-app-test-automation`**](https://github.com/ggschmalz/finance-app-test-automation) | **Suíte de testes E2E**: 33 testes automatizados em Playwright + TypeScript estruturados sob *Page Object Model* (POM). |
| [**`ggschmalz/finance-app-frontend`**](https://github.com/ggschmalz/finance-app-frontend) | **Frontend do Sistema Sob Teste (*Finance App*)**: aplicação web integrada ao *quality gate* de autocura e *auto-merge* governado via GitHub Actions. |
| [**`ggschmalz/finance-app-backend`**](https://github.com/ggschmalz/finance-app-backend) | **Backend do Sistema Sob Teste (*Finance App*)**: API REST containerizada em Python/Docker para persistência e regras de negócio financeiras. |
| [**`ggschmalz/finance-app-terraform`**](https://github.com/ggschmalz/finance-app-terraform) | **Infraestrutura como Código (IaC)**: módulos e ambientes Terraform para provisionamento dos recursos AWS do ecossistema. |

---

## 🛠️ Como Compilar os Documentos LaTeX

### Pré-requisitos
- Distribuição LaTeX completa (**TeX Live** ou **MiKTeX**) com suporte a `latexmk`, `abntex2`, `abntex2cite` e pacotes padrão (`booktabs`, `tabularx`, `listings`, `microtype`).

### 1. Compilar a Monografia (`tcc/`)
```bash
cd tcc
latexmk -pdf -interaction=nonstopmode -synctex=1 -outdir=.texbuild main.tex
```

### 2. Compilar o Artigo no Padrão ABNT (`artigo/`)
```bash
cd artigo
latexmk -pdf -interaction=nonstopmode -synctex=1 -outdir=.texbuild artigo_cientifico.tex
```

### 3. Compilar o Artigo no Padrão RICA / SBC (`artigo_univasf/`)
```bash
cd artigo_univasf
latexmk -pdf -interaction=nonstopmode -synctex=1 -outdir=.texbuild artigo_cientifico.tex
```

---

## ⚙️ Integração Contínua (CI)

O repositório conta com o workflow [`.github/workflows/validate-latex.yml`](./.github/workflows/validate-latex.yml), executado automaticamente a cada `push` ou `pull_request` na branch `main`, verificando a integridade estrutural dos arquivos-fonte LaTeX e das bases BibTeX em [`tcc/`](./tcc/), [`artigo/`](./artigo/) e [`artigo_univasf/`](./artigo_univasf/), além de atualização automatizada de actions via [`.github/dependabot.yml`](./.github/dependabot.yml).
