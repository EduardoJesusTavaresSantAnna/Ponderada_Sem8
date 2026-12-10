# Ponderada Semana 08: um Transformer para o abM

**Nome:** Eduardo Jesus Tavares Sant'Anna
**Matrícula:** A2025.1A.0230

Transformer pequeno, feito do zero em PyTorch, para resolver o abM da aula de RNN: uma sequência de a e b
com um M numa posição sorteada, em que a resposta é a letra que está `gap` posições antes do M.

Minha variante (definida pela matrícula): **gap = 2** e **k = 2** símbolos (a e b).

## Um Transformer resolve o abM melhor que uma RNN?

### Resposta da pergunta do card: "Um Transformer resolve o abM melhor que uma RNN? O que os seus próprios números sustentam, e o que não sustentam?"

Com os dados e as configurações deste experimento, o Transformer **não resolveu o abM melhor** que a RNN. Os três modelos tiveram **100% de acerto** no teste do abM e também 100% em cada faixa de distância avaliada. No teste com sequências de comprimento 40, os três também tiveram 100% de acerto.

Os números mostram um empate nesta tarefa e nesta execução. O Transformer tinha 17.314 parâmetros, a RNN 12.770 e a LSTM 15.938; portanto, o resultado também não mostra que o Transformer seja menor. Esses dados não permitem concluir que os modelos terão o mesmo desempenho em outras tarefas ou configurações, nem que um deles seja melhor em geral.

Em palavras simples: **neste experimento, Transformer, RNN e LSTM empataram. Os resultados não sustentam dizer que o Transformer é melhor.**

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
