# RAG (Retrieval-Augmented Generation) com Hugging Face

Atividade da Semana #10: explorando o [Hugging Face](https://huggingface.co/) com uma aplicação em Python.

**Tópico escolhido:** 1) RAG (Retrieval-Augmented Generation)

## Problema
LLMs genéricos não conhecem informações específicas de uma instituição, como o regulamento acadêmico de uma faculdade. Quando perguntamos sobre isso, eles inventam respostas (alucinação).

## Solução
Um assistente acadêmico com RAG:
1. **Indexação:** os documentos do regulamento são convertidos em vetores (embeddings) com `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2`.
2. **Recuperação:** para cada pergunta, a busca semântica (similaridade de cosseno) encontra os trechos mais relevantes.
3. **Geração:** os trechos são enviados como contexto ao LLM `Qwen/Qwen2.5-0.5B-Instruct`, que gera a resposta.

O notebook compara as respostas **sem RAG** e **com RAG** para as mesmas perguntas.

## Arquivos
| Arquivo | Descrição |
|---|---|
| `rag_huggingface.ipynb` | Código completo (executado no Google Colab) |
| `apresentacao_rag.pdf` | 3 slides: problema, solução e resultados |

## Como executar
1. Abra o `rag_huggingface.ipynb` no [Google Colab](https://colab.research.google.com/).
2. (Opcional) Ambiente de execução → Alterar tipo de ambiente → GPU T4.
3. Ambiente de execução → Executar tudo.

## Resultados
| Pergunta | Sem RAG | Com RAG |
|---|---|---|
| Presença mínima | ✅ 75% (regra comum no Brasil) | ✅ 75% |
| Prazo de trancamento | ❌ resposta genérica | ✅ até a 6ª semana |
| Faltei na prova final | ❌ "revise o material" | ✅ prova substitutiva |
| Horas complementares | ❌ inventou "10 a 20 h/semana" | ✅ 200 horas |

- Pergunta fora da base (mensalidade): com RAG, o modelo disse que não podia responder, em vez de inventar.
- Limitação: o modelo pequeno (0,5 bi de parâmetros) erra raciocínio. Na pergunta da biblioteca, citou a regra certa e depois fez uma conta errada.

## Integrantes (trabalho em grupo)
- Pedro Henrique Camargo dos Santos
- Ian Mendes Narcizo
- Manuela Fideles Mourão

## Referências
- Hugging Face. *Documentação da biblioteca Transformers*. https://huggingface.co/docs/transformers
- Hugging Face. *Advanced RAG on Hugging Face documentation using LangChain* (Open-Source AI Cookbook). https://huggingface.co/learn/cookbook/advanced_rag
- Sentence-Transformers. *Semantic Search*. https://sbert.net/examples/sentence_transformer/applications/semantic-search/README.html
- Modelo de embeddings: https://huggingface.co/sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2
- Modelo gerador: https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct
- Lewis, P. et al. (2020). *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks*. NeurIPS. https://arxiv.org/abs/2005.11401
- Código desenvolvido com auxílio do Claude (Anthropic).
