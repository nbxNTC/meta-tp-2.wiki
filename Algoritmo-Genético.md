Para a construção do nosso algoritmo genético, foi necessário escolher alguns métodos para cada uma das etapas, que são: Seleção, Cruzamento e Mutação. Em seguida vamos explicar como cada uma dessas etapas foi estruturada.

## Etapa de seleção
  Na etapa de seleção, nós escolhemos dois métodos para o nosso algoritmo:
  - **Tournament:** Este método basicamente realiza torneios entre uma amostra da população (no qual a sua quantidade é definida por uma variável) para definir qual deles possui o maior valor de fitness.

  - **Roulette:** Este método basicamente soma todos os valores de fitness da população e gera um valor aleatório entre 0 e este valor. Em seguida ele percorre a população somando o valor de fitness de cada individuo novamente, porém, na iteração que a valor dessa soma for maior que o valor aleatório gerado, o individuo da iteração atual será adicionado na lista de selecionados.

## Etapa de cruzamento
  Na etapa de cruzamento, nós também escolhemos dois métodos para o nosso algoritmo:
  - **Uniform:** Este método irá percorrer todas as características dos pais para criar dois novos filhos. Com isso, à cada iteração é gerado um número entre 0 e 1, no qual caso esse valor seja menor ou igual a 0.5, o filho 1 receberá a característica do pai 1 e o filho 2 a característica do pai 2. Em caso contrário, o filho 1 receberá a característica do pai 2 e o filho 2 a característica do pai 1.

  - **One point:** Neste método, inicialmente um número aleatório é gerado entre 1 e o valor da quantidade de características que os pais possuem subtraído de 1. Este valor gerado indicará qual será o ponto de corte no qual dividiremos a primeira parte do corte das características do pai 1 para o filho 1 e o resto para o filho 2, e a primeira parte do corte das características do pai 2 para o filho 2 e o resto para o filho 1.

## Etapa de mutação
  Por fim, na etapa de mutação, nós escolhemos apenas um método para a estruturação do nosso algoritmo:
  - **Uniform:** Neste método, inicialmente um número aleatório é gerado entre 0 e o valor da quantidade de características que o indivíduo possui subtraído de 1. Um valor de pertubação é gerado aleatoriamente, considerando os valores máximo previamente definidos para esta pertubação. Esta pertubação poderá ser somada ou subtraída ao valor da característica. Por fim, esta pertubação é feita na característica que possui o seu index igual ao primeiro valor gerado aleatoriamente.