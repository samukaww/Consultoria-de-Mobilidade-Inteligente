# **Consultoria de Mobilidade Inteligente 🚗💡**

Este repositório contém o projeto final da disciplina de Laboratório de Inteligência Artificial do CEFET-MG. O objetivo é fornecer um Sistema de Apoio à Decisão (SAD) que atua como uma consultoria financeira para a aquisição de veículos seminovos.

O sistema utiliza o algoritmo **Random Forest Regressor** para prever a desvalorização de veículos com base em dados históricos da Tabela FIPE e cruza essas informações com um modelo matemático de inflação de manutenção. O resultado é a otimização do **Custo Total de Propriedade (TCO)**, ranqueando as melhores opções de compra e indicando o momento ideal de revenda.

## **🛠️ Tecnologias Utilizadas**

* **Linguagem:** Python 3.8+  
* **Bibliotecas Principais:** \* pandas e numpy (Manipulação de dados)  
  * scikit-learn (Modelo de IA \- Random Forest)  
  * matplotlib (Visualização de dados)

## **⚙️ Como Reproduzir os Resultados**

Siga os passos abaixo para executar a Inteligência Artificial e gerar as análises gráficas localmente:

### **1\. Pré-requisitos**

Certifique-se de ter o Python instalado na sua máquina. Abra o terminal e instale as bibliotecas necessárias executando o seguinte comando:

pip install pandas numpy matplotlib scikit-learn

### **2\. Base de Dados (Tabela FIPE)**

O projeto utiliza um conjunto de dados públicos do Kaggle.

1. Acesse: [Tabela FIPE \- Histórico de Preços](https://www.kaggle.com/datasets/franckepeixoto/tabela-fipe)  
2. Faça o download do arquivo CSV.  
3. Extraia e renomeie o arquivo para **fipe.csv**.  
4. Coloque o arquivo fipe.csv no mesmo diretório do script Python.

### **3\. Execução**

No diretório onde estão localizados o arquivo .py (ou Jupyter Notebook) e o fipe.csv, rode o script.

Você pode alterar os parâmetros de orçamento diretamente nas variáveis do código para testar novos cenários reais:

orcamento\_minimo \= 40000     \# Orçamento mínimo de compra  
orcamento\_maximo \= 60000     \# Orçamento máximo de compra  
limite\_tco\_anual \= 14000     \# Limite de gastos e depreciação aceitos por ano

### **4\. Entendendo as Saídas**

Ao finalizar o treinamento, o sistema exibirá no terminal a lista com o **Top 3 Melhores Opções** matemáticas que respeitam as suas regras de negócio.

Em seguida, ele irá gerar:

1. **Gráfico de Dispersão:** Para validação de erro da IA (Predição vs. Realidade).  
2. **Painel de Decisão Triplo:** Três gráficos mostrando o comportamento da Tabela FIPE (azul), o encarecimento da manutenção (vermelho) e a Curva em "U" do Custo Anual (verde), com uma linha dourada apontando exatamente em qual ano você deve vender o carro.

## **👨‍💻 Autor**

* **Aluno:** Samuel Windsor Pinto  
* **Instituição:** Centro Federal de Educação Tecnológica de Minas Gerais (CEFET-MG)  
* **Disciplina:** Tópicos Especiais em Computação Aplicada