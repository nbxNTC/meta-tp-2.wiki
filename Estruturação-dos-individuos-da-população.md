Para estruturarmos os individuos das populações, utilizamos uma classe que criamos com o nome **Individual** que irá armazenar todas as variáveis relacionadas a função objetivo em um array chamado **value**, irá armazenar o valor da função objetivo na variável chamada **objective_function_value**, irá armazenar o número da geração deste individuo na variável **generation**, e por fim, armazenará o valor de fitness na variável com nome **fitness**.

```python
def __init__(self, value: List[float] = [], generation: int = 0) -> None:
    self.fitness = None
    self.objective_function_value = None

    self.value = value
    self.generation = generation
```