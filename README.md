# Ponderada Semana 08: um Transformer para o abM

**Nome:** Eduardo Jesus Tavares Sant'Anna
**Matrícula:** A2025.1A.0230

Transformer pequeno, feito do zero em PyTorch, para resolver o abM da aula de RNN: uma sequência de a e b
com um M numa posição sorteada, em que a resposta é a letra que está `gap` posições antes do M.

Minha variante (definida pela matrícula): **gap = 2** e **k = 2** símbolos (a e b).

## Como rodar os testes

Dentro da pasta `ponderada-abm`:

```sh
cd ponderada-abm
python -m pip install -r requirements.txt
python -m pytest testes -q
```

## Arquivos da entrega

| Arquivo | O que é |
| --- | --- |
| [ponderada-abm/modelo.py](ponderada-abm/modelo.py) | codificação de posição, atenção com várias cabeças e bloco do encoder |
| [ponderada-abm/analise.py](ponderada-abm/analise.py) | regra da maioria e teste de troca |
| [ponderada-abm/ponderada.ipynb](ponderada-abm/ponderada.ipynb) | notebook executado, com as saídas |
| [ponderada-abm/resultados.json](ponderada-abm/resultados.json) | resultados gravados pelo notebook |
| [caderno.pdf](caderno.pdf) | caderno preenchido |
