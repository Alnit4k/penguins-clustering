# 🐧 Clusterização de Espécies de Pinguins — K-Means

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1.x-F7931E?logo=scikitlearn&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-5.x-3F4F75?logo=plotly&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-Dataset-teal)
![Status](https://img.shields.io/badge/Status-Concluído-brightgreen)

---

## 📌 Sobre o Projeto

Aplicação do algoritmo de **K-Means** para clusterização de espécies de pinguins da Antártica com base em características físicas mensuráveis, sem uso de rótulos.

O projeto demonstra a versatilidade do K-Means além de casos clássicos de marketing e segmentação de clientes, aplicando-o a dados biológicos.

Este projeto é parte do **Módulo 33 – Modelos Avançados** do curso de Ciência de Dados da EBAC.

---

## 🎯 Objetivos

- Explorar e limpar o dataset `penguins` do Seaborn
- Remover variáveis categóricas e valores ausentes
- Visualizar possíveis agrupamentos via `pairplot`
- Padronizar os dados com `StandardScaler`
- Aplicar K-Means com `k=3` (número de espécies conhecidas)
- Comparar clusters com os centroides originais (desnormalizados)
- Visualizar os clusters em gráficos de dispersão interativos

---

## 📂 Estrutura do Repositório

```
penguins-clustering/
├── k_means_clusterizacao.ipynb   # Notebook principal
└── README.md
```

> O dataset é carregado diretamente via `seaborn.load_dataset('penguins')`, sem necessidade de CSV externo.

---

## 🔍 Dataset — Penguins (Palmer Station, Antártica)

| Feature             | Descrição                              |
|---------------------|----------------------------------------|
| `bill_length_mm`    | Comprimento do bico (mm)               |
| `bill_depth_mm`     | Profundidade do bico (mm)              |
| `flipper_length_mm` | Comprimento da barbatana (mm)          |
| `body_mass_g`       | Massa corporal (g)                     |
| `species` *(removida)* | Espécie real — não usada no modelo  |

**Espécies presentes:** Adelie, Chinstrap e Gentoo

---

## 🔬 Etapas do Projeto

### 1. Limpeza
- Remoção de linhas com valores nulos (`dropna`)
- Remoção de colunas categóricas (`species`, `island`, `sex`, `year`)

### 2. Análise Visual Prévia
O `pairplot` revelou entre 2 e 3 agrupamentos visuais, alinhado com as 3 espécies do dataset.

### 3. Padronização
```python
scaler = StandardScaler()
penguins_padronizado = scaler.fit_transform(penguins)
```

### 4. K-Means (k=3)
```python
kmeans = KMeans(n_clusters=3, n_init=10, random_state=42)
kmeans.fit(penguins_padronizado)
```

### 5. Visualização dos Clusters

**Gráfico 1:** `bill_length_mm` × `bill_depth_mm`  
**Gráfico 2:** `flipper_length_mm` × `body_mass_g`

Os centroides foram desnormalizados para interpretação no espaço original dos dados.

---

## 📊 Insights

- O K-Means com `k=3` conseguiu separar os pinguins em grupos fisicamente distintos
- Pinguins **Gentoo** se destacam por maior massa corporal e barbatanas mais longas
- **Chinstrap** e **Adelie** apresentam mais sobreposição no bico, mas se separam bem por massa e barbatana
- O pairplot confirmou que `flipper_length_mm` e `body_mass_g` são as features com maior separabilidade entre espécies

---

## 🌍 Outras Aplicações de Clusterização

1. Classificação de astros no universo com base em luminosidade e comportamento espectral
2. Detecção de spam vs. não-spam em e-mails
3. Segmentação de pacientes em grupos de risco para diagnósticos médicos

---

## 🛠️ Tecnologias Utilizadas

| Biblioteca          | Uso                                     |
|---------------------|-----------------------------------------|
| `seaborn`           | Carregamento do dataset + pairplot      |
| `sklearn.cluster`   | KMeans                                  |
| `sklearn.preprocessing` | StandardScaler                      |
| `plotly.express`    | Gráficos de dispersão interativos       |
| `pandas`            | Manipulação de dados                    |

---

## ▶️ Como Executar

```bash
git clone https://github.com/Alnit4k/penguins-clustering.git
cd penguins-clustering

pip install pandas seaborn scikit-learn plotly

jupyter notebook
```

---

## 👤 Autor

**Misael** — Estudante de Ciência de Dados pela EBAC  
[GitHub](https://github.com/Alnit4k)
