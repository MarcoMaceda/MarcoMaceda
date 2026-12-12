# 🗡️ O Caminho Mais Rápido por Hyrule

> Adaptação do **Problem Set 2 (*Fastest Way to Get Around MIT*)** para a unidade curricular de **Introdução ao Pensamento Computacional e Ciência de Dados** (UTAD).

Em vez do campus do MIT, este projeto modela o reino de **Hyrule**, do jogo *The Legend of Zelda: Breath of the Wild*. Os **120 santuários (*Shrines*)** funcionam como nós de um grafo dirigido e o objetivo é encontrar a rota mais curta entre dois pontos, limitando a exposição ao perigo ao longo do percurso.

![Grafo dos Santuários de Hyrule](graph.png)

---

## 📋 Índice
- [Sobre o Projeto](#-sobre-o-projeto)
- [Estrutura do Repositório](#-estrutura-do-repositório)
- [Pré-requisitos e Instalação](#-pré-requisitos-e-instalação)
- [Como Executar](#-como-executar)
- [Modelação e Algoritmos](#-modelação-e-algoritmos)
- [Resultados de Exemplo](#-resultados-de-exemplo)
- [Autores](#-autores)

---

## 🎯 Sobre o Projeto

No problema original do MIT, procura-se o caminho mais curto entre dois edifícios respeitando um limite de distância percorrida no exterior. Nesta adaptação:
* **Nós (`120`):** Os 120 santuários de *Breath of the Wild*.
* **Arestas Dirigidas (`233`):** Ligações unidirecionais entre santuários vizinhos, garantindo que o grafo é fortemente conexo (existe sempre um caminho entre quaisquer dois santuários).
* **Pesos das Arestas:**
  1. **Distância (`distance`):** Distância euclidiana em píxeis sobre o mapa.
  2. **Nível de Perigo (`danger_level`):** Inteiro (`0`, `1` ou `2`) correspondente ao número de extremos da aresta situados em regiões perigosas (*Ridgeland, Tabantha, Hebra, Wasteland, Eldin, Central, Faron*).

---

## 📁 Estrutura do Repositório

```text
├── data/
│   ├── botw_map.jpg          # Imagem base do mapa de Hyrule
│   ├── edges.csv             # Arestas dirigidas (from, to, distance, danger_level)
│   └── shrines.csv           # Metadados dos 120 santuários (id, name, region, x, y)
├── extract/
│   ├── scrape_shrines.py     # Extração da lista de santuários e regiões (Thonky.com)
│   ├── mark_shrines.py       # Ferramenta interativa para marcar coordenadas (x, y) no mapa
│   ├── edges_creator.py      # Geração do grafo fortemente conexo e cálculo de pesos
│   └── show_map.py           # Visualização completa do grafo sobre o mapa
├── graph.py                  # Estruturas de dados (Node, Edge, WeightedEdge, Digraph) e testes
├── ps2.py                    # Solução base (load_map, get_best_path, directed_dfs)
├── rota_hyrule.py            # Aplicação principal: compara rotas e gera visualização
├── graph.png                 # Visualização pré-gerada do grafo completo
└── README.md                 # Documentação do projeto
```

*(Nota: Recomenda-se adicionar `.venv/` e `__pycache__/` ao ficheiro `.gitignore` antes de fazer push para o Git).*

---

## ⚙️ Pré-requisitos e Instalação

1. **Clonar o repositório:**
   ```bash
   git clone <url-do-teu-repositorio>
   cd <nome-da-pasta>
   ```

2. **Criar e ativar um ambiente virtual (opcional, mas recomendado):**
   ```bash
   python -m venv .venv
   # No Windows:
   .venv\Scripts\activate
   # No Linux/macOS:
   source .venv/bin/activate
   ```

3. **Instalar as dependências:**
   O núcleo do algoritmo usa apenas a biblioteca padrão do Python, mas a visualização requer o `matplotlib` (e `requests`/`beautifulsoup4` caso pretendas correr os scripts de extração):
   ```bash
   pip install matplotlib
   ```

---

## 🚀 Como Executar

### 1. Correr os testes unitários das estruturas de dados
Valida a implementação de `WeightedEdge` e `Digraph`:
```bash
python graph.py
```

### 2. Comparar rotas e visualizar no mapa (`rota_hyrule.py`)
O programa principal calcula a **Rota Mais Rápida** (sem restrições de perigo) e a **Rota Mais Rápida e Segura** (minimiza o perigo através de pesquisa binária e, dentro desse limite, minimiza a distância):

```bash
# Sortear um par aleatório de santuários
python rota_hyrule.py

# Sortear pares até encontrar um caso em que as duas rotas sejam diferentes
python rota_hyrule.py --different

# Reproduzir um sorteio específico com semente (seed)
python rota_hyrule.py --seed 7

# Escolher manualmente o santuário de partida e de destino (por ID)
python rota_hyrule.py --start 33 --end 16

# Guardar a imagem resultante em vez de apenas mostrar no ecrã
python rota_hyrule.py --start 33 --end 16 --save rota.png
```

---

## 🧠 Modelação e Algoritmos

* **Pesquisa em Profundidade com Poda (`get_best_path` / `directed_dfs`):**
  Explora recursivamente os caminhos possíveis no grafo dirigido evitando ciclos (não revisita nós já presentes no caminho atual) e aplicando poda (*branch-and-bound*) sempre que o perigo acumulado ultrapassa o limite permitido ou a distância acumulada iguala/supera a melhor solução já encontrada.
* **Pesquisa Binária para Segurança Máxima (`fastest_safest_path`):**
  Como o perigo total é um número inteiro limitado superiormente pelo perigo da rota mais rápida, o programa aplica pesquisa binária sobre o parâmetro `max_danger` para descobrir o menor nível de perigo possível entre dois santuários.

---

## 📊 Resultados de Exemplo

| Partida $\rightarrow$ Destino | Tipo de Rota | Passos | Distância (px) | Nível de Perigo |
| :--- | :--- | :---: | :---: | :---: |
| **Daag Chokah (33)** $\rightarrow$ **Tahno O'ah (16)** | Mais rápida | 24 | `2414.2` | `18` |
| **Daag Chokah (33)** $\rightarrow$ **Tahno O'ah (16)** | Mais rápida e segura | 29 | `2993.4` | `12` |
| **Monya Toma (31)** $\rightarrow$ **Rok Uwog (77)** | Ambas coincidem | 9 | `728.3` | `17` |

---

## 👥 Autores

* **Francisco Veiga** (`al82066`)
* **Marco Maceda** (`al66694`)

**Docentes:** Arsénio Monteiro dos Reis · Ricardo Rodrigues Nunes  
*Universidade de Trás-os-Montes e Alto Douro (UTAD)*