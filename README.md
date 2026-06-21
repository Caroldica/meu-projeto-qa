Pipeline de Testes com GitHub Actions
Sobre o Projeto
Este projeto foi desenvolvido como trabalho da pós-graduação e implementa uma
pipeline de Integração Contínua (CI) utilizando GitHub Actions para execução
automática de testes em uma calculadora Python.
O projeto contempla execução automática por push, execução manual, execução
agendada, geração de relatório HTML e armazenamento do relatório como artefato
na pipeline.
---
Como a Pipeline Funciona
A pipeline é ativada de três formas diferentes:
Por Push: toda vez que um código novo é enviado para a branch `main`,
a pipeline é disparada automaticamente e executa todos os testes.
Manual: é possível executar a pipeline manualmente a qualquer momento
pelo botão "Executar fluxo de trabalho" na aba Ações do GitHub.
Agendada: a pipeline roda automaticamente todo dia às 08h no horário
de Brasília, configurada via expressão cron `0 11 * * *` (UTC-3).
---
Estrutura do Projeto

meu-projeto-qa/
├── .github/
│   └── workflows/
│       └── pipeline.yml      # Configuração da pipeline CI
├── calculadora.py             # Código principal com as funções
├── test_calculadora.py        # Testes automatizados com pytest
├── requirements.txt           # Dependências do projeto
└── README.md                  # Documentação do projeto


Tecnologias Utilizadas
Python 3.11 — linguagem de programação utilizada
pytest 7.4.3 — framework para execução dos testes automatizados
pytest-html 4.1.1 — plugin para geração de relatório HTML dos testes
GitHub Actions — ferramenta de automação da pipeline CI

Testes Automatizados
O projeto possui 5 testes automatizados que validam as operações da calculadora:
Teste	O que valida
`test_somar`	Soma de dois números (2 + 3 = 5)
`test_subtrair`	Subtração de dois números (10 - 4 = 6)
`test_multiplicar`	Multiplicação de dois números (3 x 4 = 12)
`test_dividir`	Divisão de dois números (10 / 2 = 5.0)
`test_dividir_por_zero`	Validação de erro ao dividir por zero

Relatório de Testes
Após cada execução da pipeline, um relatório HTML completo é gerado pelo
pytest-html e salvo automaticamente como Artefato na pipeline.
Para acessar o relatório:
Acesse a aba Ações no repositório do GitHub
Clique na execução desejada
Role até a seção Artefatos no final da página
Baixe o arquivo `relatorio-html-testes`
Extraia o ZIP e abra o arquivo `relatorio.html` no navegador
O relatório fica disponível por 30 dias após cada execução.

Como Rodar Localmente
Instalar as dependências:
```bash
pip install -r requirements.txt
```
Executar os testes:
```bash
pytest test_calculadora.py -v
```
Executar com geração de relatório HTML:
```bash
pytest test_calculadora.py -v --html=relatorio.html --self-contained-html
```

Conceitos Aplicados
Integração Contínua (CI): prática de executar testes automaticamente
a cada mudança no código, garantindo que nada quebre sem ser detectado.
Workflow: arquivo YAML localizado em `.github/workflows/` que define
todos os passos que a pipeline deve executar.
Jobs e Steps: um job é um conjunto de steps (passos). Cada step executa
uma ação específica, como instalar dependências ou rodar os testes.
Artifacts (Artefatos): arquivos gerados durante a execução da pipeline
que ficam salvos no GitHub para download posterior. Neste projeto, o
relatório HTML dos testes é salvo como artefato.
Cron: expressão de agendamento usada para definir quando a pipeline
deve rodar automaticamente. O formato `0 11 * * *` significa "todo dia
às 11h UTC", que equivale às 08h no horário de Brasília.
workflow_dispatch: gatilho que permite executar a pipeline manualmente
pela interface do GitHub, sem precisar fazer um push de código.
Push trigger: gatilho que dispara a pipeline automaticamente sempre
que um commit é enviado para a branch `main`.

Evidência de Execução
Pipeline executada com sucesso na aba Ações do repositório, com todos os
steps concluídos e relatório salvo como artefato.
Repositório: https://github.com/Caroldica/meu-projeto-qa
