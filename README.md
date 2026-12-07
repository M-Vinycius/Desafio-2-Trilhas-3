# 📊 Análise de Desempenho Acadêmico – Cursinho

## 1. Apresentação do Projeto

Este projeto tem como objetivo realizar uma análise exploratória de dados relacionados ao desempenho acadêmico de alunos de um cursinho preparatório.

A proposta é investigar possíveis relações entre os hábitos de estudo, a frequência às aulas, a participação em simulados e as notas finais dos estudantes.

Por meio da linguagem Python e de ferramentas de análise de dados, buscamos transformar informações em resultados que permitam compreender melhor o desempenho dos alunos e identificar fatores que podem estar associados ao processo de aprendizagem.

## 2. Objetivo da Análise

O principal objetivo é compreender quais características e comportamentos dos estudantes estão relacionados ao seu desempenho acadêmico.

A análise procura identificar padrões nos dados, comparar grupos de alunos e observar como fatores como dedicação aos estudos, turno de frequência e participação em simulados se relacionam com as notas finais.

## 3. Conhecendo a Base de Dados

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

Os dados passaram por uma etapa de tratamento e organização antes da realização da análise exploratória, permitindo trabalhar com uma base preparada para as investigações propostas.


## 4. Perguntas da Investigação

Para orientar a análise dos dados, foram definidas perguntas que buscam compreender melhor o perfil dos estudantes e identificar possíveis relações entre seus hábitos de estudo e o desempenho acadêmico.

### Pergunta 1: Como estão distribuídos os alunos do cursinho em relação aos bairros, turnos e notas finais?

**Importância:** Conhecer o perfil dos estudantes permite compreender como os alunos estão distribuídos e observar possíveis diferenças entre os grupos. Essas informações ajudam a contextualizar os resultados da análise.

### Pergunta 2: Existe uma relação entre a quantidade de horas dedicadas aos estudos e as notas finais dos alunos?

**Importância:** Essa pergunta busca investigar se os estudantes que dedicam mais horas aos estudos apresentam, de maneira geral, notas finais diferentes daqueles que estudam menos. A análise também permite observar essa relação considerando os turnos da manhã e da noite.

### Pergunta 3: Os alunos que realizaram simulados apresentam resultados diferentes daqueles que não participaram dessas atividades?

**Importância:** Os simulados são uma ferramenta utilizada para acompanhar a preparação dos estudantes. Comparar as notas dos dois grupos permite investigar se existe uma diferença no desempenho acadêmico entre os participantes e não participantes.

As perguntas foram utilizadas como direcionamento para a análise exploratória, permitindo organizar os gráficos, comparar informações e identificar padrões presentes na base de dados.


### 5.1 Distribuição dos alunos por bairro

O primeiro gráfico apresenta a quantidade de estudantes distribuídos pelos diferentes bairros.

![Distribuição de alunos por bairro](graficos/distribuicao_bairros.png)

**Análise:** Observa-se que o bairro Vinhais apresenta a maior concentração de alunos entre as localidades analisadas. Essa informação permite compreender melhor a distribuição geográfica dos estudantes atendidos pelo cursinho.

### 5.2 Distribuição dos alunos por turno

O gráfico seguinte apresenta a quantidade de estudantes matriculados nos turnos da manhã e da noite.

![Distribuição de alunos por turno](graficos/distribuicao_turnos.png)

**Análise:** Os dados mostram que o turno da manhã possui uma quantidade maior de alunos em comparação ao turno da noite. Essa diferença permite identificar como os estudantes estão distribuídos entre os horários de funcionamento do cursinho.
