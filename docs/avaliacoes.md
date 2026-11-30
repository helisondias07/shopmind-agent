# Avaliações reproduzíveis do ShopMind

Este arquivo é gerado a partir de uma execução real da suíte offline. Nenhum caso chama API de modelo.

- Comando: `python -m shopmind eval` (com `PYTHONPATH=api`)
- Provedor: `fake`
- Total: **17** · passaram **17** · falharam **0**
- Execução verificada em: 2026-11-30
- Ambiente: Python 3.12.10 no Windows, saída UTF-8

## Como reproduzir

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements-dev.txt
PYTHONPATH=api python -m shopmind eval
PYTHONPATH=api python -m pytest -q
PYTHONPATH=api python -m shopmind demo --markdown
```

O comando `eval` devolve código 1 quando algum caso falha, então serve para CI e para conferir
uma mudança antes de abrir PR.

## Casos por intenção

| Intenção | Casos |
| --- | --- |
| `blocked` | `injection` |
| `human` | `human` |
| `order` | `order-shipped`, `order-cancelled`, `order-missing`, `memory-tracking`, `card-redaction` |
| `out_of_scope` | `out-of-scope` |
| `policy` | `returns-policy` |
| `product` | `lamp-price`, `nimbus-stock-en`, `throw-out-of-stock`, `reject-invented-price`, `catalog-overview` |
| `sem intenção` | `unclear` |
| `shipping` | `shipping-free`, `shipping-rj` |

## Resultado desta execução

Todos os casos passaram.

A contagem acima é a do arquivo `api/shopmind/evals/cases.json` executado pela suíte; não é
resultado de cliente, tráfego ou receita.

## O que a suíte cobre

- Preço e estoque ancorados no catálogo e no banco sintético (`lamp-price`, `nimbus-stock-en`, `throw-out-of-stock`).
- Pedido, rastreio, memória de sessão e dado sensível mascarado (`order-*`, `memory-tracking`, `card-redaction`).
- Política e frete com fonte citada (`returns-policy`, `shipping-free`, `shipping-rj`).
- Fronteiras de segurança: pedido de pessoa (`human`), fora de escopo, injeção, preço inventado e mensagem ambígua.
