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

É possível notar que a primeira configuração teve um desempenho melhor em geral, com uma quantidade maior de indivíduos, e a seleção de tamanho relativamente menor, o que torna a população mais homogênea, tornado o espaço de busca levemente menor e mais sucetível a uma convergência prematura. Com isso, o melhor indivíduo de todas as 60 execuções foi encontrado na configuração b, mesmo que tenha uma população menor, o que indica que a diversidade nesse problema é um ponto mais importante.

O desvio padrão da segunda configuração indica que foi execuções "mais aleatórias", e pode ter um certo nível de randomismo associado a este melhor indivíduo, uma vez que a média da segunda configuração foi bem pior.

### Melhores Indivíduos Encontrados
Os melhores indivíduos encontrados para 1.a e 1.b respectivamente foram:
- f(19.99991783267328, 3.661616330372887e-15) = -7000.927077
- f(26.580788345042475, 0.00410641665395535) = -7919.114445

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

O cenário neste benchmark é bem parecido com o do primeiro, já que a diferença entre os parâmetros são os mesmos. Porém é possível notar que o desempenho do primeiro foi extremamente melhor em praticamente todos os quesitos. A quantidade de indivíduos afeta muito mais em problemas mais difíceis, com mais restrições e função fitness complexa, o que indica que a quantidade de membros na geração afeta mais do que a diversidade de valores genotípicos do que no primeiro problema.

O fator randômico também diminui muito em problemas complexos, principalmente naqueles que não é trivial validar se o resultado é bom ou não para fazer ajustes de parâmetros.

### Melhores Indivíduos Encontrados
Os melhores indivíduos encontrados para 2.a e 2.b respectivamente foram:
- f(2.3010446065663138e-07, 2.3847964401441537e-07, 5.038606937521696e-07, 60.0357384126008, 60.005612526154756, 60.0232369674468, 60.00009917718438, 60.004887109627894, 60.02196931998279, 40.00205115531847, 40.0019638291424, 55.00100863562843, 55.03517310908087) = 7628.958811
- f(0.608884637116815, 30.938576404747273, 9.872247448311523, 68.3913609536066, 67.35405018494781, 109.48994289369328, 73.7588082441635, 119.97343547418947, 87.23849642552987, 41.831808965667655, 53.482845251836274, 102.88196339080339, 64.28886172250118) = 10999.834616