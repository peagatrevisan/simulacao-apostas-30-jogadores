# A banca sempre ganha: simulação de 30 apostadores

Simulação em Python (Monte Carlo) de 30 jogadores fazendo 1.000 apostas cada.

## A regra da aposta
- 30% de chance de ganhar R$ 20 e 70% de chance de perder R$ 10.
- **Valor esperado por aposta: 0,3 × 20 − 0,7 × 10 = −R$ 1.**
- Em 1.000 apostas, a perda esperada é de **R$ 1.000 por jogador**.

## Resultado
![Trajetória do saldo dos 30 jogadores](grafico.png)

Pela conta, a chance de um jogador terminar com lucro depois de 1.000 apostas é de cerca de 1%.
Na simulação, [X] dos 30 jogadores terminaram no prejuízo, com saldo final médio de R$ [Y].

## Conclusão
Algum jogador pode ter sorte por um tempo, mas, com valor esperado negativo, quanto mais se aposta, mais
o resultado se aproxima da perda esperada. Apostar não compensa.

## Arquivo
- `Simulacao_apostas_30_jogadores.ipynb`: código e gráfico.
