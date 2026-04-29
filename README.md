# IN1166 Aplicações de Machine Learning

Material da disciplina **IN1166 Tópicos Avançados em Inteligência Computacional 3** do
[Centro de Informática da UFPE](https://portal.cin.ufpe.br/), com foco em aplicações
práticas de modelos de linguagem, agentes e orquestração.

> Aula de referência deste repositório: **Apresentação: Orquestração de Agentes de IA com LangChain e LangGraph.**

---

## 📁 Estrutura Recomendada

```
.
├── orquestracao_multi_agentes/
│   ├── orquestracao-multi-agentes.ipynb   # notebook da demo
│   ├── orquestracao_agentes.pptx             # slides da apresentação
│   ├── relatorios/                           # PDFs de research para o RAG
│   │   ├── recomendacoes_suno.pdf
│   │   ├── recomendacoes_ubs.pdf
│   │   ├── recomendacoes_safra.pdf
│   │   └── recomendacoes_bofa.pdf
│   └── ordens_log.jsonl                      # gerado em runtime
├── .env.example
├── requirements.txt
└── README.md
```

---

## 🎯Orquestração de Agentes para Gestão de Fundos

Demo de **quatro agentes coordenados via LangGraph** simulando a rotina de um gestor
de fundos com *human-in-the-loop*.

### Arquitetura

| # | Agente | Papel |
|---|---|---|
| 1 | **Consulta de Fundos** | Expõe `@tool` sobre o "banco" das carteiras (caixa, posições, cotações). |
| 2 | **RAG sobre relatórios** | PDF → FAISS → recomendações estruturadas (Pydantic). |
| 3 | **Gestor (HITL)** | Interpreta o comando, dimensiona ordens em lotes de 100, pausa para aprovação. |
| 4 | **Executor** | Atualiza estado das carteiras, gera `order_id`/`timestamp`, grava `ordens_log.jsonl`. |

### Fluxo no LangGraph

```
START → Agente 3 (interpretar) → Agente 2 (3 carteiras × 2 ações)
      → Agente 3 (consolidar)  → [interrupt: aprovar | ajustar]
                                   ├─ ajustar → Agente 3 → [interrupt]
                                   └─ aprovar → Agente 4 → END
```

O grafo usa `interrupt()` + `MemorySaver` para serializar o estado durante a pausa
humana e retomar com `Command(resume=...)`.

---

## 🚀 Como executar

### Pré-requisitos

- Python **3.11–3.13** (3.14 também funciona, mas exige `pydantic>=2.12`)
- Conta na OpenAI com crédito disponível

### 1. Clone e entre no diretório

```bash
git clone https://github.com/vhsabino/in1166-aplicacoes-ml.git
cd in1166-aplicacoes-ml
```

### 2. Crie um virtualenv

```bash
python -m venv env

# Linux / macOS
source env/bin/activate

# Windows (PowerShell)
env\Scripts\Activate.ps1
```

### 3. Instale as dependências

A primeira célula do notebook já contém o `pip install` com versões resolvidas
para a stack **LangChain 1.x + LangGraph 1.x**. Se preferir instalar de fora:

```bash
pip install -U \
  "langchain>=1.0,<2" \
  "langchain-core>=1.2.31,<2" \
  "langchain-openai>=1.0,<2" \
  "langchain-community>=0.4.0,<1" \
  "langchain-text-splitters>=1.1.2,<2" \
  "langgraph>=1.0,<2" \
  "faiss-cpu>=1.13.2" \
  "pypdf>=6.9.2" \
  "python-dotenv>=1.0.1" \
  "pydantic>=2.12.5,<3" \
  jupyter
```

### 4. Configure a chave de API

Copie o template e preencha:

```bash
cp .env.example .env
```

Edite o `.env`:

```
OPENAI_API_KEY=sk-...
```

### 5. Coloque os PDFs de research em `relatorios/`

Os PDFs (`recomendacoes_suno.pdf`, `recomendacoes_ubs.pdf`,
`recomendacoes_safra.pdf`, `recomendacoes_bofa.pdf`) **não estão versionados**
por questões de licenciamento. Coloque-os em `aula_06_orquestracao_agentes/relatorios/`
antes de executar.

> Se a pasta estiver vazia, o notebook cai automaticamente em um relatório
> Relatório sintético para testar sem os PDFs.

### 6. Abra o notebook

```bash
jupyter lab aula_06_orquestracao_agentes/Aula_06_OrquestMultiAg_Fundos.ipynb
```

Execute as células em ordem. O notebook tem 5 checkpoints visíveis para
validar cada estágio do pipeline:

1. ✅ Ambiente pronto, LLM responde a um *ping*
2. ✅ Ferramentas do Agente 1 funcionando
3. ✅ Retriever retorna chunks relevantes
4. ✅ Grafo compilado e renderizado em Mermaid
5. ✅ Ordens executadas, carteiras atualizadas, log gravado

---

## 🛠️ Stack

| Camada | Tecnologia |
|---|---|
| Orquestração | LangGraph 1.x (`StateGraph`, `interrupt`, `MemorySaver`) |
| Framework de agentes | LangChain 1.x (`@tool`, `with_structured_output`) |
| LLM | `gpt-4o` via `langchain-openai` |
| Embeddings | `text-embedding-3-small` |
| Vector store | FAISS in-memory |
| Saídas estruturadas | Pydantic v2 |
| PDFs | `pypdf` via `PyPDFLoader` |

---

## 🧪 Cenário de demonstração

Comando único do humano (literal):

> *"Quais as recomendações para o dia de hoje?"*

O notebook executa o ciclo completo:

1. **Interpretação** do comando pelo Agente 3
2. **6 consultas RAG** (3 carteiras × 2 ações) pelo Agente 2
3. **Cálculo** das quantidades em lotes de 100, com reserva de caixa de 5%
4. **Apresentação** das ordens propostas ao humano
5. **Ajuste** de ao menos uma ordem (para exercitar o loop de revisão)
6. **Aprovação** final
7. **Execução** com geração de UUID, timestamp e log JSONL

---

## 📚 Conceitos abordados

- **IA Agêntica:** sistemas que planejam, decidem e agem (não só respondem)
- **LangChain:** componentes padrão (prompts, tools, retrievers, chat models)
- **LangGraph:** grafos de estado, edges condicionais, checkpointer, HITL
- **RAG:** PDF → splitter → embeddings → FAISS → retriever
- **Saída estruturada:** Pydantic + `with_structured_output` em vez de parsing frágil
- **Padrões de orquestração:** especialização por papel, estado compartilhado,
  roteamento explícito, humano no loop

---

## 📄 Licença

Material didático de uso livre para fins educacionais. Os PDFs de research em
`relatorios/` (não versionados) pertencem aos seus respectivos emissores
(Suno, UBS, Safra, BofA) e foram extraídos de informações públicas disponíveis.

---

## 👤 Autor

**Victor Sabino** IN1166 / 2026.1
[Centro de Informática - UFPE](https://portal.cin.ufpe.br/)
