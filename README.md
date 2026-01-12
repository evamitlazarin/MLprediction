# 🍎 Projeto Python IA: Inteligência Artificial e Previsões

### Case: Score de Crédito dos Clientes

Modelo de Machine Learning para prever automaticamente o score de crédito de clientes de um banco, classificando-os em três categorias: **Ruim (Poor)**, **OK (Standard)** e **Bom (Good)**.

## 📋 Descrição

A partir de uma base com 100.000 registros de clientes e 25 colunas (idade, profissão, salário anual, número de empréstimos, dias de atraso, histórico de crédito, entre outros), o projeto treina e compara modelos de classificação para determinar a nota de crédito de novos clientes.

## 🛠️ Tecnologias

- Python 3.11
- pandas
- scikit-learn

## 📂 Estrutura

- `inicial.ipynb` — notebook inicial do projeto
- `MLprediction.ipynb` — pipeline completo de treino, avaliação e previsão
- `clientes.csv` — base de dados de treino
- `novos_clientes.csv` — clientes para previsão

## 🔄 Passo a passo

1. **Entender o desafio** — definir o score de crédito dos clientes.
2. **Importar a base de dados** com pandas.
3. **Preparar os dados** — codificar colunas de texto (profissão, mix de crédito e comportamento de pagamento) com `LabelEncoder`.
4. **Treinar a IA** — separar dados em treino/teste (70/30) e treinar dois modelos: `RandomForestClassifier` e `KNeighborsClassifier`.
5. **Escolher o melhor modelo** — comparar acurácia.
6. **Prever novos clientes** com o modelo escolhido.

## 📊 Resultados

| Modelo | Acurácia |
|--------|----------|
| Random Forest | ~0.83 |
| KNN | ~0.74 |

O **Random Forest** apresentou o melhor desempenho e foi escolhido para prever novos clientes.

## ▶️ Como executar

```bash
pip install pandas scikit-learn
```

Abra o `MLprediction.ipynb` em um ambiente Jupyter e execute as células em ordem.

---

**Autor:** I  
**Data:** 10 de Janeiro de 2026
