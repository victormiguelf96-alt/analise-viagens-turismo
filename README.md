# Análise de viagens e turismo

Projeto de estudo em Python em que analisei uma base com **1.000 reservas de viagem**, feitas entre janeiro de 2024 e agosto de 2026, para responder 6 perguntas sobre destinos, preços, cancelamentos e satisfação.

Sou estudante de Análise e Desenvolvimento de Sistemas na UNIP e fiz este projeto para praticar limpeza de dados, agrupamentos e gráficos.

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/victormiguelf96-alt/analise-viagens-turismo/blob/main/Travel.ipynb)

## Perguntas e respostas

| Pergunta | O que encontrei |
|---|---|
| 1. Quais destinos concentram as reservas e o valor? | A Índia tem 67% das reservas, mas só 40% do valor |
| 2. Quanto custa cada destino? | A França é o mais caro por pessoa por noite: 4,2 vezes a Índia |
| 3. Viajar de avião sai mais caro? | Sim, mas a diferença para o carro cai de 62% para 24% quando comparo só viagens para a Índia |
| 4. As reservas estão crescendo? | Quase nada: 250, 254 e 259 reservas de janeiro a agosto de 2024, 2025 e 2026 |
| 5. Reservar com antecedência muda o cancelamento? | Não encontrei um padrão claro. A taxa geral é de 14,1% |
| 6. Hotel com nota maior deixa o cliente mais satisfeito? | Nesta base, não. A correlação é de 0,02, praticamente zero |

Na pergunta 1, usei apenas as reservas que não foram canceladas.

## Principais gráficos

### A Índia lidera em reservas, mas pesa menos no valor

![Parte das reservas e do valor por destino](graficos/1_destinos.png)

A Índia é o destino mais procurado e também o mais barato por pessoa por noite. Por isso, sua parte no valor total é bem menor do que sua parte nas reservas.

### A diferença do avião diminui ao comparar o mesmo país

![Valor por pessoa por noite em cada transporte](graficos/3_transporte.png)

Carro e trem só aparecem em viagens para a Índia, que é o destino mais barato. Comparar esses valores com os voos para todos os países não seria justo, então refiz a conta só com viagens para lá.

## Limpeza dos dados

- Conferi valores vazios e linhas repetidas: não havia nenhum.
- Converti as datas e verifiquei se o número de noites batia com elas.
- Traduzi os nomes dos países e dos transportes.
- Tratei a nota 0 do cliente como "não avaliou", já que a escala vai de 1 a 5. Com isso, a média passou de 2,32 para 3,0.

## O que pratiquei

- Usar a **mediana**, para que viagens muito caras não distorçam o resultado
- Comparar períodos iguais, porque os dados de 2026 só vão até agosto
- Desconfiar de uma diferença antes de concluir, como no caso do avião
- Aceitar que "não há relação" também é uma resposta

## Limitações

- A base é pequena para alguns destinos: fora a Índia, cada um tem no máximo 5% das reservas não canceladas.
- Os resultados descrevem apenas esta base, não o mercado de turismo em geral.

## Como executar

1. Baixe a base **Travel & Tourism** no Kaggle.
2. Abra o `Travel.ipynb` no Google Colab pelo botão do início desta página.
3. Envie o arquivo `Travel_And_Tourism.csv` para a área de arquivos do Colab.
4. Clique em **Ambiente de execução > Executar tudo**.

## Ferramentas

Python, pandas, matplotlib e Google Colab

## Próximos passos

- Testar se as diferenças nas taxas de cancelamento são reais ou só acaso
- Montar um painel com estes dados no Power BI

## Autor

**Victor Miguel** · [GitHub](https://github.com/victormiguelf96-alt)
