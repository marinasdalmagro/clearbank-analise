# ClearBank — Análise Financeira com Python

Projeto final do módulo de Python para análise de dados. O notebook lê o histórico de transações exportado pela fintech fictícia ClearBank, valida e limpa os dados, calcula métricas financeiras mensais, sinaliza transações suspeitas e exporta o resultado em JSON.

## O que o notebook faz

- Lê o `transacoes.csv` com o módulo nativo `csv` (`DictReader`), sem pandas.
- Descarta linhas inválidas sem interromper a execução: `id` vazio ou não numérico, `cliente_id` vazio, data fora do formato AAAA-MM-DD, tipo diferente de `credito`/`debito` e valor não numérico ou menor ou igual a zero.
- Converte as datas com `datetime` e calcula o período analisado.
- Agrupa por mês e calcula quantidade, total de crédito, total de débito, saldo, média, maior e menor valor.
- Sinaliza como suspeitas as transações acima de R$ 10.000,00.
- Exibe um relatório formatado e salva o resultado em `relatorio.json`.

## Como executar

1. Abra o `desafio-final.ipynb` no Google Colab ou no Jupyter Notebook (Python 3.10 ou superior).
2. Envie o arquivo `transacoes.csv` para o ambiente (no Colab: painel **Arquivos**, ícone de upload).
3. Rode todas as células em ordem (no Colab: **Ambiente de execução → Executar tudo**).

## Saídas

- **Relatório no terminal:** resumo da limpeza, período analisado, métricas por mês e lista de transações suspeitas.
- **`relatorio.json`:** totais de transações válidas e inválidas, período, resumo mensal e transações suspeitas.

## Arquivos

| Arquivo | Descrição |
|---|---|
| `desafio-final.ipynb` | Notebook com o código e as saídas salvas |
| `transacoes.csv` | Dados de entrada usados nos testes (26 linhas: 18 válidas e 8 inválidas) |
| `relatorio.json` | Resultado gerado pela execução |
