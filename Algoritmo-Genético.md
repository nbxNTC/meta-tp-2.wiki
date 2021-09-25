Para a construção do nosso algoritmo genético, foi necessário escolher alguns métodos para cada uma das etapas, que são: Seleção, Cruzamento e Mutação. Em seguida vamos explicar como cada uma dessas etapas foi estruturada.

## Etapa de seleção
  Na etapa de seleção, nós escolhemos dois métodos para o nosso algoritmo:
  - **Tournament:** Este método basicamente realiza torneios entre uma amostra da população (no qual a sua quantidade é definida por uma variável) para definir qual deles possui o maior valor de fitness.
    ```python
    def tournament(population, selection_size, tournament_size):
      if len(population) == 0:
          return []
      tournament_result = []

      for i in range(selection_size):
          random_selection = random.sample(population, k=tournament_size)

          best = random_selection[0]
          for individual in random_selection:
              if individual.fitness > best.fitness:
                  best = individual
          tournament_result.append(best)

      return tournament_result
    ```

  - **Roulette:** Este método basicamente soma todos os valores de fitness da população e gera um valor aleatório entre 0 e este valor. Em seguida ele percorre a população somando o valor de fitness de cada individuo novamente, porém, na iteração que a valor dessa soma for maior que o valor aleatório gerado, o individuo da iteração atual será adicionado na lista de selecionados.
    ```python
    def roulette(population, selection_size, _n):
      population_fitness_sum = 0
      for individual in population:
          population_fitness_sum += individual.fitness

      roulette_result = []

      for i in range(selection_size):
          random_value = random.uniform(0, population_fitness_sum)

          iteration_fitness_sum = 0
          for individual in population:
              iteration_fitness_sum += individual.fitness
              if iteration_fitness_sum >= random_value:
                  roulette_result.append(individual)
                  break
    ```

## Etapa de cruzamento
  Na etapa de cruzamento, nós também escolhemos dois métodos para o nosso algoritmo:
  - **Uniform:** Este método irá percorrer todas as características dos pais para criar dois novos filhos. Com isso, à cada iteração é gerado um número entre 0 e 1, no qual caso esse valor seja menor ou igual a 0.5, o filho 1 receberá a característica do pai 1 e o filho 2 a característica do pai 2. Em caso contrário, o filho 1 receberá a característica do pai 2 e o filho 2 a característica do pai 1.
    ```python
    def uniform(individual_1, individual_2):
      variables_lenght = len(individual_1.value)

      children_01, children_02 = Individual(
          value=[None for i in range(variables_lenght)]
      ), Individual(value=[None for i in range(variables_lenght)])

      for i in range(variables_lenght):
          if random.uniform(0, 1) <= 0.5:
              children_01.value[i] = individual_1.value[i]
              children_02.value[i] = individual_2.value[i]
          else:
              children_01.value[i] = individual_2.value[i]
              children_02.value[i] = individual_1.value[i]
      return children_01, children_02
    ```

  - **One point:** Neste método, inicialmente um número aleatório é gerado entre 1 e o valor da quantidade de características que os pais possuem subtraído de 1. Este valor gerado indicará qual será o ponto de corte no qual dividiremos a primeira parte do corte das características do pai 1 para o filho 1 e o resto para o filho 2, e a primeira parte do corte das características do pai 2 para o filho 2 e o resto para o filho 1.
    ```python
    def one_point(individual_1, individual_2):
      children_01, children_02 = copy.copy(individual_1), copy.copy(individual_2)

      cut_index = random.randint(1, len(individual_1.value) - 1)

      for i in range(len(individual_1.value)):
          children_01.value[cut_index:], children_02.value[cut_index:] = (
              individual_2.value[cut_index:],
              individual_1.value[cut_index:],
          )
      return children_01, children_02
    ```

## Etapa de mutação
  Por fim, na etapa de mutação, nós escolhemos apenas um método para a estruturação do nosso algoritmo:
  - **Uniform:** Neste método, inicialmente um número aleatório é gerado entre 0 e o valor da quantidade de características que o indivíduo possui subtraído de 1. Um valor de pertubação é gerado aleatoriamente, considerando os valores máximo previamente definidos para esta pertubação. Esta pertubação poderá ser somada ou subtraída ao valor da característica. Por fim, esta pertubação é feita na característica que possui o seu index igual ao primeiro valor gerado aleatoriamente.
    ```python
    def uniform(children, max_noise_size):
      random_index = random.randint(0, len(children.value) - 1)

      noise = random.uniform(0, max_noise_size) * children.value[random_index]
      multiplying_factor = random.choice([-1, 1])

      children.value[random_index] += noise * multiplying_factor

      return children
    ```
