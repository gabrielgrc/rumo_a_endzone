<p align="center">
  <img src="img/logo.png" alt="Logo Rumo à Endzone" width="220">
</p>

<h1 align="center">Rumo à Endzone</h1>

<p align="center">
  <strong>Seu ponto de partida para entender e acompanhar a NFL — em português.</strong>
</p>

<p align="center">
  🏈 <a href="https://gabrielgrc.github.io/rumo_a_endzone/"><strong>Acesse o site online</strong></a> 🏈
</p>

---

## 📖 Sobre o projeto

O **Rumo à Endzone** é um site sobre a NFL (National Football League) feito para o público brasileiro, especialmente para quem está começando a acompanhar o futebol americano.

A ideia é explicar o esporte de forma simples, visual e interativa: das regras básicas e posições em campo até a escolha de um time para torcer e onde assistir aos jogos no Brasil, com horários de Brasília.

O site foi inspirado em grandes portais de cobertura da NFL, como ESPN, NFL.com, The Athletic, CBS Sports, Pro Football Reference, PFF e Yahoo Sports, mas com foco em quem ainda está aprendendo.

🔗 **Site em execução:** [https://gabrielgrc.github.io/rumo_a_endzone/](https://gabrielgrc.github.io/rumo_a_endzone/)

## ✨ Funcionalidades

- **Início:** apresentação do site, atalhos e uma faixa com os jogos da semana (ao vivo, próximos ou últimos resultados).
- **Placar:** jogos de cada semana com status em português, horário de Brasília, posse de bola e descida traduzida. Atualiza sozinho a cada 30 segundos durante os jogos.
- **Favorito e azarão:** ao clicar em um confronto (no Placar ou na Início), abre um painel com as odds americanas da DraftKings e uma legenda de como lê-las: odds atuais antes do jogo, ao vivo durante a partida e as de logo antes do início para jogos encerrados.
- **Classificação:** tabelas por divisão e a corrida aos playoffs por conferência (seeds 1 a 7), com selos de classificado/eliminado.
- **Comece por aqui:** 7 lições introdutórias e um simulador de descidas (downs).
- **Posições:** diagrama de campo clicável com a função de cada jogador.
- **Regras e penalidades:** o essencial para entender o que acontece em campo.
- **Glossário:** cerca de 47 termos do futebol americano, com busca.
- **Times:** os 32 times da liga, cada um com sua própria página, lendas históricas e a campanha atual na temporada.
- **Quiz "Escolha seu time":** descubra qual franquia combina com você.
- **Onde assistir:** opções de transmissão no Brasil na temporada 2026/27, com horários de Brasília.
- **Sobre:** informações sobre o projeto.

## 📡 Dados ao vivo

O placar e a classificação usam os dados públicos de resultados da ESPN (`site.api.espn.com`); as odds vêm da DraftKings, repassadas pela ESPN (`sports.core.api.espn.com`), buscados direto pelo navegador do visitante. Não há servidor nem chave de acesso. Esses dados não são uma API oficial com garantia: se a ESPN mudar o formato, as páginas mostram um aviso e o resto do site continua funcionando.

## 🛠️ Tecnologias

- HTML5
- CSS3
- JavaScript (sem frameworks)
- Hospedagem no GitHub Pages

## 📁 Estrutura do projeto

```
rumo_a_endzone/
├── index.html        # Estrutura das páginas e script (times, glossário, quiz, simulador, placar, classificação, navegação)
├── css/
│   └── style.css     # Estilização do site, organizada por seções
└── img/
    ├── logo.png      # Logo completa
    ├── logo-marca.png # Marca (bola com "RE")
    └── favicon.png   # Ícone do site
```

## 🚀 Como executar localmente

1. Clone o repositório:
   ```bash
   git clone https://github.com/gabrielgrc/rumo_a_endzone.git
   ```
2. Entre na pasta do projeto:
   ```bash
   cd rumo_a_endzone
   ```
3. Abra o arquivo `index.html` no seu navegador.

Não é necessário instalar dependências.

## ⚠️ Aviso

Este é um projeto independente, feito por fãs e sem fins lucrativos. Não possui qualquer vínculo oficial com a NFL ou com seus times. Os selos dos times são representações simples com siglas e cores, e não os logotipos oficiais.
