# Análise de Desempenho de Alunos

**Equipe :** Marcos e Wanderson 

## Sobre a base de dados

Base com mais de 360 registros de alunos de bairros de São Luís/MA: Vinhais, Cohama, Cohab, Anil, Turu, Centro e Maiobão.

| Coluna | Descrição |
| --- | --- |
| id_aluno | Identificação do aluno |
| turno | Manhã ou Noite |
| bairro | Bairro do aluno |
| idade | Idade em anos |
| horas_estudo_semana | Horas de estudo por semana |
| faltas | Número de faltas |
| fez_simulados | Sim ou Não |
| nota_final | Nota final de 0 a 100 |

A base original foi mantida sem alterações. Ela contém problemas reais de qualidade: duplicados, valores ausentes, textos inconsistentes (manha/Manhã, S/Sim) e outliers de idade (180 e 200 anos).

## Perguntas investigadas

1. Como frequencia e horas de estudo, afetam as notas?
2. Alunos que estudam mais horas têm notas maiores?
3. Qual turno e qual bairro têm melhor desempenho médio?
4. Alunos que fazem simulados têm nota maior? (teste de hipótese)

## Tecnologias

- Python
- Pandas
- NumPy
- Matplotlib e Seaborn
- SciPy
- Google Colab

## Como executar

1. Clone o repositório
2. Abra o notebook no Google Colab
3. Faça upload do arquivo `cursinho_notas.csv`
4. Execute as células em ordem

## Etapas do projeto

- [x] Carregamento e inspeção da base
- [x] Limpeza e padronização dos dados
- [x] Análise exploratória e gráficos
- [x] Teste de hipótese t de Welch
- [x] Conclusões

## Autor

Wanderson Pacheco
