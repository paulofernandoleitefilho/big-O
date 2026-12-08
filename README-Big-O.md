# Big-O Interativo

Aplicação didática para estudar o crescimento do custo computacional de
algoritmos por meio da notação **Big-O**. O projeto apresenta exemplos
de complexidade, equações, pseudocódigo, visualizações animadas,
gráficos e testes com diferentes tamanhos de entrada.

> **Objetivo educacional:** tornar visível a relação entre o tamanho da
> entrada (`n`) e a quantidade estimada de operações de um algoritmo. Os
> valores apresentados são modelos didáticos de crescimento, não
> medições de tempo real de execução.

## Sumário

-   [1. Visão geral](#1-visão-geral)
-   [2. Como utilizar o applet](#2-como-utilizar-o-applet)
-   [3. Conceitos fundamentais](#3-conceitos-fundamentais)
-   [4. Exemplos de complexidade](#4-exemplos-de-complexidade)
    -   [O(1) --- Acesso constante](#o1--acesso-constante)
    -   [O(log n) --- Crescimento
        logarítmico](#olog-n--crescimento-logarítmico)
    -   [O(n) --- Crescimento linear](#on--crescimento-linear)
    -   [O(n + m) --- Dois processos
        sequenciais](#on--dois-processos-sequenciais)
    -   [O(n log n) --- Laço com busca
        binária](#on-log-n--laço-com-busca-binária)
    -   [O(n log n) --- Divisão e
        conquista](#on-log-n--divisão-e-conquista)
    -   [O(n²) --- Laços aninhados](#on²--laços-aninhados)
    -   [O(n²) --- Laço triangular](#on²--laço-triangular)
    -   [O(2ⁿ) --- Recursão ramificada](#o2ⁿ--recursão-ramificada)
    -   [O(n!) --- Permutações](#on--permutações)
-   [5. Comparação das ordens de
    crescimento](#5-comparação-das-ordens-de-crescimento)
-   [6. Limitações e cuidados de
    interpretação](#6-limitações-e-cuidados-de-interpretação)
-   [7. Tecnologias e estrutura](#7-tecnologias-e-estrutura)
-   [8. Aplicações acadêmicas](#8-aplicações-acadêmicas)
-   [9. Referências para
    aprofundamento](#9-referências-para-aprofundamento)

## 1. Visão geral

A notação Big-O descreve como o custo de um algoritmo cresce à medida
que o tamanho da entrada aumenta. É uma ferramenta central na análise de
algoritmos, pois permite comparar soluções sem depender exclusivamente
do computador, do sistema operacional ou da linguagem de programação
utilizados.

O applet organiza dez padrões didáticos:

  ------------------------------------------------------------------------
  Exemplo                               Complexidade Ideia central
  --------------------- ---------------------------- ---------------------
  Hash Lookup                                 `O(1)` Acesso direto por
                                                     chave

  Halving Loop                            `O(log n)` Redução sucessiva
                                                     pela metade

  Single Loop                                 `O(n)` Uma operação por
                                                     elemento

  Sequential Loops                        `O(n + m)` Soma de dois
                                                     percursos
                                                     independentes

  Loop + Binary Search                  `O(n log n)` Busca logarítmica
                                                     repetida `n` vezes

  Divide & Conquer                      `O(n log n)` Divisão em níveis com
                                                     trabalho total linear
                                                     por nível

  Nested Loop                                `O(n²)` Comparação de todos
                                                     os pares

  Triangular Loop                            `O(n²)` Percurso de metade de
                                                     uma matriz de pares

  Branching Recursion                        `O(2ⁿ)` Ramificação recursiva
                                                     exponencial

  Permutations                               `O(n!)` Enumeração de todas
                                                     as permutações
  ------------------------------------------------------------------------

## 2. Como utilizar o applet

1.  Abra o arquivo `Applet de big-o-interativo.html` em um navegador
    atualizado.
2.  Escolha uma categoria no menu lateral. A tela inicial apresenta a
    tabela geral.
3.  Leia a descrição, o pseudocódigo e a equação matemática.
4.  Na seção **Animação**, utilize **Play**, **Reiniciar**, o controle
    de velocidade e o seletor de tamanho da entrada.
5.  Observe o gráfico de operações em função de `n`. A escala
    logarítmica pode facilitar a leitura quando os valores crescem
    muito.
6.  Na seção **Teste seus próprios exemplos**, informe valores separados
    por vírgula e clique em **Testar**.
7.  Compare a tabela de resultados e o gráfico de curvas ou barras.

No exemplo `O(n + m)`, informe dois valores separados por barra, como
`5/3`, para representar `n = 5` e `m = 3`. Se for informado apenas um
número, o applet considera `m = n`.

O applet limita a quantidade de valores de teste e a dimensão de algumas
visualizações para preservar a legibilidade. Esses limites são de
apresentação e simulação; não representam limites teóricos da notação
Big-O.

## 3. Conceitos fundamentais

### O que significa `n`?

`n` representa o tamanho da entrada: por exemplo, a quantidade de
registros de uma tabela, elementos de uma lista, vértices de um grafo ou
caracteres de um texto. Em problemas com duas entradas, podem ser
utilizados `n` e `m`.

### O que significa `T(n)`?

`T(n)` representa uma função que modela o custo do algoritmo para uma
entrada de tamanho `n`. Neste material, o custo é expresso
principalmente como uma quantidade estimada de operações.

### O que a notação Big-O informa?

Big-O descreve um limite assintótico superior para o crescimento de uma
função, desconsiderando constantes multiplicativas e termos de menor
ordem. Na análise introdutória, costuma ser utilizada para expressar a
ordem de crescimento do custo de um algoritmo.

Por exemplo, `3n² + 5n + 8` tem crescimento `O(n²)`, pois, para entradas
suficientemente grandes, o termo quadrático domina os demais.

**Importante:** Big-O não informa diretamente quantos segundos um
programa levará. O tempo real também depende de implementação, hardware,
memória, compilador, sistema operacional, dados e condições de execução.

## 4. Exemplos de complexidade

### O(1) --- Acesso constante

**Padrão do applet:** `Hash Lookup`

**Pseudocódigo:**

``` text
valor = mapa.get(chave)
```

**Modelo de custo:** `T(n) = c`

**Interpretação:** a operação realiza uma quantidade constante de
trabalho, que não cresce proporcionalmente ao número de elementos
armazenados.

**Aplicações:** - Consulta de um valor em um dicionário ou mapa por
chave; - Consulta em cache por identificador; - Acesso a uma posição de
vetor quando o índice é conhecido; - Consulta em uma tabela hash.

**Exemplo prático:** uma aplicação consulta o valor associado ao
identificador de um usuário em uma estrutura hash. O custo esperado de
consulta é constante, independentemente do número de elementos, desde
que a função hash e o tratamento de colisões mantenham um comportamento
adequado.

**Ressalva acadêmica:** operações em tabelas hash são normalmente `O(1)`
em média ou no caso esperado. Em cenários desfavoráveis de colisões, a
consulta pode ser mais lenta. Portanto, `O(1)` é uma abstração do
comportamento esperado, não uma garantia universal para qualquer
implementação.

### O(log n) --- Crescimento logarítmico

**Padrão do applet:** `Halving Loop`

**Pseudocódigo:**

``` text
enquanto (n > 1):
    n = n / 2
```

**Modelo de custo:** `T(n) = T(n/2) + 1`, com crescimento proporcional a
`log₂(n)`.

**Interpretação:** a cada etapa, o tamanho do problema é reduzido pela
metade. O número de etapas cresce lentamente mesmo quando a entrada
aumenta bastante.

**Aplicações:** - Busca binária em coleções ordenadas; - Operações de
busca, inserção e remoção em árvores balanceadas; - Consulta a
estruturas de índice de bancos de dados.

**Exemplo prático:** na busca binária, uma lista ordenada é dividida
sucessivamente em duas partes. A cada comparação, descarta-se metade do
intervalo de busca. Para um milhão de posições, são necessárias
aproximadamente vinte divisões para reduzir o intervalo a uma posição.

**Condição importante:** a busca binária pressupõe dados ordenados e
acesso eficiente à posição intermediária. A ordenação prévia também
possui custo e deve ser considerada quando fizer parte do problema.

### O(n) --- Crescimento linear

**Padrão do applet:** `Single Loop`

**Pseudocódigo:**

``` text
para cada elemento da lista:
    soma += elemento
```

**Modelo de custo:** `T(n) = n`

**Interpretação:** cada elemento é visitado uma vez. Se a quantidade de
elementos dobrar, o trabalho também tende a dobrar.

**Aplicações:** - Busca linear em uma lista não ordenada; - Soma ou
contagem dos elementos de uma coleção; - Leitura de um arquivo linha a
linha; - Validação individual de registros; - Percurso de uma lista para
gerar indicadores.

**Exemplo prático:** um programa percorre todos os registros de uma
planilha para contar quantos estão ativos. Se houver `n` registros, o
algoritmo realiza uma verificação por registro.

**Ressalva:** a busca linear pode terminar antes de visitar todos os
elementos quando encontra o item procurado. Seu pior caso, quando o
elemento não existe ou está no final, é linear.

### O(n + m) --- Dois processos sequenciais

**Padrão do applet:** `Sequential Loops`

**Pseudocódigo:**

``` text
para cada elemento do conjunto A:
    processar elemento

para cada elemento do conjunto B:
    processar elemento
```

**Modelo de custo:** `T(n, m) = n + m`

**Interpretação:** são executados dois percursos independentes, um após
o outro. O custo total é a soma dos tamanhos dos conjuntos, e não o
produto.

**Aplicações:** - Processamento sequencial de duas listas; -
Carregamento de duas tabelas em um processo ETL; - Validação de dois
conjuntos de dados; - Leitura de dois arquivos independentes.

**Exemplo prático:** uma rotina importa `n` registros de um arquivo e,
depois, `m` registros de outro. O número estimado de operações é
proporcional a `n + m`.

**Ressalva acadêmica:** `O(n + m)` é a forma informativa quando os
tamanhos são variáveis independentes. Também pode ser expressa como
`O(max(n, m))`, pois a soma é limitada por uma constante vezes o maior
dos dois tamanhos. No applet, a tabela geral adota `m = n` quando não há
um segundo valor informado.

### O(n log n) --- Laço com busca binária

**Padrão do applet:** `Loop + Binary Search`

**Pseudocódigo:**

``` text
para cada elemento da lista:
    buscaBinaria(listaOrdenada, elemento)
```

**Modelo de custo:** `T(n) = n · log₂(n)`

**Interpretação:** o laço externo é executado `n` vezes. Em cada
repetição, é realizada uma busca binária, cujo custo é proporcional a
`log n`. Multiplicam-se os custos das duas operações.

**Aplicações:** - Verificar se cada elemento de uma lista existe em
outra lista ordenada; - Consultar repetidamente uma coleção previamente
ordenada; - Cruzar conjuntos quando uma das estruturas permite busca
binária.

**Exemplo prático:** para cada registro de uma lista de solicitações, o
sistema procura o identificador correspondente em uma lista ordenada de
cadastros. Cada busca custa aproximadamente `log n`; repetindo-a para
`n` registros, obtém-se `O(n log n)`.

**Condição importante:** a estrutura consultada precisa estar ordenada.
Se for necessário ordená-la antes, o custo dessa etapa deve ser incluído
na análise. A complexidade também depende de como o tamanho da lista
consultada se relaciona com `n`.

### O(n log n) --- Divisão e conquista

**Padrão do applet:** `Divide & Conquer`

**Recorrência:**

``` text
T(n) = 2 · T(n/2) + n
```

**Forma de crescimento:** `T(n) = O(n log n)`

**Interpretação:** o problema é dividido em dois subproblemas de
aproximadamente metade do tamanho. Em cada nível da recursão, o trabalho
total de divisão, combinação ou processamento é proporcional a `n`. Como
existem aproximadamente `log₂(n)` níveis, o custo total é proporcional a
`n log n`.

**Aplicações:** - Merge sort; - Quicksort no caso médio; - Heapsort; -
Transformada rápida de Fourier (FFT), em sua forma clássica.

**Exemplo prático:** no merge sort, a lista é dividida em partes menores
até que cada parte contenha um elemento. Depois, as partes são
combinadas em ordem. O número de níveis de divisão é logarítmico e o
trabalho de combinação por nível é linear.

**Ressalva acadêmica:** a recorrência apresentada representa diretamente
algoritmos com dois subproblemas de tamanho `n/2` e trabalho adicional
linear. O quicksort, por exemplo, tem `O(n log n)` no caso médio, mas
pode atingir `O(n²)` no pior caso. O heapsort possui `O(n log n)` no
pior caso, embora sua estrutura de análise seja diferente da recorrência
exibida.

### O(n²) --- Laços aninhados

**Padrão do applet:** `Nested Loop`

**Pseudocódigo:**

``` text
para cada elemento i:
    para cada elemento j:
        executar operação
```

**Modelo de custo:** `T(n) = n · n = n²`

**Interpretação:** para cada elemento do laço externo, o laço interno
percorre todos os `n` elementos. O total de combinações é proporcional a
`n²`. Dobrar `n` tende a quadruplicar o trabalho.

**Aplicações:** - Comparar todos os pares de elementos; - Bubble sort em
sua implementação tradicional; - Multiplicação de matrizes pelo método
elementar; - Verificação ingênua de colisões entre objetos em jogos e
simulações.

**Exemplo prático:** um programa compara cada funcionário com todos os
demais para identificar pares que atendam a determinado critério. Com
`n` funcionários, o laço duplo realiza aproximadamente `n²` comparações
se considerar também os pares ordenados e as comparações de um elemento
consigo mesmo.

**Ressalva:** algumas aplicações com pares não precisam comparar um
elemento consigo mesmo ou repetir o par em ordem inversa. Nesses casos,
o total pode ser próximo de `n(n-1)/2`, mas a ordem assintótica continua
sendo `O(n²)`.

### O(n²) --- Laço triangular

**Padrão do applet:** `Triangular Loop`

**Pseudocódigo:**

``` text
para i de 0 até n - 1:
    para j de 0 até i - 1:
        executar operação
```

**Modelo de custo:** `T(n) = n(n - 1) / 2`

**Interpretação:** o laço interno não percorre todos os `n` elementos em
cada repetição. Seu número de iterações aumenta progressivamente. A soma
forma um triângulo de operações, totalizando aproximadamente metade de
uma matriz quadrada.

Como:

`n(n - 1)/2 = n²/2 - n/2`

o termo dominante é quadrático e a complexidade permanece `O(n²)`.

**Aplicações:** - Selection sort; - Insertion sort, em sua análise de
pior caso; - Comparação de cada par de elementos apenas uma vez; -
Identificação de duplicidades por comparação de pares.

**Exemplo prático:** para verificar duplicidades em uma lista, o
programa compara o primeiro item com os seguintes, depois o segundo com
os itens posteriores e assim sucessivamente. Dessa forma, evita comparar
duas vezes o mesmo par.

**Ressalva sobre o pseudocódigo:** os limites dos laços devem ser
definidos cuidadosamente na implementação. O modelo matemático do applet
utiliza a soma `0 + 1 + ... + (n - 1)`. Alterar limites inclusivos ou
exclusivos pode mudar a contagem exata, mas não necessariamente a classe
assintótica.

### O(2ⁿ) --- Recursão ramificada

**Padrão do applet:** `Branching Recursion`

**Recorrência ilustrativa do applet:** `T(n) = 2 · T(n - 1)`

**Estimativa apresentada:** `T(n) = 2ⁿ`

**Interpretação:** cada chamada recursiva gera duas novas chamadas. O
número de chamadas cresce rapidamente a cada nível, formando uma árvore
de recursão. Por isso, mesmo entradas relativamente pequenas podem gerar
uma quantidade elevada de trabalho.

**Aplicações:** - Cálculo ingênuo de Fibonacci por recursão; - Geração
de todos os subconjuntos de um conjunto; - Solução por força bruta de
determinados problemas de mochila; - Exploração de árvores de
possibilidades.

**Exemplo prático:** ao gerar todos os subconjuntos de um conjunto com
`n` elementos, cada elemento pode estar presente ou ausente. Existem
`2ⁿ` subconjuntos possíveis.

**Ressalva acadêmica importante:** a recorrência `T(n) = 2T(n-1)` é um
modelo didático simplificado de ramificação binária. O Fibonacci
recursivo ingênuo obedece a uma recorrência semelhante a
`T(n) = T(n-1) + T(n-2) + O(1)` e cresce exponencialmente, com ordem
mais precisa associada à razão áurea. `O(2ⁿ)` é um limite superior
válido, mas não representa a taxa mais justa possível. Além disso,
versões de Fibonacci com memoização ou programação dinâmica reduzem o
custo para tempo linear.

### O(n!) --- Permutações

**Padrão do applet:** `Permutations`

**Recorrência ilustrativa:** `T(n) = n · T(n - 1)`

**Forma fechada:** `T(n) = n! = n · (n - 1) · ... · 2 · 1`

**Interpretação:** para a primeira posição existem `n` escolhas; para a
segunda, `n - 1`; para a terceira, `n - 2`, até restar uma opção. O
total corresponde ao produto dessas possibilidades.

**Aplicações:** - Resolver o caixeiro-viajante por força bruta; - Testar
todas as ordens possíveis de execução ou visita; - Resolver
quebra-cabeças por enumeração; - Explorar sequências e arranjos em
problemas combinatórios.

**Exemplo prático:** para avaliar todas as ordens possíveis de visita a
`n` cidades, uma abordagem ingênua pode enumerar as `n!` permutações.
Esse número cresce muito rapidamente, tornando a força bruta inviável
para entradas maiores.

**Ressalva:** alguns problemas possuem simetrias, restrições ou
algoritmos de otimização que evitam avaliar todas as permutações. A
complexidade `O(n!)` descreve a estratégia de enumeração completa, não
necessariamente o problema em todas as suas soluções.

## 5. Comparação das ordens de crescimento

A tabela abaixo apresenta uma visão qualitativa, da menor para a maior
taxa de crescimento, considerando entradas suficientemente grandes.

  -----------------------------------------------------------------------
  Ordem                   Nome                    Comportamento geral
  ----------------------- ----------------------- -----------------------
  `O(1)`                  Constante               Não cresce com o
                                                  tamanho da entrada

  `O(log n)`              Logarítmica             Cresce lentamente

  `O(n)`                  Linear                  Cresce
                                                  proporcionalmente à
                                                  entrada

  `O(n + m)`              Soma de entradas        Cresce com os dois
                                                  tamanhos

  `O(n log n)`            Linearítmica            Cresce um pouco mais
                                                  que linear

  `O(n²)`                 Quadrática              Cresce
                                                  proporcionalmente ao
                                                  quadrado da entrada

  `O(2ⁿ)`                 Exponencial             Crescimento muito
                                                  acelerado

  `O(n!)`                 Fatorial                Crescimento
                                                  extremamente acelerado
  -----------------------------------------------------------------------

A posição de `O(n + m)` depende da relação entre `n` e `m`; quando
`m = n`, seu crescimento é linear (`O(n)`). A lista também contém dois
exemplos distintos de `O(n log n)` e dois exemplos distintos de `O(n²)`,
pois algoritmos com a mesma classe assintótica podem realizar operações
diferentes e apresentar constantes ou comportamentos práticos distintos.

## 6. Limitações e cuidados de interpretação

-   **Operações estimadas não são segundos:** o applet calcula modelos
    matemáticos simplificados. Não executa benchmarks dos algoritmos
    descritos.
-   **Constantes são abstraídas:** duas implementações com `O(n)` podem
    apresentar tempos reais diferentes.
-   **Entradas e hipóteses importam:** busca binária exige dados
    ordenados; quicksort depende da distribuição das partições; hash
    lookup depende do comportamento da tabela hash.
-   **Pior caso, caso médio e melhor caso não são intercambiáveis:** a
    análise deve indicar qual cenário está sendo considerado.
-   **Recorrências são modelos:** uma recorrência simplificada ajuda a
    visualizar o crescimento, mas pode não reproduzir todos os detalhes
    de uma implementação real.
-   **Espaço e tempo são métricas diferentes:** este applet concentra-se
    na complexidade de tempo. A memória adicional utilizada por um
    algoritmo deve ser analisada separadamente.
-   **Escalas gráficas alteram a percepção:** a escala logarítmica ajuda
    a visualizar valores muito diferentes, mas não muda a função
    representada.

## 7. Tecnologias e estrutura

O applet é implementado em um único arquivo HTML, com:

-   **HTML5:** estrutura das páginas e dos componentes;
-   **CSS3:** layout, responsividade, temas e apresentação visual;
-   **JavaScript:** modelos de complexidade, cálculos, animações,
    gráficos e navegação;
-   **Canvas 2D:** desenho dos gráficos.

Não há dependência de backend, banco de dados ou bibliotecas externas
para executar a versão fornecida. Basta abrir o arquivo HTML em um
navegador moderno.

### Principais componentes lógicos

  -----------------------------------------------------------------------
  Componente                          Responsabilidade
  ----------------------------------- -----------------------------------
  `patterns`                          Cadastro dos dez exemplos,
                                      pseudocódigos, descrições e
                                      aplicações

  `EQ`                                Equações, formas fechadas e
                                      justificativas

  `opsFor()`                          Estimativa de operações conforme o
                                      padrão e o tamanho da entrada

  `subFor()`                          Substituição numérica dos valores
                                      nas equações

  `renderViz()`                       Geração das representações visuais
                                      de cada padrão

  `renderPattern()`                   Montagem da tela de cada exemplo

  `parseTokens()`                     Leitura e validação dos valores
                                      digitados

  `runTests()`                        Execução dos testes e atualização
                                      dos resultados

  `renderResults()`                   Exibição da tabela de resultados

  `drawChart()`                       Desenho do gráfico de crescimento
                                      do padrão selecionado

  `drawChart2()`                      Desenho do gráfico comparativo dos
                                      testes

  `renderTable()`                     Exibição da tabela geral

  `applyHash()`                       Navegação entre os exemplos por
                                      identificador na URL
  -----------------------------------------------------------------------

## 8. Aplicações acadêmicas

O material pode ser utilizado em disciplinas e atividades relacionadas
a:

-   **Estruturas de Dados:** comparação de listas, vetores, tabelas
    hash, árvores e índices;
-   **Projeto e Análise de Algoritmos:** análise de laços, recorrências,
    divisão e conquista e enumeração;
-   **Programação:** reconhecimento do custo de estruturas de repetição
    e chamadas recursivas;
-   **Banco de Dados:** discussão sobre índices, consultas e
    processamento de conjuntos;
-   **Engenharia de Software:** avaliação preliminar de escalabilidade e
    comparação de alternativas;
-   **Inteligência Artificial e Pesquisa Operacional:** discussão sobre
    busca em espaços de estados, combinatória e estratégias de
    otimização.

### Sugestão de atividade didática

1.  Escolha dois exemplos com complexidades diferentes.
2.  Informe entradas pequenas e registre a quantidade estimada de
    operações.
3.  Aumente progressivamente o tamanho da entrada.
4.  Observe o gráfico e descreva como o custo evolui.
5.  Explique por que o algoritmo de menor complexidade assintótica tende
    a ser mais escalável para entradas grandes.
6.  Identifique as hipóteses necessárias para que a análise seja válida.
7.  Compare o modelo teórico com uma implementação real, caso a
    atividade inclua medições de tempo.

## 9. Referências para aprofundamento

As referências abaixo são obras clássicas e amplamente utilizadas no
estudo de algoritmos:

1.  CORMEN, Thomas H. et al. **Introduction to Algorithms**. 4. ed. MIT
    Press, 2022.
2.  SEDGEWICK, Robert; WAYNE, Kevin. **Algorithms**. 4.
    ed. Addison-Wesley, 2011.
3.  KLEINBERG, Jon; TARDOS, Éva. **Algorithm Design**. Pearson, 2005.
4.  GOODRICH, Michael T.; TAMASSIA, Roberto; GOLDWASSER, Michael H.
    **Data Structures and Algorithms in Python**. Wiley, 2013.

------------------------------------------------------------------------

**Projeto:** Big-O Interativo\
**Idioma:** Português (Brasil)\
**Formato:** aplicação web estática em HTML5, CSS3 e JavaScript\
**Finalidade:** apoio didático ao ensino e à aprendizagem de análise de
complexidade de algoritmos.
