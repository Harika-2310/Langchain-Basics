angChain Fundamentals

The 8 building blocks of LangChain, in the order I'd learn them, from a single chat model to an agent. Short explanations, a runnable example, and an animated summary.

![LangChain fundamentals]
<img width="520" height="520" alt="langchain_fundamentals" src="https://github.com/user-attachments/assets/445bd9d8-3589-4474-9b87-810d853e8273" />


> These are my learning notes, not official documentation. LangChain changes quickly, so check the [official docs](https://docs.langchain.com/oss/python/releases/langchain-v1) before building on any of this.

## The 8 building blocks

| # | Block | In one line | Typical code |
|---|---|---|---|
| 1 | **Chat model** | The LLM that reads and writes messages | `model.invoke("Hello")` |
| 2 | **Prompt template** | Reusable instructions with blanks to fill | `ChatPromptTemplate.from_template(...)` |
| 3 | **Output parser** | Turns model text into clean data | `StrOutputParser()` |
| 4 | **Chain (LCEL)** | Connect steps with the `\|` pipe | `prompt \| model \| parser` |
| 5 | **Retrieval (RAG)** | Find relevant text, then answer from it | documents → embeddings → vector store → retriever |
| 6 | **Tools** | Functions the model can choose to call | `@tool` |
| 7 | **Agent** | A loop: the model picks tools until the job is done | `create_agent(...)` |
| 8 | **Together** | Small blocks combine into apps | prompt, model, tools, retriever |

## How the blocks fit together

```
prompt template ──▶ chat model ──▶ output parser        (a chain)

question ──▶ retriever ──▶ [relevant text] ──▶ prompt ──▶ model    (RAG)

            ┌────────────── agent loop ──────────────┐
            ▼                                        │
      model decides ──▶ run tool ──▶ see result ─────┘
            │
            └── no more tools needed ──▶ final answer
```
