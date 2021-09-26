Essa página fornece resultados de dois benchmarks para dois problemas artificiais distintos, executados em duas configurações distintas em uma implementação de algoritmo genético.

# Benchmark 1
Esse benchmark visa resolver o problema descrito na imagem abaixo:

![Benchmark 1](https://github.com/nbxNTC/meta-tp-2/blob/master/results/images/problema1.png?raw=true)

30 execuções individuais foram executadas em duas diferentes configurações: [Configuração 1.a](#configuracao-1-a), e [Configuração 1.b](#configuracao-1-b).

## Configuração **1.a**
Esta configuração utilizou os seguintes parâmetros:

- Tamanho da População: 500
- Taxa de Cruzamento: 90%
- Taxa de Mutação: 5%
- Método de Seleção: Torneio de tamanho 10
- Método de Cruzamento: Uniforme
- Método de Mutação: Uniforme, perturbação máxima de 20%
- Critério de Parada: 500 gerações atingidas
- Controle de Restrições: Controle por morte*.

* -  Indivíduos que não respeitam as restrições são substituídos por um novo aleatório que respeite.

## Configuração **1.b**
Esta configuração utilizou os seguintes parâmetros:

- Tamanho da População: 50
- Taxa de Cruzamento: 90%
- Taxa de Mutação: 5%
- Método de Seleção: Torneio de tamanho 5
- Método de Cruzamento: _One-Point Crossover_
- Método de Mutação: Uniforme, perturbação máxima de 20%
- Critério de Parada: 500 gerações atingidas
- Controle de Restrições: Controle por morte*.

* -  Indivíduos que não respeitam as restrições são substituídos por um novo aleatório que respeite.


## Resultados e Discussão

Os dados dos melhores indivíduos obtidos nas 30 execuções individuais são exibidos na tabela abaixo:

| Configuração 	| Mínimo       	| Máximo       	| Média        	| Desvio Padrão 	|
|--------------	|--------------	|--------------	|--------------	|---------------	|
| 1.a          	| -7000.927077 	| -6998.997023 	| -7000.034764 	| 0.338566      	|
| 1.b          	| -7919.114445 	| 4036.671694  	| -5821.469547 	| 2762.802895   	|

O Boxplot das execuções é exibido abaixo:

![Benchmark 2](https://github.com/nbxNTC/meta-tp-2/blob/master/results/images/boxplot1.png?raw=true)
(DISCUSSÃO)

### Melhores Indivíduos Encontrados
( A COLOCAR )

***

# Benchmark 2
Esse benchmark visa resolver o problema descrito na imagem abaixo:

![Benchmark 2](https://github.com/nbxNTC/meta-tp-2/blob/master/results/images/problema2.png?raw=true)

30 execuções individuais foram executadas em duas diferentes configurações: [Configuração 2.a](#configuracao-2-a), e [Configuração 2.b](#configuracao-2-b).

## Configuração **2.a**
Esta configuração utilizou os seguintes parâmetros:

- Tamanho da População: 500
- Taxa de Cruzamento: 90%
- Taxa de Mutação: 5%
- Método de Seleção: Torneio de tamanho 10
- Método de Cruzamento: Uniforme
- Método de Mutação: Uniforme, perturbação máxima de 20%
- Critério de Parada: 500 gerações atingidas
- Controle de Restrições: Controle por morte*.

* -  Indivíduos que não respeitam as restrições são substituídos por um novo aleatório que respeite.

## Configuração **2.b**
Esta configuração utilizou os seguintes parâmetros:

- Tamanho da População: 50
- Taxa de Cruzamento: 90%
- Taxa de Mutação: 5%
- Método de Seleção: Torneio de tamanho 5
- Método de Cruzamento: _One-Point Crossover_
- Método de Mutação: Uniforme, perturbação máxima de 20%
- Critério de Parada: 500 gerações atingidas
- Controle de Restrições: Controle por morte*.

* -  Indivíduos que não respeitam as restrições são substituídos por um novo aleatório que respeite.


## Resultados e Discussão

Os dados dos melhores indivíduos obtidos nas 30 execuções individuais são exibidos na tabela abaixo:

| Configuração 	| Mínimo       	| Máximo       	| Média        	| Desvio Padrão 	|
|--------------	|--------------	|--------------	|--------------	|---------------	|
| 2.a          	| 7628.958811  	| 7632.574129  	| 7630.604961  	| 0.981566      	|
| 2.b          	| 10999.834616 	| 15039.203934 	| 13528.868540 	| 901.774676    	|

O Boxplot das execuções é exibido abaixo:

![Benchmark 2](https://github.com/nbxNTC/meta-tp-2/blob/master/results/images/boxplot2.png?raw=true)
(DISCUSSÃO)

### Melhores Indivíduos Encontrados
( A COLOCAR )