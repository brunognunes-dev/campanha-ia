# MarketFlow AI — Intelligent Marketing Campaign Studio (v2.0)

[![Python](https://img.shields.io/badge/Python-3.11%2B-blue.svg)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.35%2B-FF4B4B.svg)](https://streamlit.io/)
[![LangGraph](https://img.shields.io/badge/Orchestrator-LangGraph%200.2%2B-059669.svg)](https://langchain-ai.github.io/langgraph/)
[![OpenRouter](https://img.shields.io/badge/Gateway-OpenRouter-6366F1.svg)](https://openrouter.ai/)
[![Tavily](https://img.shields.io/badge/Search-Tavily%20API-0284C7.svg)](https://tavily.com/)
[![n8n](https://img.shields.io/badge/Automation-n8n%20Workflow-EA580C.svg)](https://n8n.io/)
[![Google Sheets](https://img.shields.io/badge/Sheets-Registration-34A853.svg)](https://www.google.com/sheets/about/)
[![Gmail](https://img.shields.io/badge/Email-Gmail%20API-EA4335.svg)](https://workspace.google.com/products/gmail/)
[![Tests](https://img.shields.io/badge/Tests-165%20Passed-brightgreen.svg)](#11-suíte-de-testes-automatizados)

O **MarketFlow AI** é uma plataforma avançada desenvolvida para a concepção, planejamento, redação, revisão e distribuição automatizada de **campanhas de marketing digital multicanal**. A solução integra **pesquisa de mercado em tempo real**, **orquestração determinística multiagente com LangGraph**, **validação estrutural de saídas**, **camada abrangente de guardrails regulatórios**, **modo demonstração 100% offline para apresentações acadêmicas** e **automação externa para registro no Google Sheets e notificação via Gmail através do n8n**.

Desenvolvido por **Bruno Gabriel Nunes** no âmbito do **Programa Geração Tech 2026 — Curso de IA Generativa**.

---

## 📑 Sumário

1. [Objetivo da Aplicação](#1-objetivo-da-aplicação)
2. [Tecnologias Utilizadas](#2-tecnologias-utilizadas)
3. [Arquitetura Geral do Sistema](#3-arquitetura-geral-do-sistema)
4. [Pipeline Multiagente com LangGraph](#4-pipeline-multiagente-com-langgraph)
5. [Validação Estrutural Leve (output_validation.py)](#5-validação-estrutural-leve-output_validationpy)
6. [Gateway OpenRouter e Resiliência (openrouter_service.py)](#6-gateway-openrouter-e-resiliência-openrouter_servicepy)
7. [Pesquisa Externa e Tratamento de Fontes (Tavily API)](#7-pesquisa-externa-e-tratamento-de-fontes-tavily-api)
8. [Camada de Guardrails e Compliance Publicitário](#8-camada-de-guardrails-e-compliance-publicitário)
9. [Automação de Processos com n8n, Sheets e Gmail](#9-automação-de-processos-com-n8n-sheets-e-gmail)
10. [Instalação e Configuração de Desenvolvimento](#10-instalação-e-configuração-de-desenvolvimento)
11. [Suíte de Testes Automatizados](#11-suíte-de-testes-automatizados)
12. [Estrutura do Repositório](#12-estrutura-do-repositório)
13. [Limitações e Considerações Éticas](#13-limitações-e-considerações-éticas)
14. [Autoria e Créditos](#14-autoria-e-créditos)

---

## 🎯 1. Objetivo da Aplicação

O **MarketFlow AI** transforma um briefing de produto ou serviço em uma campanha publicitária abrangente, consistente e pronta para veiculação, combatendo alucinações de modelos de linguagem e assegurando conformidade com boas práticas de marketing e publicidade ética.

### Principais Entregas:
- **Fundamentação Mercadológica:** Busca prévia de tendências e dados do setor via Tavily Search API antes de qualquer geração criativa.
- **Estratégia Coesa:** Posicionamento de marca, público-alvo, proposta de valor, mensagem central orientadora e direcionamento de tom de voz.
- **Redação Multicanal:** Produção de peças sob medida para os canais selecionados (*Instagram*, *WhatsApp* e *E-mail marketing*).
- **Revisão Crítica e Textos Finais:** Diagnóstico sucinto de falhas de tom e clareza, otimização temática (SEO orientativo) e **entrega mandatória das versões finais prontas para uso**.
- **Direção Visual e Prompts de Arte:** Identidade visual técnica e prompts detalhados em inglês para geradores de imagens (Midjourney, DALL-E 3, Flux).
- **Conformidade Determinística:** Análise de integridade estrutural, cobertura de canais e bloqueio preventivo de promessas comerciais graves (ex.: retorno garantido, curas milagrosas).
- **Exportação e Automação:** Download imediato em Markdown (.md) e Texto Puro (.txt), além de disparo via webhook seguro para registro e revisão humana externa.

---

## 🛠️ 2. Tecnologias Utilizadas

| Tecnologia | Finalidade no Projeto |
|---|---|
| **Python 3.11+** | Linguagem principal do backend, tipagem estática e lógica de orquestração. |
| **Streamlit 1.35+** | Interface interativa com arquitetura *Dark SaaS Studio*, custom CSS, gerenciamento de estado de sessão e reatividade em tempo real. |
| **LangGraph 0.2+** | Orquestração do fluxo multiagente com grafo dirigido cíclico/acíclico determinístico, propagação de estado e callbacks. |
| **OpenRouter API** | Gateway unificado para modelos de linguagem com failover dinâmico, auto-routing e isolamento de sessão via `contextvars`. |
| **Tavily Search API** | Motor de busca em tempo real especializado para IA, com normalização de fontes, sanitização de injeções de prompt e cache em memória. |
| **n8n Workflow** | Orquestrador de processos que recebe o webhook autenticado (`X-Campanha-Token`) e distribui para Sheets e Gmail. |
| **Google Sheets API** | Banco de dados persistente e tabular do histórico de campanhas geradas. |
| **Gmail API** | Despacho de notificações por e-mail com relatório executivo anexado para a equipe de revisão. |
| **Requests / OpenAI SDK** | Comunicação HTTP segura com sanitização de credenciais, proteção contra vazamento de tokens e mascaramento de logs. |
| **Modo Demonstração Offline** | Módulo local determinístico baseado no caso Café Aurora (`demo_service.py`) para avaliações e testes sem consumo de APIs externas. |

---

## 🏛️ 3. Arquitetura Geral do Sistema

O fluxo de dados da aplicação percorre seis camadas integradas:

```mermaid
flowchart TD
    User([Usuário / Interface Streamlit]) -->|1. Briefing estruturado| Research[Pesquisa Externa - Tavily API]
    Research -->|Fontes normalizadas ou fallback seguro| LG_START((LangGraph START))
    
    subgraph Pipeline_Multiagente [Pipeline Multiagente LangGraph]
        LG_START --> Node1[Nó 1: Pesquisador & Estrategista]
        Node1 -->|Estratégia + Validação| Node2[Nó 2: Copywriter Multicanal]
        Node2 -->|Textos Preliminares + Validação| Node3[Nó 3: Revisor SEO & Textos Finais]
        Node3 -->|Diagnóstico + Versões Finais| Node4[Nó 4: Designer de Prompts de Imagem]
        Node4 -->|Prompts Técnicos Visuais| Node5[Nó 5: Guardrails de Compliance]
    end
    
    Node5 --> LG_END((LangGraph END))
    
    LG_END --> OutputVal{Validação Estrutural e Guardrails}
    OutputVal -->|Aprovado / Com Avisos| Studio[Dashboard Streamlit]
    OutputVal -->|Bloqueio Crítico| BlockScreen[Alerta de Compliance & Correção]
    
    Studio --> ExportMD[Download .md e .txt]
    Studio -->|Confirmação de Revisão Humana| WebhookN8N[Webhook n8n - Header Auth]
    
    subgraph Automacao_Externa [Automação n8n]
        WebhookN8N --> GSheets[Google Sheets API - Registro Histórico]
        WebhookN8N --> Gmail[Gmail API - Envio ao Revisor]
    end
```

---

## 🤖 4. Pipeline Multiagente com LangGraph

A orquestração do pipeline multiagente está centralizada em `graph_orchestrator.py` utilizando o **LangGraph**:

### Sequência Linear do Grafo:
```
START ➔ pesquisador_tendencias ➔ copywriter ➔ especialista_seo ➔ designer_prompts_imagem ➔ guardrails ➔ END
```

### Estado Compartilhado (`CampaignState`):
O estado entre os nós é propagado por um `TypedDict` rigorosamente tipado:
- `form_data`: Dados de entrada coletados no briefing.
- `research_data`: Resultados higienizados e normalizados da Tavily.
- `strategy`: Plano estratégico elaborado pelo Agente 1.
- `preliminary_copy`: Textos preliminares produzidos pelo Agente 2.
- `review_and_final`: Diagnóstico e **versões finais reescritas** do Agente 3.
- `image_prompts`: Especificações de arte e prompts textuais do Agente 4.
- `guardrails_result`: Diagnóstico determinístico de compliance legal e comercial.
- `error`: Registro seguro de exceções caso alguma etapa seja interrompida.

### Responsabilidade de Cada Agente:

#### 🎯 Agente 1 — Pesquisador de Tendências e Estrategista
- **Insumo:** Briefing do usuário + dados reais da pesquisa externa (Tavily).
- **Função:** Define a proposta de valor, público-alvo detalhado, mensagem central unificadora e diretrizes de tom.
- **Integridade:** Realiza separação categórica entre fatos verificados e hipóteses deduzidas. Caso a pesquisa externa esteja indisponível, assume fallback transparente sem inventar dados ou URLs.

#### ✍️ Agente 2 — Copywriter Multicanal
- **Insumo:** Briefing da oferta + estratégia definida pelo Agente 1.
- **Função:** Redige conteúdos publicitários persuasivos exclusivamente para os canais selecionados:
  - *Instagram:* Gancho de atenção, corpo da legenda, CTA clara e hashtags.
  - *WhatsApp:* Mensagens diretas, conversacionais e envolventes.
  - *E-mail Marketing:* Linha de assunto atrativa, preheader e corpo persuasivo.

#### 🔍 Agente 3 — Revisor Crítico, SEO e Entrega de Textos Finais
- **Insumo:** Briefing original + estratégia do Agente 1 + textos preliminares do Agente 2.
- **Dupla Responsabilidade Obrigatória:**
  1. *Diagnóstico de Revisão:* Apontar concisamente melhorias de tom, gramática, clareza e termos SEO orientativos.
  2. *Versões Finais Corrigidas:* **Reescrever integralmente e entregar os textos finais prontos para publicação** para todos os canais solicitados.
- **Proibição Estrita:** É expressamente vedado o uso de placeholders (como `[inserir texto]` ou `[reescrever aqui]`) ou entregar apenas análises teóricas sem os textos reescritos.

#### 🎨 Agente 4 — Designer de Prompts de Imagem
- **Insumo:** Briefing + estratégia + **textos finais revisados do Agente 3**.
- **Função:** Define a identidade visual (paleta de cores, estilo de iluminação, enquadramento) e gera **prompts textuais detalhados em inglês** para cada canal selecionado:
  - *Instagram:* Formato 1:1 (Feed quadrado) e 9:16 (Stories).
  - *WhatsApp:* Formato 9:16 (Card vertical para mensagens e status).
  - *E-mail Marketing:* Formato 16:9 ou 3:1 (Header horizontal para topo de newsletter).
  - Parâmetros técnicos, iluminação fotográfica e *Negative Prompts* para evitar distorções visuais.

---

## 🔍 5. Validação Estrutural Leve (`output_validation.py`)

Para evitar que respostas truncadas ou incompletas avancem no pipeline, foi implementada uma camada determinística e tipada de validação:

- **Dataclass `ValidationResult`:** Estrutura com `is_valid`, `agent_name`, `missing_sections`, `missing_channels`, `is_truncated`, `warnings` e `error_message`.
- **Detecção de Truncamento (`_check_truncation`):**
  - Identifica blocos de código markdown desbalanceados (contagem ímpar de ` ``` `).
  - Detecta encerramentos abruptos com conectivos pendentes (*" e"*, *" de"*, *" para"*, *" com"*, *" que"*).
  - Detecta frases interrompidas no meio sem pontuação final válida.
- **Validadores por Agente:**
  - `validate_strategist_output`: Checa densidade mínima, proposta de valor, mensagem central, público e seção de pesquisa.
  - `validate_copywriter_output`: Checa presença de blocos e CTAs para cada canal selecionado.
  - `validate_reviewer_output`: Garante presença do diagnóstico, seção de versões finais, ausência de placeholders via regex e completude dos canais.
  - `validate_image_designer_output`: Garante presença de formato/aspect ratio, prompt em inglês e cobertura por canal.

---

## ⚡ 6. Gateway OpenRouter e Resiliência (`openrouter_service.py`)

A comunicação com os modelos de IA generativa foi aprimorada com foco em robustez operacional:

- **Inspeção de `finish_reason`:**
  - Respostas com `finish_reason="stop"` são aprovadas.
  - Respostas com `finish_reason="length"` disparam a função `_try_recover_truncated_completion`, que injeta a resposta parcial como contexto de assistente e solicita a continuação exata de onde parou sem repetição.
- **Isolamento de Contexto (`contextvars.ContextVar`):** O modelo ativo em uso é armazenado em uma `ContextVar`, garantindo que sessões concorrentes de usuários no Streamlit não contaminem o estado do modelo entre si.
- **Catálogo Dinâmico de Modelos:** Prioriza modelos com reconhecida capacidade de contexto longo e fluência em Português do Brasil:
  - `meta-llama/llama-3.3-70b-instruct:free`
  - `google/gemini-2.0-flash-exp:free`
  - `qwen/qwen-2.5-72b-instruct:free`
  - `mistralai/mistral-small-24b-instruct-2501:free`
  - `deepseek/deepseek-r1:free`
- **Sanitização de Exceções:** Erros de rede, timeouts, HTTP 401 (autenticação) e HTTP 429 (rate limit) são convertidos em mensagens seguras ao usuário, **sem nunca expor prefixos de chaves ou credenciais nos logs**.

---

## 🌐 7. Pesquisa Externa e Tratamento de Fontes (Tavily API)

Implementada em `research_service.py`, a pesquisa externa traz dados reais do mercado antes da geração:

- **Consulta Objetiva:** Geração dinâmica de query concisa baseada no nome do produto, descrição e público-alvo.
- **Normalização Estruturada:**
  - Descarte rigoroso de resultados sem URL válida (`http://` ou `https://`), sem título ou sem conteúdo.
  - Higienização de segurança (`sanitize_web_content`) neutralizando potenciais injeções de prompt indiretas contidas em sites de terceiros.
- **Cache em Memória SHA-256:** Evita o consumo repetido de cotas da API em reexecuções da mesma campanha na sessão do Streamlit.
- **Fallback Transparente:** Caso a API esteja sem chave configurada, com cota esgotada ou com timeout de rede, a aplicação prossegue normalmente baseando-se no briefing, declarando a indisponibilidade nos relatórios **sem inventar URLs fictícias**.

---

## 🛡️ 8. Camada de Guardrails e Compliance Publicitário

Executado em `guardrails.py`, o motor de guardrails opera de forma puramente determinística (sem custos de tokens adicionais), aplicando **7 verificações**:

1. **CHECK 1 — Integridade dos Dados de Entrada:** Valida presença dos campos obrigatórios do briefing.
2. **CHECK 2 — Densidade das Saídas dos Agentes:** Impede que etapas com saídas vazias ou insuficientes sejam consideradas válidas.
3. **CHECK 3 — Cobertura Efetiva dos Canais:** Avalia exclusivamente os blocos de copy e revisão final, eliminando falsos positivos originados pelo cabeçalho do briefing.
4. **CHECK 4 — Conformidade do Agente 4 (Direção Visual):** Verifica se o Designer gerou sugestões visuais para todos os canais solicitados.
5. **CHECK 5 — Deteção de Truncamento e Repetições:** Identifica textos cortados por limite de tokens ou repetições excessivas em loop.
6. **CHECK 6 — Alegações Comerciais Críticas (Bloqueante):** Identifica promessas vedadas pelo Código de Autorregulamentação Publicitária (ex.: *"lucro garantido"*, *"retorno sem risco"*, *"cura milagrosa definitiva"*).
7. **CHECK 7 — Alertas Comerciais e Aviso Legal:** Aponta gatilhos de urgência sem respaldo e anexa o aviso ético de inteligência artificial.

### Classificação de Status:
- `approved`: Campanha 100% íntegra, apta para envio automático ao n8n.
- `warning`: Contém avisos e recomendações para revisão humana prévia.
- `blocked`: **Bloqueio total do botão de disparo para o n8n**. O usuário deve corrigir o briefing antes de enviar.

---

## ⚡ 9. Automação de Processos com n8n, Sheets e Gmail

Ao concluir a campanha com aprovação dos Guardrails, o usuário pode acionar a automação integrada:

```text
[ MarketFlow AI ] ──(HTTP POST + Header Auth)──► [ Webhook n8n ]
                                                         │
                                        ┌────────────────┴────────────────┐
                                        ▼                                 ▼
                             [ Nó: Google Sheets ]               [ Nó: Gmail API ]
                             Gravação estruturada da              Disparo de e-mail ao
                             submissão com ID e resumo            revisor com relatório
```

- **Autenticação Segura:** Disparo com cabeçalho de autorização `X-Campanha-Token` verificado pelo nó IF do n8n.
- **Registro Histórico no Sheets:** Grava `submission_id`, timestamp UTC, nome do produto, objetivo, canais, status e resumo.
- **Notificação via Gmail:** Encaminha o relatório estruturado em Markdown e Texto Puro para a equipe de revisão humana.
- **Resposta Síncrona:** O n8n retorna payload JSON estruturado (`success`, `submission_id`, `message`).
- **Estados Observáveis:** A interface representa fielmente os estados HTTP observáveis: *Pronto ➔ Enviando ➔ Concluído / Erro / Incerteza (timeout)*.

---

## 💻 10. Instalação e Configuração de Desenvolvimento

### Pré-requisitos:
- Python 3.11 ou superior instalado.
- Chave de API do [OpenRouter](https://openrouter.ai/).
- Chave de API da [Tavily Search](https://tavily.com/) *(opcional para pesquisa externa; opera com fallback transparente se ausente)*.
- Instância do [n8n](https://n8n.io/) *(opcional para automação de e-mail e planilha)*.

### 1. Clonar o Repositório:
```bash
git clone https://github.com/brunognunes-dev/campanha-ia.git
cd campanha-ia
git checkout feature/marketflow-v2
```

### 2. Criar e Ativar Ambiente Virtual:

No Windows (PowerShell):
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

No Linux / macOS:
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Instalar Dependências:
```bash
pip install -r requirements.txt
```

### 4. Configurar Segredos Locais (`secrets.toml`):
Crie o arquivo `.streamlit/secrets.toml` a partir do template `.streamlit/secrets.toml.example`:

```toml
# ==============================================================================
# MARKETFLOW AI — CONFIGURAÇÕES DE SEGREDOS LOCAIS (.streamlit/secrets.toml)
# ==============================================================================

# 1. Gateway de Inteligência Artificial (OpenRouter)
OPENROUTER_API_KEY = "sua_chave_openrouter_aqui"
OPENROUTER_MODEL = "auto"

# 2. Pesquisa de Tendências de Mercado em Tempo Real (Tavily Search API)
TAVILY_API_KEY = "sua_chave_tavily_aqui"

# 3. Automação de Processos (n8n Webhook)
N8N_WEBHOOK_URL = "https://sua-instancia.app.n8n.cloud/webhook/seu-endpoint"
N8N_WEBHOOK_TOKEN = "seu_token_secreto_aqui"

# 4. Credencial de Demonstração da Interface
DEMO_ACCESS_PASSWORD = "sua_senha_demo_aqui"
```

> [!CAUTION]
> **NUNCA realize commit do arquivo `.streamlit/secrets.toml`.** Ele está configurado no `.gitignore` para proteção das suas credenciais.

### 5. Iniciar a Aplicação:
```bash
streamlit run app.py
```
Acesse o estúdio no navegador em: `http://localhost:8501`.

### 6. Modo Demonstração Offline (100% Offline):
O MarketFlow AI dispõe de um modo de demonstração completo (`demo_service.py`) baseado na campanha fictícia do **Café Aurora (Fortaleza - CE — 'Sua Pausa Especial')**.
- Permite demonstrar todas as telas, relatórios, métricas de guardrails e exportações sem consumir créditos de APIs externas (OpenRouter, Tavily) e sem disparar webhooks reais do n8n.
- Ativável diretamente na interface através do seletor de modo ou como modo padrão para bancas avaliadoras e apresentações acadêmicas.

---

## 🧪 11. Suíte de Testes Automatizados

O MarketFlow AI conta com uma suíte abrangente de **165 testes automatizados** utilizando **mocks puros**. Nenhum teste consome créditos ou realiza requisições HTTP reais.

### Executar Toda a Suíte Unificada (165 Testes):
```bash
python -m unittest discover -s . -p "test_*.py" -v
```

### Módulos de Teste Detalhados:
| Módulo de Teste | Qtd. Testes | Escopo Validado |
|---|:---:|---|
| `test_langgraph_orchestration.py` | 10 | Topologia sequencial, estados e callbacks do LangGraph. |
| `test_agent1_research_mock.py` | 11 | Pesquisa Tavily, fundamentação em fatos e ausência de alucinação. |
| `test_agent4_mock.py` | 6 | Designer de Imagem, aspect ratios e prompts em inglês por canal. |
| `test_guardrails.py` | 9 | Checks de conformidade, bloqueio de promessas e falso positivo de canais. |
| `test_n8n_v2_sheets_mock.py` | 12 | Integração de automação n8n com Google Sheets e Gmail. |
| `test_research_service.py` | 11 | Sanitização de prompt injection, cache SHA-256 e normalização de URLs. |
| `test_robustness.py` | 13 | Sanitização de erros, mascaramento de chaves e persistência de falhas. |
| `test_output_validation.py` | 43 | Validadores estruturais determinísticos dos 4 agentes e truncamento. |
| `test_openrouter_service.py` | 12 | Recuperação de `finish_reason='length'`, ContextVars e erros HTTP. |
| `test_failure_recovery_scenarios.py` | 11 | Cenários de falha ponta a ponta (Campanha fictícia Café Aurora). |
| `test_reviewer_agent.py` | 9 | Entrega mandatória das versões finais corrigidas pelo Agente 3. |
| `test_demo_mode.py` | 18 | Integridade do Modo Demonstração Offline, 4 agentes, canais e bloqueio n8n. |
| **Total de Testes Formais** | **165** | **100% Aprovados (0 falhas / 0 erros)** |

### Testes Adicionais de Exportação e Contratos HTTP:
```bash
python test_export.py       # Valida formatação dos relatórios .md e .txt
python test_stage9_unit.py  # Valida contratos e timeouts de automação
```

---

## 📂 12. Estrutura do Repositório

```text
campanha-ia/
├── app.py                             # Interface Streamlit Dark SaaS e gestão de sessão
├── agents.py                          # Execução dos 4 agentes e montagem de relatórios
├── graph_orchestrator.py              # StateGraph linear e nós do LangGraph
├── prompts.py                         # Engenharia de prompts e personas dos 4 agentes
├── output_validation.py               # Camada determinística de validação estrutural
├── guardrails.py                      # 7 checks de compliance, score e detecção de riscos
├── openrouter_service.py              # Cliente OpenRouter com recuperação de truncamento
├── research_service.py                # Integração com Tavily Search API, sanitização e cache
├── demo_service.py                    # Simulação 100% offline da campanha fictícia Café Aurora
├── automation_service.py              # Cliente HTTP seguro com webhook do n8n
├── ui_components.py                   # Componentes visuais estilizados em HTML/CSS
├── requirements.txt                   # Dependências do ecossistema Python
├── .gitignore                         # Exclusão de segredos (.secrets.toml), prompts e temporários
├── .streamlit/
│   ├── config.toml                    # Otimizações de tema e renderização
│   ├── secrets.toml                   # Credenciais locais de desenvolvimento (ignorado)
│   └── secrets.toml.example           # Template público de configuração
├── n8n/
│   ├── workflow-marketflow-v2-dev.json # Workflow oficial exportado para importação no n8n
│   └── postman-payload-example.json    # Exemplo de payload JSON aceito pelo webhook
└── tests/ (arquivos na raiz)
    ├── test_langgraph_orchestration.py
    ├── test_agent1_research_mock.py
    ├── test_agent4_mock.py
    ├── test_guardrails.py
    ├── test_n8n_v2_sheets_mock.py
    ├── test_research_service.py
    ├── test_robustness.py
    ├── test_output_validation.py
    ├── test_openrouter_service.py
    ├── test_failure_recovery_scenarios.py
    ├── test_reviewer_agent.py
    ├── test_demo_mode.py
    ├── test_export.py
    └── test_stage9_unit.py
```

---

## ⚠️ 13. Limitações e Considerações Éticas

1. **Dependência de APIs Externas:**
   - A geração textual depende da disponibilidade do gateway OpenRouter e dos provedores de LLM.
   - A pesquisa de tendências depende da conectividade com a Tavily Search API.
   - O encaminhamento automatizado depende da estabilidade do n8n e das quotas de API do Google Workspace.
2. **Direção Visual:** O Agente 4 gera especificações técnicas completas e prompts em inglês para ferramentas externas (Midjourney, DALL-E, Flux), sem renderização gráfica de imagens binárias no servidor.
3. **Persistência de Sessão:** A aplicação web opera em memória durante a sessão do Streamlit. O histórico definitivo é registrado externamente na planilha do Google Sheets via n8n.
4. **Supervisão Humana Obrigatória:** Textos, estratégias e sugestões de SEO contidos nesta plataforma são gerados por Inteligência Artificial Generativa com caráter orientativo. **Todo conteúdo deve ser submetido à criteriosa validação e revisão humana antes de qualquer veiculação comercial pública.**

---

## 👨‍💻 14. Autoria e Créditos

- **Autor:** **Bruno Gabriel Nunes**
- **Iniciativa:** **Programa Geração Tech 2026**
- **Trilha:** **Curso de IA Generativa**
- **Repositório:** [https://github.com/brunognunes-dev/campanha-ia](https://github.com/brunognunes-dev/campanha-ia)
- **Branch Principal de Entrega:** `main`
