# 🎬 Sistema Especialista em Filmes

Um sistema desenvolvido em **Prolog** para organizar e consultar uma base de conhecimento com 100 filmes lançados entre 2000 e 2026. O projeto permite visualizar diferentes recortes do ranking e pesquisar filmes por nome, posição, nota mínima, ano, gênero e duração, por meio de uma interface interativa no terminal.

---

## 📊 Critérios de Avaliação do Top 100

O projeto utiliza uma seleção de 100 filmes, considerando avaliações do público, popularidade e reconhecimento internacional como referências para a composição do ranking.

O objetivo é manter uma base de conhecimento estruturada e permitir que o usuário explore o catálogo por diferentes critérios.

---

## 🏆 Metodologia de Avaliação

A metodologia proposta combina quatro critérios, cada um com um peso específico na composição de uma futura pontuação final.

| Plataforma / Critério                  |     Peso |
| -------------------------------------- | -------: |
| Letterboxd — Nota média                |      40% |
| IMDb — Nota média                      |      30% |
| IMDb — Quantidade de votos             |      20% |
| Rotten Tomatoes — Aprovação do público |      10% |
| **Total**                              | **100%** |

### 1. Letterboxd — 40%

Utilizado para avaliar a recepção dos filmes pela comunidade cinéfila.

São considerados:

- Nota média atribuída pelos usuários.
- Reconhecimento e popularidade na comunidade.
- Participação dos usuários nas avaliações.

### 2. IMDb — Nota média — 30%

Utilizado como indicador da avaliação geral dos filmes pelo público.

São considerados:

- Nota média dos usuários.
- Reconhecimento internacional.
- Consistência das avaliações.

### 3. IMDb — Quantidade de votos — 20%

Utilizado como indicador de popularidade e alcance dos filmes.

São considerados:

- Número total de avaliações.
- Volume de participação do público.
- Relevância em relação a outros filmes.

Esse critério ajuda a diferenciar filmes com notas semelhantes, mas com quantidades de avaliações muito diferentes.

### 4. Rotten Tomatoes — Aprovação do público — 10%

Utilizado como critério complementar para analisar a aceitação popular. É considerada a porcentagem de avaliações positivas atribuídas pelos espectadores (*Audience Score*).

---

## 🧮 Cálculo da Pontuação

A proposta é utilizar uma pontuação ponderada, na qual cada critério representa uma parte da nota final.

**Fórmula conceitual:**

```text
Pontuação Final =
(Nota Letterboxd × 0,40) +
(Nota IMDb × 0,30) +
(Índice de Votos IMDb × 0,20) +
(Nota Rotten Tomatoes × 0,10)
```

Para realizar o cálculo corretamente, todos os critérios deverão ser convertidos para uma escala comum, preferencialmente de 0 a 10.

**Observação:** a quantidade de votos do IMDb deverá ser normalizada antes de entrar na fórmula. Não se deve utilizar diretamente o número bruto de votos, pois ele possui uma escala diferente das notas.

---

## 🗂️ Estrutura dos Dados em Prolog

Os filmes são armazenados na base de conhecimento utilizando o predicado `filme/7`, que possui sete argumentos:

```prolog
filme(
    Posicao,
    Nome,
    Generos,
    Ano,
    Nota,
    Duracao,
    Sinopse
).
```

### Descrição dos atributos

| Atributo | Descrição                         |
| -------- | --------------------------------- |
| Posicao  | Classificação do filme no Top 100 |
| Nome     | Título do filme                   |
| Generos  | Lista de gêneros cinematográficos |
| Ano      | Ano de lançamento                 |
| Nota     | Nota de avaliação do IMDb         |
| Duracao  | Duração do filme                  |
| Sinopse  | Resumo da história                |

### Exemplo de cadastro

Cada filme é representado por um fato. Os gêneros são armazenados como uma lista de átomos, e os textos são escritos entre aspas simples quando necessário.

```prolog
% 45
filme(45, 'Harry Potter e o Prisioneiro de Azkaban',
      [aventura, fantasia, misterio],
      2004,
      7.9,
      '2h 22min',
      'Harry retorna a Hogwarts e descobre que um perigoso prisioneiro escapou de Azkaban e parece estar procurando por ele.').
```

### Avaliações ou durações não informadas

Quando uma nota ainda não estiver disponível, é utilizado um átomo vazio (`''`) no lugar do valor numérico. Para durações ainda não confirmadas, a base utiliza o texto `'A confirmar'`.

Exemplo:

```prolog
% 9
filme(9, 'Odisseia',
      [aventura, drama, fantasia],
      2026,
      '',
      'A confirmar',
      'Ulisses enfrenta uma longa jornada repleta de desafios mitológicos para retornar ao seu lar após a Guerra de Troia.').
```

A nota vazia permite diferenciar uma avaliação pendente de uma nota numérica. Nas pesquisas por nota mínima, o sistema verifica se a nota é numérica antes de compará-la. Filmes com nota pendente, portanto, não entram nesse tipo de resultado.

---

## 🔎 Consultas e Funcionalidades

O sistema possui predicados que consultam a base de conhecimento e apresentam os resultados no terminal.

### Funcionalidades disponíveis

| Funcionalidade | Descrição |
| -------------- | --------- |
| Visualizar Top 100 | Exibe os 100 filmes cadastrados, em ordem de posição. |
| Visualizar Top 50 | Exibe os 50 primeiros filmes. |
| Visualizar Top 10 | Exibe os 10 primeiros filmes. |
| Visualizar Top 5 | Exibe os 5 primeiros filmes. |
| Pesquisar por nome | Localiza filmes pelo nome completo ou por parte do título. |
| Pesquisar por posição | Consulta diretamente um filme pela posição no ranking. |
| Pesquisar por nota mínima | Exibe filmes com nota IMDb igual ou superior à nota informada. |
| Pesquisar por ano | Localiza filmes de um determinado ano de lançamento. |
| Pesquisar por gênero | Exibe filmes que possuem o gênero informado. |
| Pesquisar por duração | Filtra os filmes de acordo com a classificação de duração. |

### Classificação por duração

A pesquisa por duração utiliza três categorias:

| Categoria | Regra aplicada |
| --------- | -------------- |
| Curto | Menos de 2 horas. |
| Médio | De 2 horas até 2h29min. |
| Longo | 2h30min ou mais. |

Filmes cuja duração está como `'A confirmar'` não podem ser classificados até que esse dado seja preenchido.

### Principais predicados

| Predicado | Responsabilidade |
| --------- | ---------------- |
| `buscar_por_posicao/1` | Busca e exibe um filme pela posição no ranking. |
| `mostrar_nota/1` | Exibe a nota IMDb ou informa que ela ainda não foi cadastrada. |
| `mostrar_filme/7` | Apresenta os dados completos de um filme. |
| `mostrar_top/1` | Exibe a quantidade de filmes solicitada do ranking. |
| `pesquisar_nome/0` | Pesquisa por título ou parte do título. |
| `pesquisar_posicao/0` | Solicita uma posição e consulta o filme correspondente. |
| `pesquisar_nota/0` | Pesquisa filmes por nota mínima. |
| `pesquisar_ano/0` | Pesquisa filmes pelo ano de lançamento. |
| `pesquisar_genero/0` | Pesquisa filmes por gênero. |
| `classificar_duracao/2` | Determina a categoria de duração de um filme. |
| `pesquisar_duracao/0` | Pesquisa filmes por categoria de duração. |
| `menu_pesquisa/0` | Exibe e controla o submenu de pesquisas. |
| `menu/0` | Exibe e controla o menu principal. |
| `iniciar/0` | Apresenta a inicialização do sistema e chama o menu principal. |

### Exemplos de consultas diretas

Também é possível consultar os fatos diretamente no interpretador Prolog.

**Consultar os dados do filme da posição 45:**

```prolog
?- filme(45, Nome, Generos, Ano, Nota, Duracao, Sinopse).
```

**Consultar somente o título do filme da posição 50:**

```prolog
?- filme(50, Nome, _, _, _, _, _).
```

**Percorrer os filmes cadastrados:**

```prolog
?- filme(Posicao, Nome, _, _, _, _, _).
```

---

## 💻 Interface do Terminal

O projeto possui uma interface de linha de comando (*Command Line Interface — CLI*) com um menu principal e um submenu de pesquisas.

### Menu principal

```text
==========================================
       SISTEMA ESPECIALISTA EM FILMES
==========================================
Bem-vindo ao catalogo cinematografico!

========== MENU PRINCIPAL ==========
[1] Ver Top 100 filmes
[2] Ver Top 50 filmes
[3] Ver Top 10 filmes
[4] Ver Top 5 filmes
[5] Pesquisar filmes
[0] Sair do sistema
```

### Menu de pesquisa

```text
========== MENU DE PESQUISA ==========
[1] Pesquisar por nome
[2] Pesquisar por posicao no ranking
[3] Pesquisar por nota minima
[4] Pesquisar por ano
[5] Pesquisar por genero
[6] Pesquisar por duracao
[0] Voltar ao menu principal
```

---

## ⚙️ Como Executar o Projeto

### 1. Pré-requisitos

- [SWI-Prolog](https://www.swi-prolog.org/) instalado.
- Arquivo `sistema_filmes.pl` salvo no computador.

### 2. Abrir o projeto

Abra o terminal na pasta em que está localizado o arquivo `sistema_filmes.pl`.

### 3. Iniciar o SWI-Prolog com o arquivo

Execute o comando:

```bash
swipl -s sistema_filmes.pl
```

### 4. Iniciar o sistema

Quando o interpretador Prolog abrir, execute:

```prolog
?- iniciar.
```

O menu principal será apresentado no terminal. A partir dele, basta digitar a opção desejada.

**Importante:** as entradas são lidas com `read/1`, portanto é necessário finalizar cada valor digitado com um ponto (`.`). Exemplos:

- Posição: `45.`
- Ano: `2019.`
- Nota mínima: `8.0.`
- Gênero: `acao.`
- Nome com mais de uma palavra: `'harry potter'.`

Na pesquisa por nome, é possível informar apenas parte do título. A comparação desconsidera diferenças entre letras maiúsculas e minúsculas.

---

## 🚀 Melhorias Futuras

O projeto pode evoluir com a implementação de novos recursos, ampliando as possibilidades de consulta e recomendação. Entre as melhorias planejadas estão:

- Implementar o cálculo automático da pontuação final com os pesos propostos.
- Armazenar separadamente as avaliações do Letterboxd, IMDb e Rotten Tomatoes.
- Registrar e normalizar a quantidade de votos do IMDb.
- Atualizar automaticamente a posição dos filmes de acordo com a pontuação calculada.
- Desenvolver recomendações personalizadas com base nas preferências do usuário.
- Integrar APIs externas para consultar e atualizar informações dos filmes.
- Criar uma interface gráfica ou uma aplicação web.

---

## ⚠️ Observações

- Os pesos apresentados representam a metodologia proposta para o projeto; o cálculo ponderado ainda não está implementado no código atual.
- A classificação atual é uma seleção editorial e não o resultado de um cálculo estatístico efetivamente aplicado aos 100 filmes.
- A nota armazenada no atributo `Nota` corresponde à avaliação IMDb cadastrada, e não à pontuação final composta pela metodologia proposta.
- As notas podem mudar ao longo do tempo e devem ser conferidas nas respectivas plataformas.
- Filmes com nota ou duração pendente permanecem cadastrados, mas não participam de pesquisas que dependam desses valores numéricos ou da classificação de duração.
- A posição dos filmes está cadastrada manualmente na versão atual do sistema.
- A base de conhecimento é estática: o projeto não utiliza banco de dados externo nem integração com APIs nesta versão.

---

## 🔗 Fontes de Referência

- [Letterboxd](https://letterboxd.com/)
- [IMDb](https://www.imdb.com/)
- [Rotten Tomatoes](https://www.rottentomatoes.com/)
- [SWI-Prolog](https://www.swi-prolog.org/)

---

**Projeto acadêmico — Sistema Especialista em Filmes**

Desenvolvido utilizando a linguagem de programação **Prolog**, com o interpretador **SWI-Prolog**.
