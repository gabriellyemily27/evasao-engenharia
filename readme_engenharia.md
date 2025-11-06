# Análise de Evasão em Cursos de Engenharia em São Paulo

Este projeto apresenta uma análise detalhada sobre a evasão em cursos de engenharia no estado de São Paulo. Utilizando dados de ingressantes e concluintes em cada curso, foram gerados insights sobre padrões de abandono e retenção, além de identificar as cidades com maior demanda por esses cursos.

## Objetivos da Análise

* Comparar o número de ingressantes e concluintes em cada curso de engenharia.
* Calcular a taxa de evasão por curso e por município.
* Identificar padrões de abandono e retenção nos diferentes cursos.
* Mapear as cidades de São Paulo com maior concentração de estudantes em cursos de engenharia.
* Gerar gráficos e relatórios que facilitem a visualização dos dados e dos insights.

## Estrutura do Repositório

* `data/`: Bases de dados utilizadas na análise.
* `notebooks/`: Notebooks Jupyter contendo todo o código e análises.
* `images/`: Gráficos e imagens geradas a partir da análise.
* `README.md`: Descrição do projeto, objetivos e instruções de uso.
* `requirements.txt`: Lista de bibliotecas Python necessárias para rodar o projeto.

## Como Executar

Para reproduzir esta análise em seu ambiente local, siga os passos abaixo:

1. **Clone o repositório:**

```bash
git clone https://github.com/seu_usuario/nome_do_repositorio.git
cd nome_do_repositorio
```

2. **Crie e ative um ambiente virtual (recomendado):**

```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS/Linux
python3 -m venv venv
source venv/bin/activate
```

3. **Instale as dependências:**

```bash
pip install -r requirements.txt
```

> Caso não tenha o arquivo `requirements.txt`, instale manualmente as principais bibliotecas utilizadas:

```bash
pip install pandas matplotlib seaborn jupyter
```

4. **Abra o Jupyter Notebook:**

```bash
jupyter notebook
```

> Isso abrirá o navegador com a interface do Jupyter. Navegue até a pasta `notebooks` e abra `analise.ipynb`.

5. **Execute as células do notebook:**

* Comece do topo até o final, garantindo que os dados da pasta `data/` estejam no caminho correto.
* Os gráficos e imagens serão salvos automaticamente na pasta `images/`.

6. **Visualize os resultados:**

* Todos os gráficos e análises estarão no notebook e também podem ser encontrados na pasta `images/`.

7. **Encerrando:**

* Para sair do Jupyter, feche o navegador e pressione `Ctrl+C` no terminal para interromper o servidor.

## Autor

Gaby – [LinkedIn](https://www.linkedin.com/in/gabriellyemily)
