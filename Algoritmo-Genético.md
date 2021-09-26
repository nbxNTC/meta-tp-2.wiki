Após definirmos e estruturarmos todos os métodos de cada etapa que serão utilizados, nós finalmente começamos a criação do algoritmo genético em si, que irá utilizar apenas um método de cada etapa, podendo variar de algoritmo para algoritmo.

Inicialmente, temos declaradas as constantes que serão utilizadas em cada um dos algoritmos que serão criados, como: tamanho da população, rate de cruzamento, tamanho do torneio, métodos de cada etapa que serão utilizados, etc.

```python
# Parâmetros
POPULATION_SIZE = 500
CROSSOVER_RATE = 0.9
MUTATION_RATE = 0.05
SELECTION_SIZE = POPULATION_SIZE
TOURNAMENT_SIZE = 10
SELECTION = SelectionType.TOURNAMENT
CROSSOVER = CrossoverType.UNIFORM
MUTATION = MutationType.UNIFORM
MAX_NOISE_SIZE = 0.2
MAX_GENERATION = 500

MULTIPLYING_FACTOR = -1
RESTRICTION_DOMIAN_PENALTY = 25000
```

Em seguida são declaradas algumas funções ou constantes auxiliares relacionadas diretamente a função objetivo, como: a própria função objetivo, funções que geram valores de penalidade para cada restrição comum ou de domínio e por fim uma função que calcula o valor de fitness dos individuos utilizando suas respectivas penalidades.

```python
def objective_function(x1, x2):
    return math.pow((x1 - 10), 3) + math.pow((x2 - 20), 3)


def restriction1(x1, x2):
    restriction_value = -math.pow((x1 - 5), 2) - math.pow((x2 - 5), 2) + 100
    return RESTRICTION_1_PENALTY_FACTOR * min(0, restriction_value)


def restriction2(x1, x2):
    restriction_value = math.pow((x1 - 6), 2) + math.pow((x2 - 5), 2) - 82.81
    return RESTRICTION_2_PENALTY_FACTOR * min(0, restriction_value)


def restriction_domain(x1, x2):
    if x1 < 13 or x1 > 100:
        return RESTRICTION_DOMIAN_PENALTY
    if x2 < 0 or x2 > 100:
        return RESTRICTION_DOMIAN_PENALTY

    return 0


def fitness(x1, x2):
    penalty = np.sum(
        [restriction1(x1, x2), restriction2(x1, x2), restriction_domain(x1, x2)]
    )
    if penalty > 0:
        return None, None
    objective_function_value = objective_function(x1, x2)

    return (
        MULTIPLYING_FACTOR * (objective_function_value + penalty),
        objective_function_value,
    )
```

Após isso, temos algumas outras funções auxiliares que irão gerar novos indivíduos das gerações, calcular o valor de fitness e da função objetivo de toda população, e até mesmo escolher qual o melhor fitness de uma população.

```python
def individual_generation(gen=0):
    return Individual(
        [
            # 13 <= X1 <= 100
            random.uniform(13, 100),
            # 0 <= X2 <= 100
            random.uniform(0, 100),
        ],
        gen,
    )


def evaluate_individual(individual):
    fit, obj_fun_value = fitness(*individual.value)
    individual.fitness = fit
    individual.objective_function_value = obj_fun_value


def evaluate_population(population):
    for individual in population:
        evaluate_individual(individual)


def get_best_fitness(population):
    new_best_fitness = population[0].fitness
    for individual in population:
        if individual.fitness > new_best_fitness:
            new_best_fitness = individual.fitness
```

Enfim, temos a declaração da execução do algoritmo em si, no qual inicialmente irá gerar uma população aleatória respeitando os limites de cada variável, irá calcular o valor de fitness e da função	objetivo da população e irá percorrer toda essa população verificando se algum fitness foi gerado com valor *None*, e caso o indivíduo tenha esse valor, ele será descartado e um novo indivíduo será gerado no lugar dele. Após isso alguma funções para debug também são utilizadas.

```python
def run(run_index, debug=False):
    best_of_run = None

    generation = generate_initial_generation(individual_generation, POPULATION_SIZE)
    evaluate_population(generation.population)
    for i in range(len(generation.population)):
        while generation.population[i].fitness is None:
            generation.population[i] = individual_generation(gen=generation.number)
            evaluate_individual(generation.population[i])

    if debug:
        generation.print_stats()
    generation.evaluate_stats()
    best_of_run = generation.stats["best"]
```

Após isso, um loop é criado para que as seleções, os cruzamentos e as mutações ocorram várias vezes até um ponto de parada, que no nosso caso é um número máximo de gerações. Em seguida, há a seleção dos indivíduos que irão se tornar pais no método de cruzamento. Os filhos são gerados então, percorrendo a lista de selecionados de 2 em 2, sempre formando 2 filhos a cada cruzamento. É importante saber também que os cruzamentos de cada iteração só são realizados caso um valor gerado aleatoriamente entre 0 e 1 seja menor do que a constante declarada *CROSSOVER_RATE*.

```python
while True:
  selected = SELECTION(generation.population, SELECTION_SIZE, TOURNAMENT_SIZE)

  offspring = []
  for individual_01, individual_02 in zip(selected[0::2], selected[1::2]):
      if random.uniform(0, 1) < CROSSOVER_RATE:
          children_01, children_02 = CROSSOVER(individual_01, individual_02)

          children_01.generation = generation.number
          children_02.generation = generation.number

          offspring.append(children_01)
          offspring.append(children_02)
      else:
          offspring.append(individual_01)
          offspring.append(individual_02)
```

Após isso, percorremos todos os individuos que foram gerados e verificamos se haverá uma mutação em cada um deles. Para isso, geramos um número aleatório entre 0 e 1 e caso esse número seja menor que a constante *MUTATION_RATE*, a mutação será realizada. Em seguida, calculamos os valores de fitness e da função objetivo de cada um destes indivíduos e percorreremos toda essa população verificando se algum fitness foi gerado com valor *None*, e caso o indivíduo tenha esse valor, ele será descartado e um novo indivíduo será gerado no lugar dele. Após isso, geramos algums dados analíticos que serão utilizados para a análise dos resultados, verificamos se a nova geração gerada possui o maior fitness do que a anterior, e caso positivo, armazenamos esse maior valor em uma variável. Por fim, verificamos se o número máximo de gerações foi atingido e caso tenha atingido, encerramos o loop e retornamos o melhor individuo das gerações.

```python
    for individual in offspring:
        if random.uniform(0, 1) < MUTATION_RATE:
            individual = MUTATION(individual, MAX_NOISE_SIZE)

    evaluate_population(offspring)
    for i in range(len(offspring)):
        while offspring[i].fitness is None:
            offspring[i] = individual_generation(gen=generation.number)
            evaluate_individual(offspring[i])

    generation = Generation(generation.number + 1, offspring)
    if debug:
        generation.print_stats()

    generation.evaluate_stats()
    best_of_generation = generation.stats["best"]
    if best_of_run.fitness < best_of_generation.fitness:
        best_of_run = best_of_generation

    if generation.number == MAX_GENERATION:
        break

return best_of_run
```

Esta foi a declaração do nosso algoritmo, e por fim, vamos mostrar como realizamos as 30 execuções dos algoritmos. Basicamente utilizamos um *for* com 30 iterações que irá executar a função *run* e irá armazenar em um array todos os melhores indivíduos de cada iteração. Por fim utilizamos esses dados para salvar em um arquivo que será utilizado para análise dos resultados.

```python
# EXECUCOES
best_of_runs = []
for i in range(30):
    print("Run {}".format(i))
    best_of_run = run(i)

    bof = {
        "fitness": best_of_run.fitness,
        "objective_function_value": best_of_run.objective_function_value,
        "value": str(best_of_run.value),
        "generation": str(best_of_run.generation),
        "run": i,
    }
    best_of_runs.append(bof)

df = pd.DataFrame(best_of_runs)
df.to_json("./results/1_a_{}.json".format(datetime.datetime.now().isoformat()))
```