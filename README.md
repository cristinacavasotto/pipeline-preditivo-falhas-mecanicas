# Pipeline Preditivo de Falhas Mecânicas (Industria 4.0)

## Descrição
O **Pipeline Preditivo de Falhas Mecânicas** é um projeto desenvolvido em Python para análise de dados industriais e previsão de quebras de equipamentos. Através de um dataset contendo leituras de sensores (temperatura, torque, rotação e desgaste), o sistema aplica técnicas de Machine Learning para prever se uma máquina falhará (`Falha = 1`) ou operará normalmente (`Falha = 0`), permitindo a manutenção preventiva.

## Integrante
Maria Cristina Cavasotto Botao

## Objetivos do Projeto
- Realizar a leitura e Análise Exploratória (EDA) de uma base histórica de sensores.
- Identificar e tratar dados ausentes (imputação por mediana) e analisar outliers.
- Criar campos derivados (Feature Engineering) para melhorar a predição.
- Prevenir o vazamento de dados (Data Leakage) excluindo colunas de causas específicas e identificadores.
- Balancear os dados de treino (SMOTE) para lidar com a raridade de falhas.
- Treinar e ajustar os modelos KNN e Árvore de Decisão para evitar Overfitting.
- Exportar o veredito e as métricas de acurácia para tomada de decisão.

### Estrutura do Projeto

pipeline-preditivo-falhas-mecanicas/

│
├── data/
│   └── manutencao_preditiva.csv
├── README.md
├── requirements.txt
└── projeto_ia_analise_preditiva.ipynb

## Arquivos
projeto_ia_analise_preditiva.ipynb

Notebook principal responsável por executar todas as etapas do pipeline de Ciência de Dados:

Análise Exploratória (EDA).

Limpeza e Tratamento.

Feature Engineering.

Divisão e Balanceamento dos Dados.

Escalonamento de Variáveis (StandardScaler).

Ajuste de Parâmetros e Combate ao Overfitting.

Avaliação da Acurácia e Veredito Final.

## Funcionalidades Implementadas
Análise Exploratória (EDA)
O sistema gera estatísticas descritivas e gráficos (histogramas, gráfico de barras do target e mapa de calor) para compreender o comportamento dos sensores e comprovar o desbalanceamento da variável alvo.

## Limpeza de Dados
Durante a etapa de limpeza:

Verificação de registros duplicados.

Valores nulos identificados e preenchidos com a Mediana (justificativa técnica: resistência a distorções por outliers).

Análise visual de valores extremos via Boxplot.

## Campos Derivados
É criado o campo:

potencia (gerado pela multiplicação entre velocidade_rotacao_rpm e torque_nm).

## Machine Learning e Métricas
O projeto aplica:

Codificação de variáveis categóricas (LabelEncoder).

Balanceamento com SMOTE (apenas no treino).

Modelagem com KNN (escalonado) e Árvore de Decisão (não escalonada).

Avaliação de Acurácia no treino e no teste, além de Recall e Matriz de Confusão.

### Como Executar
Instale as dependências necessárias:

bash
pip install -r requirements.txt
Execute o notebook projeto_ia_analise_preditiva.ipynb no Google Colab, Jupyter ou VS Code, rodando as células na ordem apresentada.

## Saída Esperada
Ao final da execução, o modelo exibirá as métricas comparativas entre os dois algoritmos e o veredito final, semelhante a:

text
================================================== RESUMO EXECUTIVO
Baseline (chutar sempre 'sem falha'): 0.9665

--- Desempenho do KNN (K=5) ---
Acurácia Treino: 0.9421 | Acurácia Teste: 0.9532
Recall Falha: 0.5820

--- Desempenho da Árvore (Depth=5) ---
Acurácia Treino: 0.9610 | Acurácia Teste: 0.9650
Recall Falha: 0.7100

--- Veredito Final ---
A Árvore de Decisão apresentou o melhor desempenho geral e deve ser adotada.
Projeto executado com sucesso!
