# 📊 Análise de Desempenho Acadêmico – Cursinho

## Alunos: Marcos Vinycius Santos Cunhas e Wanderson Eduardo Pacheco

## 1. Apresentação do Projeto

Este projeto tem como objetivo realizar uma análise exploratória de dados relacionados ao desempenho acadêmico de alunos de um cursinho preparatório.

A proposta é investigar possíveis relações entre os hábitos de estudo, a participação em simulados e as notas finais dos estudantes.

Por meio da linguagem Python e de ferramentas de análise de dados, buscamos transformar informações em resultados que permitam compreender melhor o desempenho dos alunos e identificar fatores que podem estar associados ao processo de aprendizagem.

## 2. Objetivo da Análise

O principal objetivo é compreender quais características e comportamentos dos estudantes estão relacionados ao seu desempenho acadêmico.

A análise procura identificar padrões nos dados, comparar grupos de alunos e observar como fatores como dedicação aos estudos, turno de frequência e participação em simulados se relacionam com as notas finais.

## 3. Conhecendo a Base de Dados

A base utilizada é **fictícia**, criada para fins de estudo. Escolhemos o contexto de um cursinho porque permite investigar como hábitos de estudo e participação em simulados se relacionam com o desempenho. Por serem dados fictícios, os resultados não representam alunos reais.

A base utilizada contém informações de **330 alunos** do cursinho, organizadas em oito variáveis:

| Variável | Descrição |
|---|---|
| id_aluno | Identificação do aluno |
| turno | Turno em que o aluno estuda |
| bairro | Bairro de residência |
| idade | Idade do estudante |
| horas_estudo_semana | Quantidade de horas dedicadas ao estudo por semana |
| faltas | Quantidade de faltas |
| fez_simulados | Indica se o aluno realizou simulados |
| nota_final | Nota final obtida pelo aluno |

### 3.1 Preparação dos dados

A base original possui **368 registros**. Durante a investigação, encontramos valores ausentes, registros duplicados, idades inválidas e diferentes formas de escrita.

| Problema encontrado | Tratamento realizado |
|---|---|
| 22 valores ausentes em horas de estudo | Registros removidos |
| 6 valores ausentes em nota final | Registros removidos |
| 8 registros duplicados | Cópias removidas |
| 2 idades inválidas (180 e 200 anos) | Registros removidos |
| Respostas "Sim", "S", "Não" e "N" em simulados | Convertidas para True e False |
| Turnos escritos como "Manhã", "manha", "Noite" e "NOITE" | Padronizados como "manhã" e "noite" |

Ao final, foram removidos 38 registros, restando **330 alunos** para a análise. O arquivo original foi preservado, e a base tratada foi salva separadamente.


## 4. Perguntas da Investigação

Para orientar a análise dos dados, foram definidas perguntas que buscam compreender melhor o perfil dos estudantes e identificar possíveis relações entre seus hábitos de estudo e o desempenho acadêmico.

### Pergunta 1: Como estão distribuídos os alunos do cursinho em relação aos bairros, turnos e notas finais?

**Importância:** Conhecer o perfil dos estudantes permite compreender como os alunos estão distribuídos e observar possíveis diferenças entre os grupos. Essas informações ajudam a contextualizar os resultados da análise.

### Pergunta 2: Existe uma relação entre a quantidade de horas dedicadas aos estudos e as notas finais dos alunos?

**Importância:** Essa pergunta busca investigar se os estudantes que dedicam mais horas aos estudos apresentam, de maneira geral, notas finais diferentes daqueles que estudam menos. A análise também permite observar essa relação considerando os turnos da manhã e da noite.

### Pergunta 3: Os alunos que realizaram simulados apresentam resultados diferentes daqueles que não participaram dessas atividades?

**Importância:** Os simulados são uma ferramenta utilizada para acompanhar a preparação dos estudantes. Comparar as notas dos dois grupos permite investigar se existe uma diferença no desempenho acadêmico entre os participantes e não participantes.

As perguntas foram utilizadas como direcionamento para a análise exploratória, permitindo organizar os gráficos, comparar informações e identificar padrões presentes na base de dados.

## 5. Análise Exploratória – Conhecendo os Dados

### 5.1 Distribuição dos alunos por bairro

O primeiro gráfico apresenta a quantidade de estudantes distribuídos pelos diferentes bairros.

![Distribuição de alunos por bairro](graficos/distribuicao_bairros.png)

**Análise:** Observa-se que o bairro Vinhais apresenta a maior concentração de alunos entre as localidades analisadas. Essa informação permite compreender melhor a distribuição geográfica dos estudantes atendidos pelo cursinho.

### 5.2 Distribuição dos alunos por turno

O gráfico seguinte apresenta a quantidade de estudantes matriculados nos turnos da manhã e da noite.

![Distribuição de alunos por turno](graficos/distribuicao_turnos.png)

**Análise:** Os dados mostram que o turno da manhã possui uma quantidade maior de alunos em comparação ao turno da noite. Essa diferença permite identificar como os estudantes estão distribuídos entre os horários de funcionamento do cursinho.

### 5.3 Distribuição das notas finais

O gráfico apresenta a distribuição das notas finais dos estudantes, permitindo observar como os resultados estão concentrados e a variação do desempenho acadêmico na turma.

![Distribuição das notas finais](graficos/distribuicao_notas.png)

**Análise:** A distribuição das notas permite identificar os intervalos de desempenho mais frequentes e observar se os resultados estão concentrados em determinadas faixas.

### 5.4 Distribuição das horas de estudo

Este gráfico apresenta a distribuição das horas semanais dedicadas aos estudos pelos alunos do cursinho.

![Distribuição das horas de estudo](graficos/horas_estudo_finais.png)

**Análise:** A visualização permite compreender como está distribuído o tempo de dedicação aos estudos entre os estudantes, identificando os períodos de estudo mais frequentes.

### 5.5 Mediana das notas por bairro

Esta análise compara a mediana das notas finais dos estudantes de diferentes bairros.

![Mediana das notas por bairro](graficos/mediana_notas_finais_por_bairros.png)

**Análise:** A comparação permite observar possíveis diferenças no desempenho acadêmico entre os estudantes de diferentes localidades.


## 6. Análises Orientadas pelas Perguntas da Investigação

### 6.1 Comparação do desempenho acadêmico por turno
### 6.1.1 Média das notas finais por turno

Nesta análise, comparamos a média das notas finais dos estudantes dos turnos da manhã e da noite.

![Média das notas finais por turno](graficos/distribuicao_medias_notas_finais_por_turno.png)

**Análise:** A comparação das médias permite verificar qual turno apresentou o maior desempenho médio. Essa informação ajuda a identificar possíveis diferenças entre os grupos, sem necessariamente indicar que o turno seja responsável por essas diferenças.

### 6.1.2 Mediana das notas finais por turno

O gráfico apresenta uma comparação das medianas das notas finais entre os estudantes dos turnos da manhã e da noite.

![Mediana das notas por turno](graficos/mediana_notas_finais_por_turno.png)

**Análise:** Essa comparação permite verificar possíveis diferenças no desempenho central dos estudantes de cada turno, complementando a análise realizada anteriormente com as médias.

### 6.2 Relação entre horas de estudo e desempenho acadêmico

### 6.2.1 Relação entre horas de estudo e notas finais

Nesta etapa, buscamos investigar se existe uma associação entre o tempo dedicado aos estudos e o desempenho acadêmico dos alunos.

![Relação entre horas de estudo e notas](graficos/horas_estudo_notas.png)

**Análise:** O gráfico permite observar o comportamento das notas finais em relação às horas de estudo semanais. Essa comparação ajuda a identificar possíveis tendências entre dedicação aos estudos e desempenho acadêmico.

### 6.2.2 Relação entre horas de estudo, notas finais e turno

Nesta análise, observamos a relação entre as horas de estudo e as notas finais, considerando também a divisão dos estudantes por turno.

![Relação entre horas de estudo, notas e turno](graficos/relacao_horas_e_notas_finais_turno.png)

**Análise:** A comparação permite observar se o comportamento da relação entre horas de estudo e notas apresenta diferenças entre os turnos da manhã e da noite.



### 6.3 Participação em simulados e desempenho acadêmico

Nesta análise, buscamos investigar se os alunos que participaram de simulados apresentam resultados diferentes daqueles que não realizaram essas atividades.

![Comparação das notas entre alunos que fizeram e não fizeram simulados](graficos/simulados_notas.png)

**Análise:** O gráfico permite comparar o desempenho acadêmico dos estudantes de acordo com a participação em simulados. Essa investigação ajuda a identificar possíveis diferenças nas notas entre os dois grupos e compreender melhor a relação entre essa prática e os resultados acadêmicos.

### 6.4 Teste de hipótese: simulados e notas finais

Nesta análise, verificamos se a diferença entre as notas médias dos alunos que fizeram e não fizeram simulados é estatisticamente significativa. Para isso, utilizamos o teste t de Welch, com nível de significância de 5%.

- **Hipótese nula (H0):** as médias das notas finais dos dois grupos são iguais.
- **Hipótese alternativa (H1):** as médias das notas finais dos dois grupos são diferentes.

| Grupo | Alunos | Média das notas |
|---|---|---|
| Fez simulados | 166 | 59,39 |
| Não fez simulados | 164 | 53,98 |

**Resultado:** a diferença entre as médias foi de 5,40 pontos, com valor-p de aproximadamente 0,000015.

**Análise:** Como o valor-p é menor que 0,05, rejeitamos a hipótese nula. Há evidência de que as notas médias dos dois grupos são diferentes, com resultado maior entre os alunos que fizeram simulados. No entanto, isso não comprova que os simulados sejam a causa da diferença, pois outros fatores também podem influenciar o desempenho.


## 7. Principais Resultados

A análise exploratória permitiu identificar características importantes sobre o perfil dos estudantes e seu desempenho acadêmico.

Entre os principais resultados encontrados, destacam-se:

- A base analisada reúne 330 estudantes, sendo 177 da manhã e 153 da noite.
- Vinhais é o bairro com mais alunos (58).
- A média geral das notas finais foi de 56,70 pontos, e a mediana, de 56,40.
- As médias por turno foram muito próximas: 56,77 pela manhã e 56,62 à noite.
- Os estudantes dedicam, em média, 9,24 horas por semana aos estudos.
- Horas de estudo e notas finais têm correlação positiva moderada (r = 0,51).
- Alunos que fizeram simulados tiveram média 5,40 pontos maior (valor-p ≈ 0,000015).

Os resultados ajudam a compreender melhor o desempenho dos estudantes e permitem levantar questões importantes sobre os hábitos de estudo e o processo de aprendizagem.


## 8. Conclusões e Recomendações

A análise dos dados permitiu conhecer melhor o perfil dos estudantes do cursinho e observar diferentes aspectos relacionados ao desempenho acadêmico.

Os resultados mostram que os 330 alunos analisados apresentam uma média de nota final de 56,70 pontos e dedicam, em média, 9,24 horas semanais aos estudos.

A investigação também considerou fatores como turno, bairro, quantidade de horas de estudo e participação em simulados, permitindo explorar possíveis relações entre esses aspectos e o desempenho dos estudantes.

Com base nessa análise, recomendamos:

- Incentivar a criação de uma rotina de estudos.
- Acompanhar o desempenho dos estudantes ao longo do curso.
- Estimular a participação em simulados como forma de prática e preparação.
- Acompanhar os dois turnos, que tiveram médias muito próximas.
- Utilizar os dados como apoio para futuras decisões pedagógicas.

É importante destacar que as relações observadas nos dados não comprovam, por si só, relações de causa e efeito. Outros fatores também podem influenciar o desempenho dos estudantes.


## 9. Limitações da Análise e Trabalhos Futuros

Apesar dos resultados obtidos, é importante considerar algumas limitações do estudo.

- A análise considera os dados disponíveis na base utilizada, não representando necessariamente todos os estudantes de outros cursinhos ou instituições.
- Os resultados representam um recorte dos estudantes analisados e não permitem, isoladamente, estabelecer relações de causa e efeito.
- A correlação de Pearson permite avaliar a associação linear entre duas variáveis, mas não comprova que uma variável seja responsável pela alteração da outra.
- As comparações entre grupos devem considerar também o tamanho de cada grupo e a variabilidade dos resultados.

Como possibilidades de aprofundamento, sugerimos:

- Investigar a relação entre frequência às aulas e desempenho acadêmico.
- Explorar modelos preditivos, caso existam dados suficientes e adequados.
- Ampliar a base de dados para acompanhar o desempenho dos estudantes ao longo do tempo.


## 10. Tecnologias e Ferramentas Utilizadas

Para desenvolver este projeto, foram utilizadas as seguintes ferramentas:

- **Python:** linguagem utilizada para análise e manipulação dos dados.
- **Pandas:** organização, tratamento e exploração da base de dados.
- **Matplotlib:** criação das visualizações gráficas.
- **Jupyter Notebook:** ambiente utilizado para executar e documentar as análises.
- **GitHub:** armazenamento, versionamento e compartilhamento do projeto.
- **SciPy:** realização do teste de hipótese.

O código, os dados utilizados e os resultados gráficos estão organizados neste repositório, permitindo a consulta e a reprodução das etapas da análise.

## Considerações Finais

Este projeto proporcionou a aplicação prática de conceitos de Ciência de Dados, desde a preparação e exploração dos dados até a interpretação dos resultados.

A experiência permitiu desenvolver habilidades de análise, visualização, interpretação e comunicação de dados, demonstrando como informações podem apoiar a compreensão de problemas reais.
