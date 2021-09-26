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

Após isso, temos algumas outras funções auxiliares