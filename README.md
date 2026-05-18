# Duelo SVM: Análise Comparativa de Máquinas de Vetores de Suporte

**Este é um projeto de análise comparativa que investiga o desempenho e comportamento de diferentes implementações e configurações de Máquinas de Vetores de Suporte (Support Vector Machines - SVM) em problemas de classificação. O projeto apresenta um pipeline completo de análise explorando kernels diferentes, hiperparâmetros variados e métricas de desempenho para identificar qual abordagem oferece os melhores resultados em diferentes cenários de dados.**

## 🛠️ Tecnologias e Bibliotecas Utilizadas

| Biblioteca/Ferramenta | Versão | Propósito | Badge |
|---|---|---|---|
| Scikit-Learn | `1.6.1` | Modelagem SVM e métricas de avaliação | ![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.6.1-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white) |
| Pandas | `2.2.3` | Manipulação e análise de dados | ![Pandas](https://img.shields.io/badge/Pandas-2.2.3-150458?style=for-the-badge&logo=pandas&logoColor=white) |
| NumPy | `1.26.0` | Computação numérica e arrays | ![NumPy](https://img.shields.io/badge/NumPy-1.26.0-013243?style=for-the-badge&logo=numpy&logoColor=white) |
| Matplotlib | `3.10.0` | Criação de gráficos e visualizações | ![Matplotlib](https://img.shields.io/badge/Matplotlib-3.10.0-11557C?style=for-the-badge&logo=plotly&logoColor=white) |
| Seaborn | `0.13.2` | Visualização estatística de dados | ![Seaborn](https://img.shields.io/badge/Seaborn-0.13.2-3776AB?style=for-the-badge&logo=python&logoColor=white) |
| Plotly | `6.0.0` | Visualizações interativas | ![Plotly](https://img.shields.io/badge/Plotly-6.0.0-3F4F75?style=for-the-badge&logo=plotly&logoColor=white) |
| GridSearchCV | `1.6.1` | Otimização de hiperparâmetros | ![GridSearchCV](https://img.shields.io/badge/GridSearchCV-1.6.1-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white) |
| Python | `3.12` | Linguagem principal do projeto | ![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white) |

## 📊 Objetivos do Projeto

1. **Comparar kernels diferentes** - Explorar comportamento de kernels linear, RBF, polinomial e sigmoid
2. **Otimizar hiperparâmetros** - Encontrar configurações ideais de C, gamma e grau
3. **Avaliar desempenho** - Usar múltiplas métricas (acurácia, precisão, recall, F1)
4. **Identificar padrões** - Determinar qual abordagem é melhor para diferentes tipos de dados
5. **Visualizar resultados** - Gerar gráficos comparativos e matrizes de confusão

## 🔍 Desenvolvimento do Projeto

### 1 - Importação de Bibliotecas e Carregamento de Dados

* Importação de todas as bibliotecas necessárias para o projeto
* Carregamento e exploração do dataset
* Análise das dimensões e estrutura dos dados

### 2 - Análise Exploratória Inicial (EDA)

* Verificação de dimensões (linhas e colunas)
* Inspeção dos tipos de dados
* Identificação de valores únicos por variável
* Verificação de valores ausentes (missing values)
* Análise de distribuição de classes

### 3 - Pré-processamento de Dados

* Tratamento de dados ausentes
* Detecção e tratamento de outliers
* Codificação de variáveis categóricas
* Padronização das variáveis numéricas (scaling)
* Divisão em conjuntos de treino e teste

### 4 - Treinamento de Modelos SVM

#### Kernels Testados:
* **Linear**: Para problemas linearmente separáveis
* **RBF (Radial Basis Function)**: Para problemas não-lineares complexos
* **Polinomial**: Para capturar relações polinomiais
* **Sigmoid**: Aproximação de rede neural

#### Processo:
* Treinamento com diferentes kernels
* Ajuste de hiperparâmetros (C, gamma, degree)
* Validação cruzada para evitar overfitting
* Realização de previsões

### 5 - Avaliação e Comparação de Modelos

* Cálculo de métricas de desempenho:
  - Acurácia
  - Precisão
  - Recall (Sensibilidade)
  - F1-Score
  - Matriz de Confusão
  - Curva ROC-AUC

* Comparação visual entre kernels
* Análise de tempo de treinamento
* Identificação do melhor modelo

### 6 - Análise de Importância e Conclusões

* Visualização de suporte vectors
* Interpretação dos resultados
* Recomendações de uso para cada kernel
* Conclusões sobre qual SVM é mais adequado para o problema

## 📈 Estrutura do Projeto

```
DueloSVM/
├── README.md                              # Este arquivo
├── Duelo_SVM.ipynb                       # Notebook principal do projeto
├── dados/                                 # Diretório com dados (se aplicável)
│   └── dataset.csv                        # Arquivo de dados
└── resultados/                            # Gráficos e visualizações gerados
```

## 🚀 Como Executar

### Pré-requisitos
- Python 3.7+
- pip ou conda
- Jupyter Notebook

### Instalação

```bash
# Clone o repositório
git clone https://github.com/GrizzoHenrique/DueloSVM.git
cd DueloSVM

# Crie um ambiente virtual (recomendado)
python -m venv venv
source venv/bin/activate  # No Windows: venv\Scripts\activate

# Instale as dependências
pip install -r requirements.txt
```

### Execução

```bash
# Inicie o Jupyter Notebook
jupyter notebook

# Abra o arquivo "Duelo_SVM.ipynb" no navegador
# Execute as células sequencialmente (Shift + Enter)
```

## 💡 O que você obterá ao executar este projeto

- ✅ Comparação visual entre diferentes kernels SVM
- ✅ Matrizes de confusão e métricas de desempenho
- ✅ Gráficos interativos mostrando limites de decisão
- ✅ Análise de qual kernel funciona melhor para seus dados
- ✅ Tabelas comparativas de desempenho
- ✅ Recomendações práticas para aplicação em novos problemas

## 🎯 Insights sobre SVM

### Por que comparar diferentes kernels?

**Kernel Linear**: 
- ✓ Rápido e eficiente para dados linearmente separáveis
- ✗ Pode ser limitado em problemas complexos

**Kernel RBF**: 
- ✓ Excelente para a maioria dos problemas não-lineares
- ✓ Mais flexível e poderoso
- ✗ Mais lento para datasets grandes

**Kernel Polinomial**: 
- ✓ Bom para problemas com padrões polinomiais
- ✓ Intermediário em complexidade
- ✗ Sensível ao parâmetro "degree"

**Kernel Sigmoid**: 
- ✓ Pode capturar padrões complexos
- ✗ Menos estável e menos comum na prática

### Quando usar cada SVM?

| Situação | Melhor Kernel | Razão |
|----------|---------------|-------|
| Dados linearmente separáveis | Linear | Simplicidade e velocidade |
| Problema com poucos features | Linear | Evita overfitting |
| Dados complexos e não-lineares | RBF | Flexibilidade |
| Grande volume de dados | Linear ou RBF simples | Eficiência computacional |
| Dados com padrões polinomiais | Polinomial | Captura específica |

## 📝 Dependências

Crie um arquivo `requirements.txt` com:

```
pandas==2.2.3
numpy==1.26.0
scikit-learn==1.6.1
matplotlib==3.10.0
seaborn==0.13.2
plotly==6.0.0
jupyter==1.0.0
```

## 👨‍💻 Autor

**GrizzoHenrique**

Este projeto faz parte dos estudos contínuos em Machine Learning e análise comparativa de algoritmos de classificação.

## 📄 Licença

Este projeto está disponível sob licença MIT. Sinta-se livre para usar, modificar e distribuir conforme necessário.

## 🔗 Referências e Recursos

- [Documentação Scikit-Learn SVM](https://scikit-learn.org/stable/modules/svm.html)
- [Support Vector Machines - Explicação Completa](https://towardsdatascience.com/support-vector-machine-introduction-to-machine-learning-algorithms-934a444fca47)
- [Kernels em SVM - Guia Prático](https://en.wikipedia.org/wiki/Kernel_method)

---

**Última atualização:** 18 de maio de 2026

**Status:** ✅ Projeto Completo
