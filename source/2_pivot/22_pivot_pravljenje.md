# Como criar uma tabela dinâmica?

```{infonote}
**Quatro elementos básicos de uma tabela dinâmica**

- **Linhas** – categorias apresentadas no lado esquerdo da tabela.
- **Colunas** – categorias apresentadas na parte superior da tabela.
- **Valores** – números calculados (soma, contagem, média, etc.).
- **Filtros** – permitem apresentar apenas uma parte dos dados.
```

## Criar uma tabela dinâmica – passo a passo

### Passo 1: selecionar a tabela de dados
Clique em qualquer célula da tabela e prima *Ctrl + A* no teclado.

![Passo 1](images/pivot1_sr.png)

### Passo 2: iniciar a criação da tabela dinâmica
Clique em *Inserir* (1), *Tabela Dinâmica* (2) e selecione *De Tabela/Intervalo* (3).

![Passo 2](images/pivot2_sr.png)

### Passo 3: escolher onde colocar a tabela dinâmica
Pode escolher uma nova folha de cálculo (*Nova Folha de Cálculo*) ou uma localização na mesma folha de cálculo (*Folha de Cálculo Existente*) (4) (nesse caso, clique na célula onde ficará o canto superior esquerdo da tabela dinâmica) (5). Confirme clicando em *OK*. (6)

![Passo 3](images/pivot3_sr.png)

### Passo 4: conhecer o editor da tabela dinâmica
Configure a tabela dinâmica arrastando campos (7) para zonas específicas (8).

![Passo 4](images/pivot4_sr.png)

### Passo 5: adicionar linhas e valores
Para o primeiro exemplo da introdução, arrastámos o campo *fruta* para a zona *Linhas*. Arrastámos o campo *quantidade [kg]* para a zona *Valores*.

![Passo 5](images/pivot5_sr.png)

```{infonote}
O método de cálculo na área Valores pode ser alterado através da opção Definições do Campo de Valor. Além da Soma predefinida, também pode escolher Média, Contagem, Mínimo e Máximo. Note que, se colocar um campo de texto na área Valores, a tabela dinâmica apresentará automaticamente a contagem desse texto em vez da soma.
```

### Passo 6: adicionar colunas (opcional)
A tabela que mostra como os clientes pagaram foi criada ao adicionar o campo *método de pagamento* à zona Colunas (10).

![Passo 6](images/pivot6_sr.png)

```{infonote}
Se a janela à direita para ajustar a apresentação da tabela dinâmica fechar, pode reabri-la clicando em qualquer célula da tabela dinâmica e selecionando Mostrar lista de campos.
```
### Passo 7: adicionar filtros (opcional)
A adição de filtros permite extrair e apresentar rapidamente apenas os valores necessários de uma grande quantidade de dados, sem alterar a tabela original nem efetuar cálculos adicionais.

```{infonote}
Embora a tabela dinâmica esteja ligada à tabela original, as alterações nesta não são atualizadas automaticamente. Após cada alteração, clique com o botão direito na tabela dinâmica e selecione Atualizar para atualizar todos os resultados.
```
## Gráfico dinâmico

Os dados da tabela dinâmica também podem ser apresentados graficamente. Deste modo, os resultados tornam-se mais claros e é mais fácil detetar diferenças e relações.

Um gráfico dinâmico é criado da seguinte forma:

Clique dentro da tabela dinâmica e selecione *Gráfico Dinâmico* no menu. Escolha o tipo de gráfico e confirme a seleção.

![Gráfico dinâmico](images/chart1_sr.png)

```{infonote}
O gráfico está ligado à tabela dinâmica, o que significa que qualquer alteração na tabela é automaticamente apresentada no gráfico. Na apresentação gráfica, as vantagens da utilização de filtros tornam-se especialmente evidentes.
```

![Gráfico dinâmico](images/chart2_sr.png)
