# 🚗 Wexp - Previsão de Preços de Corridas

## 📋 Sobre o Projeto
Este é um projeto de Machine Learning desenvolvido de forma ágil para prever o preço de corridas de aplicativo. O sistema cria estimativas para três categorias de serviço: **UberX, Uber Comfort e Uber Black**. 

O modelo é alimentado por dados históricos de viagens, estimativas de tempo e distância, e características dos veículos, operando sob uma regra rigorosa de não utilizar o preço real final para evitar o vazamento de dados (Data Leakage).

## 🎯 Objetivos
* **Ingestão de Dados:** Processamento de grandes volumes de dados (tabelas de até 2.5GB).
* **Limpeza e Segurança:** Remoção total de dados sensíveis (PII) como nomes, telefones e placas.
* **Feature Engineering:** Criação de variáveis inteligentes, como o cruzamento de preços entre categorias.
* **Modelagem Preditiva:** Treinamento de 3 modelos independentes utilizando algoritmos avançados de regressão.

## 🛠️ Ferramentas e Bibliotecas Utilizadas
* **Linguagem:** Python
* **Manipulação de Dados:** Pandas (leitura em lotes / *chunksize*)
* **Machine Learning:** Scikit-Learn
* **Visualização:** Matplotlib / Seaborn

## 🗓️ Cronograma e Metodologia
O projeto foi desenvolvido utilizando a metodologia Ágil (Scrum), dividido em 4 Sprints:
* **Sprint 1:** Setup, Ingestão de grandes arquivos e Análise Exploratória (EDA).
* **Sprint 2:** Engenharia de Variáveis (Feature Engineering).
* **Sprint 3:** Treinamento, Teste e Otimização da Inteligência Artificial.
* **Sprint 4:** Avaliação Final, Geração de Métricas e Documentação.

## ⚠️ Regra de Negócio Crítica
O campo `price` da tabela original `ride` representa o preço pago pelo usuário e **não é utilizado como variável de entrada** nos modelos, garantindo a integridade do desafio preditivo.
