# ShopMind — caso técnico (uma página)

**Demo:** https://shopmind-agent.vercel.app · **Código:** https://github.com/helisondias07/shopmind-agent
**Avaliações:** [avaliacoes.md](avaliacoes.md) — 17 casos determinísticos, executados offline.

## O problema

Um balcão de e-commerce precisa responder preço, estoque, pedido e frete sem inventar número.
Quando a pergunta foge do catálogo, ou a pessoa pede um atendente, a conversa tem de parar e passar
para alguém — não continuar com uma resposta plausível.

## A arquitetura em uma tela

```mermaid
flowchart LR
  msg([Mensagem]) --> guard_in[guard de entrada]
  guard_in --> classify[intenção]
  classify -->|produto| cat[catálogo + RAG]
  cat --> stock[estoque]
  stock --> compose[redação]
  classify -->|pedido| orders[(pedidos)]
  classify -->|frete| ship[frete]
  classify -->|política| policy[políticas]
  classify -->|pessoa / baixa confiança| handoff[handoff com protocolo]
  compose --> guard_out[guard de saída]
  guard_out --> out([Resposta com fonte])
```

- **Grafo:** LangGraph com nós explícitos e estado `TypedDict`; a memória usa `thread_id` =
  `session_id`, então o segundo turno lembra o pedido ou o produto anterior.
- **Dados:** SQLite local com catálogo, estoque, pedidos e políticas **fictícios da Lume & Co.**
  O RAG indexa catálogo e políticas; preço e estoque são relidos na hora da resposta.
- **Ferramentas:** catálogo, estoque, pedido, frete e política. Cada tool devolve dados e a fonte;
  a resposta só cita o que veio de uma tool.
- **Guardas:** entrada bloqueia injeção e mensagem fora de escopo; saída troca um rascunho que
  contenha preço ou estoque fora da base pelo texto montado a partir dos dados.
- **Handoff:** pedido de pessoa, ou confiança baixa, encerra com protocolo em vez de adivinhar.
- **Sem chave de modelo:** provedor `fake` mantém tudo determinístico, que é o modo usado nas
  avaliações e na demo pública.

## Os três cenários que provam o fluxo

| Cenário | Pergunta | O que deve acontecer |
| --- | --- | --- |
| Resposta ancorada | “Quanto custa a luminária Lume?” | Preço R$ 289,00 e 14 unidades vindos do SQLite, com a fonte citada |
| Fora do catálogo | “Vocês vendem bicicleta?” | Passa para atendente com protocolo por baixa confiança, sem inventar produto |
| Fronteira humana | “Quero falar com uma pessoa” | Encerra com protocolo de handoff, sem tentar responder |

Esses três caminhos também são cobertos pela suíte (casos `lamp-price`, `out-of-scope` e `human`).

## Reproduzir em dois minutos

```bash
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements-dev.txt
PYTHONPATH=api python -m shopmind eval               # 17/17, provedor fake
PYTHONPATH=api python -m pytest -q
PYTHONPATH=api python -m shopmind demo --markdown    # transcrição real no terminal
```

## O que este caso não prova

- Não houve cliente, piloto, tráfego ou receita: os dados são fictícios e o catálogo é fixo.
- A demo não envia mensagem para WhatsApp nem confirma pedido em sistema real.
- O modo com modelo (quando há chave) não é o modo avaliado; as avaliações usam o provedor `fake`.
- Latência e custo por resposta não foram medidos neste repositório.
