# 🎬 Sistema Especialista em Filmes

## 📊 Critérios de Avaliação do Top 100

O projeto utiliza uma seleção de 100 filmes lançados entre 2000 e 2026, considerando avaliações do público, popularidade e reconhecimento internacional.

O objetivo é construir uma base de conhecimento que permita ao sistema recomendar filmes de acordo com diferentes critérios, como gênero, ano de lançamento, nota e posição no ranking.

---

## 🏆 Metodologia de Avaliação

A metodologia proposta combina quatro critérios, cada um com um peso específico na composição da classificação.

| Plataforma / Critério | Peso |
|---|---:|
| Letterboxd — Nota média | 40% |
| IMDb — Nota média | 30% |
| IMDb — Quantidade de votos | 20% |
| Rotten Tomatoes — Aprovação do público | 10% |
| **Total** | **100%** |

### 1. Letterboxd — 40%

Utilizado para avaliar a recepção dos filmes pela comunidade cinéfila.

São considerados:
- Nota média atribuída pelos usuários.
- Reconhecimento e popularidade na comunidade.
- Participação dos usuários nas avaliações.

### 2. IMDb — Nota média — 30%

Utilizado para identificar a avaliação geral dos filmes pelo público.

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

Utilizado como critério complementar para analisar a aceitação popular.

É considerada a porcentagem de avaliações positivas atribuídas pelos espectadores (Audience Score).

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

Os filmes são armazenados na base de conhecimento utilizando o seguinte formato padronizado:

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

| Atributo | Descrição |
|---|---|
| Posicao | Classificação do filme no Top 100 |
| Nome | Título do filme |
| Generos | Lista de gêneros cinematográficos |
| Ano | Ano de lançamento |
| Nota | Nota de avaliação do IMDb |
| Duracao | Duração do filme |
| Sinopse | Resumo da história |

### Exemplo de cadastro

Cada informação é organizada em uma linha separada para facilitar a leitura, manutenção e identificação dos dados.

```prolog
% 45
filme(45, 'Harry Potter e o Prisioneiro de Azkaban',
      [aventura, fantasia, misterio],
      2004,
      7.9,
      '2h 22min',
      'Harry retorna a Hogwarts e descobre que um perigoso prisioneiro escapou de Azkaban e parece estar procurando por ele.').
```

### Avaliações não informadas

Quando uma avaliação ainda não estiver disponível, será utilizado um átomo vazio (`''`) no lugar da nota.

Exemplo:

```prolog
% 9
filme(9, 'Odisseia',
      [aventura, drama, fantasia],
      2026,
      '',
      'A confirmar',
      'Sinopse do filme.').
```

Isso permite diferenciar avaliações pendentes de notas numéricas.

Ao realizar operações matemáticas com as notas, o sistema deverá verificar se o valor é numérico antes de utilizá-lo.

---

## 🔎 Consultas e Funcionalidades

A inclusão da posição como primeiro atributo permite que o usuário consulte diretamente um filme pela sua classificação.

**Exemplo de consulta pela posição:**

```prolog
?- filme(45, Nome, Generos, Ano, Nota, Duracao, Sinopse).
```

**Exemplo de consulta ao filme da posição 50:**

```prolog
?- filme(50, Nome, _, _, _, _, _).
```

**Exemplo de consulta de todos os filmes cadastrados:**

```prolog
?- filme(Posicao, Nome, _, _, _, _, _).
```

Essas consultas permitem recuperar informações específicas sem precisar percorrer manualmente toda a base de conhecimento.

---

## 🚀 Melhorias Futuras

A metodologia poderá ser implementada diretamente no sistema especialista, permitindo que o ranking seja atualizado automaticamente.

Entre as funcionalidades planejadas estão:

- Busca de filmes pela posição no Top 100.
- Recomendação por gênero cinematográfico.
- Busca por ano de lançamento.
- Consulta por nota de avaliação.
- Comparação de popularidade entre filmes.
- Cálculo automático da pontuação final.
- Atualização da classificação conforme novas avaliações.

Também está prevista a possibilidade de armazenar separadamente as avaliações do Letterboxd, IMDb e Rotten Tomatoes, além da quantidade de votos, para permitir o cálculo automático da classificação.

---

## ⚠️ Observações

- Os pesos apresentados representam a metodologia proposta para o projeto.
- A classificação atual é uma seleção editorial e não o resultado de um cálculo estatístico efetivamente aplicado aos 100 filmes.
- As notas cadastradas são valores de referência e podem mudar ao longo do tempo.
- Filmes recentes podem apresentar avaliações ainda pouco consolidadas.
- Os dados deverão ser atualizados e conferidos nas respectivas plataformas antes da implementação definitiva do cálculo.
- A posição dos filmes está cadastrada manualmente na versão atual do sistema.

---

## 🔗 Fontes de Referência

- [Letterboxd](https://letterboxd.com/)
- [IMDb](https://www.imdb.com/)
- [Rotten Tomatoes](https://www.rottentomatoes.com/)

---

**Projeto acadêmico — Sistema Especialista em Filmes**

Desenvolvido utilizando a linguagem de programação **Prolog**.