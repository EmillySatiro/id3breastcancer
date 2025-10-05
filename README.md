# ID3 Breast Cancer Classification

## 🎯 Objetivo
Este projeto tem como objetivo classificar tumores de mama como **benignos** ou **malignos** utilizando o algoritmo **ID3** (Decision Tree com critério de entropia), aplicando validações de desempenho para avaliar a robustez do modelo. O trabalho foi realizado como parte da disciplina **Tópicos Especiais em Computação** do curso de Bacharelado em Sistemas e Informação na **Universidade Federal do Piauí (UFPI) – Campus Picos**.


## 📚 Dataset
O dataset utilizado é o **Breast Cancer Wisconsin (Diagnostic) Data Set**, disponível no **UCI Machine Learning Repository**:

- [Link do dataset](https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic)

O conjunto contém **569 amostras** de tumores de mama com **30 atributos** relacionados a medidas morfológicas das células (como raio, textura, perímetro, área, suavidade, entre outros) e uma coluna de diagnóstico (`diagnosis`) indicando se o tumor é **benigno (B)** ou **maligno (M)**.

## 📝 Estrutura do repositório

```
.
id3breastcancer/
│
├─ Dataset/ # Arquivo CSV do dataset
├─ results/ # Gráficos, métricas e arquivos de saída
├─ main.ipynb # Notebook com todo o código e análises
└─ README.md # Este arquivo
```

## ⚙️ Pré-requisitos
Para executar o projeto, é necessário ter instalado:

- Python >= 3.8
- Bibliotecas Python:
  - pandas
  - numpy
  - matplotlib
  - seaborn
  - scikit-learn

Instalação via pip:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```
Observação: Para visualizar a árvore de decisão com Graphviz, instale o Graphviz no sistema operacional:
```
sudo apt update
sudo apt install graphviz
```
## 🖥️ Como executar
Clone o repositório: 
```
git clone https://github.com/EmillySatiro/id3breastcancer.git
cd id3breastcancer
```
Abra o notebook main.ipynb no Jupyter:

Clone o repositório: 
```
jupyter notebook
```
Execute célula por célula seguindo a ordem do notebook.

## 📝 Referências
UCI Machine Learning Repository: Breast Cancer Wisconsin (Diagnostic) Data Set
- [Link do dataset] (https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic)
- [Scikit-learn Decision Tree:] (https://scikit-learn.org/stable/modules/tree.html)
