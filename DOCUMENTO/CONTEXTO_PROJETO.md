# CONTEXTO DO PROJETO — Pit Lane F1

 PIT LANE F1


## 1. Inventário do projeto

### 1.1 Arquivos recebidos

```
EM_ANDAMENTO/
├── index.html            (530 linhas)
├── login.html            (39 linhas)
├── cadastro.html         (50 linhas)
├── admin.html            (106 linhas)
├── style.css             (657 linhas)
├── script.js             (238 linhas)
├── README.md
├── DOCUMENTO/
│   └── CONTEXTO_PROJETO.md   (este documento)
├── DOCUMNTOS/
│   └── CONTEXTO_PROJETO.md   (cópia idêntica deste documento)
├── .git/                 (metadados do Git; não analisado)
└── IMAGENS/
    ├── CARROS/           (3 arquivos)
    ├── PILOTOS/          (4 arquivos)
    ├── MONTADORA/        (4 arquivos)
    ├── CIRCUITO/         (4 arquivos)
    ├── TRAÇADO/          (4 arquivos)
    └── ICONES_REDES/     (4 arquivos)
```

`CONTEXTO_PROJETO.md`

| Tipo | Arquivos | Quantidade |
|---|---|---|
| HTML | `index.html`, `login.html`, `cadastro.html`, `admin.html` | 4 |
| CSS | `style.css` | 1 |
| JavaScript | `script.js` (carregado somente por `admin.html`) | **1** |
| Markdown | `README.md`, `DOCUMENTO/CONTEXTO_PROJETO.md`, `DOCUMNTOS/CONTEXTO_PROJETO.md` | 3 |
| Imagens | 23 arquivos em 6 subpastas de `IMAGENS/` (ver seção 1.3) | 23 |
| JSON / configuração | — | 0 |
| Fontes locais | — | 0 |
| Bibliotecas / frameworks | — | 0 |

### 1.2 Resolução dos caminhos de imagem

**[IDENTIFICADO]** Todas as imagens são referenciadas por caminho relativo iniciado em `./IMAGENS/...` (o comentário do `index.html` sobre a foto do hero explica que o caminho é relativo e sem barra inicial para funcionar no GitHub Pages).

Conferência feita entre os caminhos escritos nos HTML e os arquivos recebidos:

- O `index.html` tem 24 tags `<img>` com `src`; o `admin.html` tem 4 (os ícones de redes do rodapé, as mesmas 4 imagens do `index.html`). `login.html` e `cadastro.html` não têm imagens.
- **As 23 imagens** de `IMAGENS/` (carros, pilotos, montadoras, circuitos, traçados e ícones de redes) são referenciadas e existem na pasta; nenhuma está sem uso.
- **[IDENTIFICADO]** O `index.html` (seção hero) referencia `./IMAGENS/TVYSUDS5GVD2JNG3MAEZQXG4PM.avif`, mas **esse arquivo não está entre os arquivos recebidos** (a pasta `IMAGENS/` só contém as 6 subpastas). **[NÃO DETERMINADO]** se ele existe no repositório. Se não existir, a foto do hero não carrega (ver 6.5 para o comportamento do CSS nesse caso).
- **[IDENTIFICADO]** Os caminhos dos traçados usam cedilha: `./IMAGENS/TRAÇADO/TRAÇADO_INTERLAGOS.png`, `TRAÇADO_MONACO.jpg`, `TRAÇADO_MONZA.png` e `TRAÇADO_SUZUKA.webp`. A pasta e os arquivos do ZIP recebido têm exatamente esses nomes. O ZIP guarda os nomes em codificação antiga (sem o indicador UTF-8): ao extrair em Linux o "Ç" pode aparecer corrompido, enquanto no Windows aparece normalmente. **[NÃO DETERMINADO]** como a pasta está nomeada no repositório remoto e na hospedagem.

### 1.3 Estrutura da pasta `IMAGENS/`

**[IDENTIFICADO]** As imagens são organizadas por categoria, uma subpasta para cada tipo de conteúdo do site:

| Subpasta | Conteúdo | Arquivos | Usada em |
|---|---|---|---|
| `CARROS/` | Fotos dos carros de 2026 | `LF-26.jpg` (Ferrari SF-26), `MCL-40.jpg` (McLaren MCL40), `W17.webp` (Mercedes W17) | Cards da seção Carros (`.media--car`) |
| `PILOTOS/` | Fotos dos pilotos | `MV.jpg` (Max Verstappen), `Ld.jpg` (Lando Norris), `Cl.jpg` (Charles Leclerc), `LW.webp` (Lewis Hamilton) | Cards da seção Pilotos (`.media--driver`) |
| `MONTADORA/` | Logos das equipes | `SCUDERIA-FERRARI-F1-TEAM.jpg`, `MCLAREN-F1-TEAM.jpg`, `AMG-F1-TEAM.jpeg` (Mercedes), `REDBULL-F1-TEAM.jpg` | Cards das 4 primeiras equipes da seção Equipes (`.team-logo`) |
| `CIRCUITO/` | Fotos dos autódromos | `INTERLAGOS.jpg`, `MONACO.jpg`, `MONZA.jpg`, `SUZUKA.jpg` | Cards da seção Circuitos (`.circuit .media`) |
| `TRAÇADO/` | Desenhos do traçado (mapa da pista) | `TRAÇADO_INTERLAGOS.png`, `TRAÇADO_MONACO.jpg`, `TRAÇADO_MONZA.png`, `TRAÇADO_SUZUKA.webp` | Janelas de traçado (`.tracado` / `img.pista`) |
| `ICONES_REDES/` | Ícones das redes sociais | `INSTA.webp`, `YOUTUBE.png`, `X.webp`, `TIKTOK.png` | Rodapé do `index.html` e do `admin.html` |

Observações **[IDENTIFICADO]**:

- Formatos usados: `.jpg`, `.jpeg`, `.png` e `.webp`. O hero referencia um `.avif` (ver 1.2).
- Os nomes dos arquivos de carros e pilotos são abreviações: `LF-26.jpg` é a foto do carro identificado na página como **SF-26**; `Ld.jpg` é Lando Norris; `LW.webp` é Lewis Hamilton. O vínculo correto vem do atributo `alt` e do `data-label` de cada card, não do nome do arquivo.
- Todo `<img>` de conteúdo traz `alt` descritivo. Os cards de carros, pilotos e circuitos, os logos e os traçados usam `loading="lazy"` (19 imagens); o hero e os ícones das redes não. Os ícones de redes são decorativos (`alt=""` e `aria-hidden="true"`).
- Só 4 das 11 equipes têm arquivo de logo; as outras 7 mostram o nome da equipe em texto dentro de `.team-logo` (ver 5.2).
- O ícone do TikTok aparece no rodapé com o texto do link "TikTok".

### 1.4 Estrutura de diretórios e dependências de caminho

**[IDENTIFICADO]** Os quatro HTML referenciam `style.css` por caminho relativo simples (`href="style.css"`) e `admin.html` referencia `script.js` (`<script src="script.js" defer>`). Portanto, `style.css` e `script.js` devem ficar na mesma pasta dos HTML. A pasta `IMAGENS/` também fica nessa mesma pasta (caminhos `./IMAGENS/...`, usados por `index.html` e `admin.html`).

---

## 2. Finalidade do projeto

**[IDENTIFICADO]** É um **site informativo sobre Fórmula 1**, chamado **Pit Lane F1**. Evidências:

- `<title>`: "Pit Lane F1 | Carros, pilotos, equipes e circuitos".
- `<meta name="description">`: "portal sobre Fórmula 1 com carros, pilotos, equipes, circuitos e calendário da temporada".
- Seções do `index.html`: Sobre a F1, Carros, Pilotos (com classificação), Equipes, Circuitos, Calendário.

**[IDENTIFICADO]** É um **projeto acadêmico**: o rodapé do `index.html` e do `admin.html` traz "Projeto acadêmico", "ADS", "Web Front End" e "© 2026 Pit Lane F1. Projeto acadêmico."

**[IDENTIFICADO]** As telas de **login** e **cadastro** são **demonstração de interface**. Os próprios arquivos avisam: "Demonstração de interface: não existe autenticação real." (login) e "Demonstração de interface: nenhum dado é enviado ou salvo." (cadastro).

**[IDENTIFICADO]** A página **admin** (`admin.html`) é a única parte do projeto com comportamento programado e dados persistidos: um CRUD simplificado de usuários (cadastrar, listar, pesquisar, excluir) que grava no `localStorage` do navegador.

---

## 3. Visão geral do sistema

### 3.1 O que o usuário consegue fazer

- Ler informações sobre a F1, 4 carros, 4 pilotos em destaque, 11 equipes, 4 circuitos e as 23 etapas do calendário 2026.
- Consultar a classificação 2026 de pilotos (25 linhas, com filtro por equipe) e de construtores (11 linhas).
- Abrir acordeões com explicações (fim de semana de GP, pontuação, bandeiras, "nova era de 2026").
- Abrir uma janela com o traçado de cada circuito e filtrar o calendário (todas, realizadas, restantes).
- Navegar entre as seções da página inicial pelo menu, pelos atalhos e pelos botões, e ir de cada carro ao card da equipe correspondente ("Ver detalhes →").
- Abrir as telas de login e cadastro, preencher os campos e enviar o formulário (apenas navega para outra página).
- Na página **Admin**: cadastrar usuários (nome e e-mail), pesquisar, excluir um ou todos. Os dados ficam salvos no navegador.

### 3.2 Telas existentes

| Tela | Arquivo | Cabeçalho, menu e rodapé | Usa JavaScript? |
|---|---|---|---|
| Página inicial (site completo) | `index.html` | Sim | Não |
| Entrar | `login.html` | Não | Não |
| Criar conta | `cadastro.html` | Não | Não |
| Administração de usuários | `admin.html` | Sim | **Sim** (`script.js`) |

### 3.3 Fluxo de navegação

```
index.html ◄──────► admin.html          (menu e rodapé das duas páginas;
    │                  │                 no Admin os links de seção vão para index.html#secao)
    └──► login.html ◄──┘                 (botão "Login" do menu, nas duas páginas)
            │   ▲
 "Criar conta"  │ "Entrar" e envio do cadastro
            ▼   │
         cadastro.html

Envio do login, logo e "← Voltar ao site" (em login.html e cadastro.html) ──► index.html
```

**[IDENTIFICADO]** Só `index.html` e `admin.html` têm cabeçalho (`.site-header`), menu e rodapé. `login.html` e `cadastro.html` mostram apenas um cartão central com o logo (link para `index.html`), o formulário e links. Em `admin.html` os links das seções apontam para `index.html#secao`; no `index.html` apontam para `#secao`. O link "Admin" existe no menu e no rodapé do `index.html`; no `admin.html` ele está no menu (com `aria-current="page"`) e no rodapé.

**[IDENTIFICADO]** Não há link para `admin.html` a partir de `login.html` nem de `cadastro.html`, e não há ligação funcional entre `cadastro.html` e `admin.html`: o cadastro não grava nada, e o Admin só lê e grava o que foi digitado no próprio formulário do Admin.

---

## 4. Estrutura e responsabilidade dos arquivos

| Arquivo | Responsabilidade | Depende de |
|---|---|---|
| `index.html` | Página principal. Todo o conteúdo informativo (texto e dados) está escrito direto no HTML. | `style.css`, Google Fonts, imagens em `IMAGENS/` |
| `login.html` | Tela de login (formulário com e-mail e senha), sem cabeçalho nem rodapé. | `style.css`, Google Fonts |
| `cadastro.html` | Tela de cadastro (nome, e-mail, telefone, senha e confirmação), sem cabeçalho nem rodapé. | `style.css`, Google Fonts |
| `admin.html` | Página administrativa: formulário de usuário, pesquisa e lista. Cabeçalho e rodapé iguais aos do `index.html`; a lista é preenchida pelo JavaScript. | `style.css`, `script.js`, Google Fonts, `IMAGENS/ICONES_REDES/` |
| `style.css` | Único arquivo de estilos, usado pelas 4 páginas (19 blocos numerados; os estilos do Admin estão no bloco 19). | Fonte Titillium Web (carregada no `<head>` dos HTML) |
| `script.js` | Lógica do Admin: validação, gravação no `localStorage`, listagem, pesquisa e exclusão. | Os `id` presentes em `admin.html` |
| `README.md` | Apresentação objetiva do repositório: descrição, tecnologias, estrutura, páginas, como visualizar e onde está esta documentação. | — |
| `DOCUMENTO/CONTEXTO_PROJETO.md` | Este documento. | — |
| `DOCUMNTOS/CONTEXTO_PROJETO.md` | Cópia idêntica deste documento. | — |

---

## 5. HTML

### 5.1 Estrutura comum às quatro páginas

**[IDENTIFICADO]** Todas as páginas têm `<!DOCTYPE html>`, `lang="pt-BR"`, `meta charset`, `meta viewport`, `meta description`, `<title>` próprio, os dois `preconnect` do Google Fonts, o `<link>` da fonte **Titillium Web** (pesos 400, 600, 700 e 900, mais o itálico 700) e `style.css`. O que varia entre elas:

| Item | `index.html` | `login.html` | `cadastro.html` | `admin.html` |
|---|---|---|---|---|
| `<title>` | Pit Lane F1 \| Carros, pilotos, equipes e circuitos | Login \| Pit Lane F1 | Cadastro \| Pit Lane F1 | Administração de usuários \| Pit Lane F1 |
| `meta theme-color` (`#0a0a0c`) | Sim | Não | Não | Sim |
| `<script src="script.js" defer>` | Não | Não | Não | Sim |
| `header.site-header` (logo, menu) | Sim | Não | Não | Sim |
| `footer.site-footer` | Sim | Não | Não | Sim |
| `<main>` | Sim | `main.auth` | `main.auth` | Sim |

**[IDENTIFICADO]** Nenhuma página contém SVG nem sprite de ícones. Os símbolos são caracteres de texto (☰ e ✕ no menu e na janela de traçado, → nos atalhos e nos botões de seta, ✓ no calendário, bandeiras em emoji nas etiquetas dos circuitos) e imagens `<img>` (ícones de redes no rodapé).

**Cabeçalho (`index.html` e `admin.html`).** `header.site-header` com `div.container.header-bar` contendo: logo "PIT LANE F1" (`a.logo`, com `<span>` no "F1"), checkbox `#menu-toggle` (`aria-label="Abrir menu"`), `label.menu-btn` (`aria-hidden="true"`, com o caractere ☰) e `nav aria-label="Menu principal"` com `ul.menu` de 9 itens: Início, F1, Carros, Pilotos, Equipes, Pistas, Calendário, Admin e o botão Login (`a.btn-login`). No `index.html` os links de seção são `#inicio`, `#f1`, `#carros`, `#pilotos`, `#equipes`, `#pistas` e `#calendario`; no `admin.html` são `index.html#...` e o logo aponta para `index.html`. Só o `admin.html` tem `aria-current="page"` (no link Admin).

**Rodapé (`index.html` e `admin.html`).** `footer.site-footer` com `div.footer-grid` de 4 colunas e a linha final `p.footer-fim` ("© 2026 Pit Lane F1. Projeto acadêmico."):

- Descrição: logo e o texto "Portal informativo sobre a Fórmula 1: carros, pilotos, equipes e circuitos.".
- Navegação (`nav aria-label="Navegação do rodapé"`): Início, F1, Carros, Pilotos, Equipes, Circuitos (`#pistas`), Calendário e Admin.
- Redes: 4 links reais, todos com `target="_blank"` e `rel="noopener"`: Instagram (`instagram.com/f1/`), YouTube (`youtube.com/@Formula1`), X (`x.com/F1`) e TikTok (`tiktok.com/@f1`). Cada um traz `<img class="icone">` decorativo apontando para `IMAGENS/ICONES_REDES/` e `aria-label` no link.
- Informações: "Projeto acadêmico", "ADS", "Web Front End", "Desenvolvido por: JOSE GILSON CAVALCANTE FILHO" e o link "Currículo" com `href="URL_DO_CURRICULO"` (valor ainda não preenchido; um comentário no HTML pede a troca).

### 5.2 `index.html`

Estrutura (nesta ordem):

| Bloco | ID | Conteúdo |
|---|---|---|
| `<header class="site-header">` | — | Logo, menu (7 âncoras + Admin + Login). |
| Hero | `inicio` | `<img class="hero-bg">`, etiqueta, título, texto, 2 botões, 4 números (`.stats`) e uma nota (`.nota`). |
| Atalhos (`div.atalhos`) | — | 5 links (`.atalho`): Calendário, Pilotos, Equipes, Circuitos e Carros, cada um com um rótulo (`span`) e um título (`strong`). |
| Sobre a Fórmula 1 | `f1` | Texto + 6 cards informativos (`.info`: FIA, Grandes Prêmios, Pilotos, Construtores, Pontuação, Pit Stop) + 4 acordeões (`details`). |
| Carros | `carros` | 3 cards: Ferrari SF-26, McLaren MCL40, Mercedes W17. |
| Pilotos | `pilotos` | 4 cards (Verstappen, Norris, Leclerc, Hamilton) + bloco de classificação (`#classificacao`). |
| Equipes | `equipes` | 11 cards, um por equipe do grid 2026. |
| Circuitos | `pistas` | Lista de "chips" + 4 cards (Interlagos, Mônaco, Monza, Suzuka) + 4 janelas de traçado. |
| Calendário | `calendario` | Caixa de destaque, filtro e lista ordenada (`<ol class="calendario">`) com 23 etapas. |
| `<footer class="site-footer">` | — | Descrição, navegação, redes, informações (ver 5.1). |

**Hero.** A foto é uma tag `<img class="hero-bg" src="./IMAGENS/TVYSUDS5GVD2JNG3MAEZQXG4PM.avif">` com `alt` ("Carro de Fórmula 1 em alta velocidade na pista"), sem `loading="lazy"`. O primeiro `.container` traz a etiqueta `p.eyebrow` ("The world of Formula 1"), o `h1#hero-titulo` ("Velocidade, tecnologia e competição."), o texto `p.hero-texto` e dois botões (`.hero-botoes`): "Explorar a F1" (`#f1`) e "Ver calendário" (`#calendario`). O segundo `.container` traz a lista `.stats` (`aria-label="A F1 em números"`) com 4 números: 1950 (ano de fundação), 20+ (Grandes Prêmios por ano), 11 (equipes do grid 2026) e 20 (etapas disputadas até 08/11), e a nota "Dados conferidos em 19/11/2026; mudam a cada corrida.".

**Atalhos.** `div.container.atalhos` com 5 âncoras: Próxima corrida / Calendário (`#calendario`), Pilotos / Craques do grid (`#pilotos`), Equipes / Construtores (`#equipes`), Circuitos / Pistas lendárias (`#pistas`) e Carros / Máquinas da F1 (`#carros`). O CSS acrescenta uma seta "→" depois do título de cada atalho.

**Sobre a F1 e acordeões.** Dois parágrafos, o botão "Conhecer as pistas" (`#pistas`) e os 6 cards `.info`; `FIA` e `Pit Stop` usam `info--largo` (ocupam 2 colunas) e `FIA` também `info--destaque`. Os acordeões usam o elemento nativo `<details>/<summary>`, que abre e fecha sem JavaScript: "Como é um fim de semana de GP" (cita as 6 sprints de 2026: China, Miami, Canadá, Grã-Bretanha, Países Baixos e Singapura), "Como funciona a pontuação" (25-18-15-12-10-8-6-4-2-1 e sprint 8 a 1), "O que significam as bandeiras" e "A nova era de 2026" (novos motores com combustível 100% sustentável, Audi e Cadillac, 11 equipes, Madri no calendário, Zandvoort pela última vez).

**Carros.** Cada card (`article.card` com classe de equipe: `team-ferrari`, `team-mclaren`, `team-mercedes`) tem `div.media.media--car` (com `data-label` e `<img>`), `p.tag` (equipe · ano), `h3` com o modelo, `p.car-pilotos` com os pilotos, uma frase e o link "Ver detalhes →" (`.link-seta`). **[IDENTIFICADO]** Os links apontam para `#ferrari`, `#mclaren` e `#mercedes`, que são os `id` dos cards da seção Equipes; não existe página de detalhes.

**Pilotos.** Cada card (`article.card.driver`, também com classe de equipe: `team-redbull`, `team-mclaren`, `team-ferrari`) tem a foto (`data-label`: MV, LN, CL, LH), o número do piloto (`span.driver-num`: Verstappen 3, Norris 1, Leclerc 16, Hamilton 44), a equipe (`.tag`), nome em `h3` com o primeiro nome em `<span>`, país, uma frase de destaque e a linha `p.posicao` com colocação, pontos e vitórias em 2026 (Verstappen 2º, 279 pontos, 3 vitórias; Hamilton 4º, 261, 1; Leclerc 5º, 249, 1; Norris 6º, 246, 3). **[IDENTIFICADO]** Esses números coincidem com as linhas correspondentes da classificação.

**Classificação 2026 (`#classificacao`).** Estrutura **[IDENTIFICADO]**:

- Título "Classificação 2026 após o GP do Brasil" e uma `caixa-destaque` com o campeão (Kimi Antonelli, Mercedes, 390 pontos e 9 vitórias em 20 etapas, 111 pontos à frente de Max Verstappen). O texto afirma que o título foi garantido uma semana antes do GP do Brasil e que a Mercedes também já é campeã de construtores; **[NÃO DETERMINADO]** se essas afirmações correspondem aos fatos, pois estão apenas escritas no HTML. A diferença de 111 pontos confere com a tabela (390 − 279).
- **Duas abas** (Pilotos / Construtores): `input[type=radio][name="f-tab"]` (`#tab-p`, `#tab-c`) com `label` associado.
- **Filtro por equipe** (somente na aba Pilotos): 12 rádios `name="f-eq"` — `#t-todas`, `#t-mercedes`, `#t-ferrari`, `#t-mclaren`, `#t-redbull`, `#t-racingbulls`, `#t-alpine`, `#t-haas`, `#t-audi`, `#t-williams`, `#t-aston`, `#t-cadillac`.
- **Painel de pilotos** (`.painel-p`): lista ordenada `ol.rank.rank-p` com **25 pilotos** (em ordem decrescente de pontos, de Antonelli com 390 a Rafael Câmara com 0); cada `<li>` tem `data-t="equipe"` (usado pelo filtro e pela cor da faixa) e as células `.pos`, `.nome` (`strong` + `small` com país e equipe), `.vit` e `.pts`.
- **Painel de construtores** (`.painel-c`): lista `ol.rank` com 11 equipes (posição, nome, vitórias, pontos), também com `data-t`.
- **[IDENTIFICADO]** Conferência da soma dos pilotos de cada equipe contra a tabela de construtores: 9 das 11 equipes batem (por exemplo Mercedes: 390 + 262 = 652 pontos e 9 + 3 = 12 vitórias; Ferrari: 261 + 249 = 510). **Não batem** Red Bull Racing (tabela: 415 pontos; soma dos dois pilotos: 401) e Racing Bulls (tabela: 114; soma dos três pilotos: 128). O próprio HTML avisa disso na nota abaixo da classificação.
- Nota final: "Fonte: Crash.net e RacingNews365, atualizado em 08/11/2026" com o aviso de que os totais de Red Bull e Racing Bulls não batem com a soma dos pilotos e a orientação de confirmar em formula1.com.

**Equipes.** São 11 cards `article.card.team-*`, cada um com `id` próprio (usado pelos links "Ver detalhes" dos carros), `div.team-logo` e `dl.dados` com Pilotos, Carro e Sede. Só as 4 primeiras têm logo em `<img>`; nas outras 7, `.team-logo` contém um `<span>` com o nome da equipe em maiúsculas.

| Equipe | `id` do card | Pilotos | Carro | Sede | Logo |
|---|---|---|---|---|---|
| Scuderia Ferrari | `ferrari` | Leclerc e Hamilton | SF-26 | Maranello, Itália | imagem |
| McLaren | `mclaren` | Norris e Piastri | MCL40 | Woking, Inglaterra | imagem |
| Mercedes | `mercedes` | Russell e Antonelli | W17 | Brackley, Inglaterra | imagem |
| Red Bull Racing | `redbull` | Verstappen e Hadjar | RB22 | Milton Keynes, Inglaterra | imagem |
| Racing Bulls | `racingbulls` | Lawson e Lindblad | VCARB 03 | Faenza, Itália | texto |
| Alpine | `alpine` | Gasly e Colapinto | A526 | Enstone, Inglaterra | texto |
| Haas | `haas` | Bearman e Ocon | VF-26 | Kannapolis, Estados Unidos | texto |
| Audi | `audi` | Hülkenberg e Bortoleto | R26 | Hinwil, Suíça | texto |
| Williams | `williams` | Albon e Sainz | FW48 | Grove, Inglaterra | texto |
| Aston Martin | `aston` | Alonso e Stroll | AMR26 | Silverstone, Inglaterra | texto |
| Cadillac | `cadillac` | Pérez e Bottas | MAC-26 | Fishers, Estados Unidos | texto |

**Circuitos.** A lista `ul.chips` tem 4 âncoras (`#interlagos`, `#monaco`, `#monza`, `#suzuka`) que levam ao card do circuito. Cada `article.card.circuit` traz foto, país/cidade (`.tag`, com a bandeira em emoji), nome, ficha técnica (`.ficha`: extensão em km e número de curvas), descrição e o botão "Ver circuito" (`a.btn.btn-outline.btn-sm`), que aponta para `#tracado-nome`.

| Circuito | km | Curvas |
|---|---|---|
| Interlagos | 4,309 | 15 |
| Mônaco | 3,337 | 19 |
| Monza | 5,793 | 11 |
| Suzuka | 5,807 | 18 |

**Janelas de traçado (`.tracado`).** Quatro `div` (`#tracado-interlagos`, `#tracado-monaco`, `#tracado-monza`, `#tracado-suzuka`) com `role="dialog"` e `aria-labelledby`. Cada uma contém: um link de fundo `.tracado-fundo` e um link `.tracado-fechar` (✕), ambos com `aria-label="Fechar traçado"` e `href` de volta ao card do circuito; a caixa `.tracado-caixa` com `p.tag`, `h3`, `<img class="pista">` e a nota "Imagem ilustrativa do traçado, sem escala." A abertura e o fechamento são feitos só por CSS (ver 6.6). **[IDENTIFICADO]** Na janela de Interlagos o `h3` tem `id="traçado-interlagos-titulo"` (com cedilha), mas o `aria-labelledby` da janela aponta para `tracado-interlagos-titulo` (sem cedilha); esse `id` não existe, então a janela de Interlagos fica sem nome acessível. As outras três janelas têm `id` e `aria-labelledby` iguais.

**Calendário.** Estrutura **[IDENTIFICADO]**:

- `caixa-destaque` "Próxima corrida": GP de Las Vegas, Las Vegas Strip Circuit, 21 de novembro de 2026.
- Filtro com 3 rádios `name="f-cal"` (`#c-todas` "Todas (23)", `#c-real` "Realizadas (20)", `#c-prox` "Restantes (3)").
- `ol.calendario` com 23 `li.corrida`, cada um com número (`.num`), GP e país, circuito e cidade, data (`.data`) e status (`.status`). Seis etapas trazem "com sprint" na data (China, Miami, Canadá, Grã-Bretanha, Países Baixos e Singapura, o que confere com o acordeão da seção F1).
- Classes de estado: `corrida--realizada` (etapas 01 a 20, status "Realizada"; a 20 é o GP do Brasil, 08 nov), `corrida--proxima` (21, GP de Las Vegas, 21 nov, status "Próxima") e `corrida--breve` (22 GP do Catar, 29 nov, e 23 GP de Abu Dhabi, 06 dez, status "Em breve"). Os rótulos do filtro (23, 20 e 3) conferem com essa contagem.
- A etapa 16 aparece como "GP do Bahrein (disputado em Sepang)", país Malásia, circuito Sepang International Circuit.
- Nota final: "Bahrein e Arábia Saudita (abril) foram cancelados; o GP do Bahrein foi disputado em Sepang. Dados conferidos em 19/11/2026."

**Elementos semânticos usados [IDENTIFICADO]:** `header`, `nav`, `main`, `section`, `article`, `footer`, `ol`, `ul`, `dl/dt/dd`, `details/summary`, `h1` a `h3`. Há `aria-label`, `aria-labelledby`, `aria-hidden`, `role="radiogroup"`, `role="dialog"` em vários elementos. O `index.html` não tem `<form>`: as abas e os filtros são rádios soltos (17 `input[type=radio]`, mais o checkbox do menu).

**Menu mobile sem JavaScript [IDENTIFICADO]:** `<input type="checkbox" id="menu-toggle" class="menu-toggle" aria-label="Abrir menu">` escondido e `<label for="menu-toggle" class="menu-btn" aria-hidden="true">☰</label>`. O CSS usa o estado `:checked` do checkbox para abrir o menu e troca o ☰ por "✕" por `::after` (ver 6.6).

**Imagens [IDENTIFICADO]:** o hero, os cards de carros, pilotos e circuitos, os logos das 4 equipes, as janelas de traçado e os ícones do rodapé usam a tag `<img>`. Cada `.media` mantém um `data-label` (ex.: "SF-26", "MV", "INTERLAGOS") exibido atrás da foto como texto de reserva.

**Links do menu (no `index.html`):** `#inicio`, `#f1`, `#carros`, `#pilotos`, `#equipes`, `#pistas`, `#calendario`, `admin.html` e `login.html`.

### 5.3 `login.html`

- `<main class="auth">` com `<form class="form-card" action="index.html">`. **Não há cabeçalho, menu nem rodapé.**
- Dentro do formulário: logo (`a.logo` para `index.html`, `aria-label="Pit Lane F1, voltar ao site"`), `h1` "Entrar" e o texto `p.form-sub` "Acesse sua conta para acompanhar a temporada.".
- Campos: **E-mail** (`type="email"`, `required`, id `email`, `autocomplete="email"`) e **Senha** (`type="password"`, `required`, id `senha`, `autocomplete="current-password"`).
- Botão "Entrar" (`type="submit"`).
- Aviso visível `p.aviso[role="note"]`: "Demonstração de interface: não existe autenticação real."
- Links (`p.form-links`): a recuperação de senha é um `<span class="pendente">` com o texto "Recuperação de senha indisponível nesta demonstração" (não é link); "Criar conta" (`cadastro.html`) e "← Voltar ao site" (`index.html`).
- **[IDENTIFICADO]** O arquivo começa com `<!DOCTYPE html>` correto, como os demais HTML.

### 5.4 `cadastro.html`

- `<main class="auth">` com `<form class="form-card" action="login.html">`, também sem cabeçalho, menu e rodapé.
- Dentro do formulário: logo (`a.logo` para `index.html`), `h1` "Criar conta", `p.form-sub` "Preencha os dados para se cadastrar." e o aviso "Demonstração de interface: nenhum dado é enviado ou salvo."
- Campos (5): **Nome** (`text`, `required`, id `nome`, `autocomplete="name"`), **E-mail** (`email`, `required`, id `email`), **Telefone** (`tel`, `required`, id `telefone`, `inputmode="tel"`, com `pattern="\(?\d{2}\)?\s?9?\d{4}-?\d{4}"` e `title` de ajuda), **Senha** (`password`, `required`, `minlength="8"`, `autocomplete="new-password"`, `aria-describedby="dica-senha"`, dica "Use pelo menos 8 caracteres.") e **Confirmar senha** (`password`, `required`, `minlength="8"`, id `senha2`).
- Botão "Cadastrar".
- Links: "Já tem conta? Entrar" (`login.html`) e "← Voltar ao site" (`index.html`).

**[IDENTIFICADO]** Nos formulários de login e cadastro, os `<input>` **não têm atributo `name`**, e o comentário do `login.html` confirma: "os campos não têm "name", então nenhum dado é enviado". Os campos do formulário do `admin.html` (nome, e-mail e pesquisa) também não têm `name`; o JavaScript os lê pelos `id`.

### 5.5 `admin.html`

Estrutura em ordem (depois do cabeçalho descrito em 5.1):

| Bloco | Identificador | Função |
|---|---|---|
| Cabeçalho da seção | `#admin-titulo` (`h1`) | Título "Administração de usuários" e texto explicando que os dados ficam só neste navegador (localStorage). |
| Formulário de cadastro | `form#form-usuario.admin-painel.admin-form` | Campos `#nome-usuario` e `#email-usuario`, botão "Cadastrar" (`submit`), botão "Limpar" (`#btn-limpar`) e o parágrafo de mensagens `#mensagem` (`role="status"`). |
| Ferramentas | `div.admin-ferramentas[role="search"]` | Campo `#pesquisa` (`type="search"`) e botão "Excluir todos" (`#btn-excluir-todos`). |
| Lista | `#titulo-lista` (`h2.sr-only`), `#mensagem-vazia` (`p.admin-vazio`), `ul#lista-usuarios.lista-usuarios[hidden]` | Lista de usuários, recriada pelo JavaScript. |

Detalhes dos campos **[IDENTIFICADO]**:

- `#nome-usuario`: `type="text"`, `maxlength="80"`, `required`, `autocomplete="off"`, placeholder "Ex.: Ayrton Senna".
- `#email-usuario`: `type="email"`, `maxlength="120"`, `required`, `autocomplete="off"`, placeholder "usuario@email.com".
- `#pesquisa`: `type="search"`, placeholder "Digite um nome ou e-mail".
- `ul#lista-usuarios` inicia com o atributo `hidden` e `aria-labelledby="titulo-lista"`; `#mensagem-vazia` inicia visível com "Nenhum usuário cadastrado."
- O link "Admin" do menu tem `aria-current="page"`.
- `script.js` é carregado no `<head>` com `defer`, ou seja, só executa depois de o HTML ser lido, quando os elementos acima já existem.
- O rodapé do `admin.html` é igual ao do `index.html` (ver 5.1), com os links de navegação em `index.html#...`, os 4 links reais de redes com ícones `<img>` e o mesmo `URL_DO_CURRICULO` ainda não substituído.

---

## 6. CSS (`style.css`)

### 6.1 Organização

O arquivo tem 657 linhas e é dividido em blocos numerados, listados no comentário do topo: 1 Reset, 2 Variáveis, 3 Base, 4 Header, 5 Hero, 6 Botões, 7 Seções, 8 Cards, 9 Carros, 10 Pilotos, 11 Equipes, 12 Circuitos (mais **12b** Traçado do circuito), 13 Calendário, 14 Formulários, 15 Footer, 16 Responsivo, **17 Melhorias**, **18 Filtros, classificação e acordeões** e **19 Ícones, utilitários e página Admin**.

O bloco 17 tem subblocos de A a K (A Correções, B Visual geral, C Header e menu, D Hero, E Cards, F Cores das equipes, G Circuitos, H Calendário, I Formulários, J Animações ao rolar, K Toque e transição entre páginas). **[IDENTIFICADO]** O comentário do bloco 17 diz que ele "vem por último de propósito" para vencer as regras anteriores; por isso várias regras dos blocos 7 a 16 são **sobrescritas** mais adiante (por exemplo, a regra do `.media::before` do bloco 8 é substituída pela do bloco 17E, e a animação `entrada` de `.section` é desligada no bloco 17J quando o navegador suporta `animation-timeline: view()`). Os blocos 18 e 19 vêm depois; o bloco 19 tem seus próprios `@media`. Ao alterar um estilo, procure o mesmo seletor em mais de um bloco.

### 6.2 Variáveis (bloco 2, `:root`)

| Variável | Valor | Função |
|---|---|---|
| `--bg-primary` | `#0a0a0c` | Fundo principal (preto). |
| `--bg-secondary` | `#111115` | Fundo das seções alternadas (`.section--alt`). |
| `--bg-card` | `#18181d` | Fundo de cards, atalhos, listas e painéis. |
| `--accent` | `#e10600` | Vermelho de destaque (botões, filetes, marcadores). |
| `--accent-dark` | `#a80500` | Vermelho escuro (bordas, hover de botão). |
| `--accent-text` | `#ff5a52` | Vermelho claro para textos pequenos (contraste). |
| `--text-primary` | `#f5f5f7` | Texto principal. |
| `--text-secondary` | `#a8a8b3` | Texto secundário. |
| `--metal` | `#c9ccd1` | Cinza metálico (rótulos, contornos de botão). |
| `--border` | `#2a2a32` | Bordas. |
| `--shadow` | `0 10px 30px rgba(0,0,0,.45)` | Sombra padrão. |
| `--radius` | `12px` | Arredondamento padrão. |
| `--ease` | `.3s ease` | Transição padrão. |
| `--fonte` | `"Titillium Web", "Segoe UI", Arial, sans-serif` | Fonte de todo o texto, inclusive títulos. |

O comentário do bloco indica que a paleta e as medidas devem ser alteradas somente ali.

**[IDENTIFICADO]** Há duas variáveis fora do `:root`:

- `--team`: não é declarada no `:root`; é definida por classe (`.team-ferrari`, `.team-mclaren` etc., bloco 17F) e por linha da classificação (`.rank li[data-t="..."]`, bloco 18). Quem a usa escreve `var(--team, <valor padrão>)`, então sem a classe de equipe o visual continua vermelho.
- `--img`: aparece em `var(--img, none)` (`.hero-bg`, bloco 5, e `.media::before`, bloco 8), mas **nenhum HTML nem CSS a declara**. Ver "Imagem por variável (legado)" em 6.5.

### 6.3 Paleta de cores

A identidade visual é **escura com vermelho de corrida**: fundos quase pretos (`--bg-primary`, `--bg-secondary`, `--bg-card`), vermelho `--accent` como cor de ação e destaque, e tons de cinza para texto e bordas. Entre as cores avulsas escritas direto no CSS estão: `#2a1010` (início do degradê avermelhado de `.info--destaque`, `.caixa-destaque` e `.corrida--proxima`), `#1e1e25` (fundo de `.corrida:hover`, `.rank li:hover` e `.usuario:hover`), `#050506` (fundo do rodapé), `#7a7a86` (cor dos placeholders), `#ff8a4d` (laranja de campo inválido), `#3ddc84` (verde de campo válido), `#3a1412` (início do degradê reserva do hero), `#1c1c22` e `#1d1d24` (topo dos degradês de cards, painel do Admin e janela de traçado), `#0d0d11` (fundo da imagem do traçado) e `#0e0e12` (fundo de campo em foco).

**Cores das equipes (bloco 17F e bloco 18).** Cada classe `.team-*` define `--team`; as linhas da classificação usam o mesmo conjunto de cores por `data-t`:

| Equipe | Classe / `data-t` | Cor |
|---|---|---|
| Ferrari | `team-ferrari` / `ferrari` | `#e8002d` |
| McLaren | `team-mclaren` / `mclaren` | `#ff8000` |
| Mercedes | `team-mercedes` / `mercedes` | `#27f4d2` |
| Red Bull Racing | `team-redbull` / `redbull` | `#3671c6` |
| Racing Bulls | `team-racingbulls` / `racingbulls` | `#6692ff` |
| Alpine | `team-alpine` / `alpine` | `#ff87bc` |
| Haas | `team-haas` / `haas` | `#b6babd` |
| Audi | `team-audi` / `audi` | `#f50537` |
| Williams | `team-williams` / `williams` | `#64c4ff` |
| Aston Martin | `team-aston` / `aston` | `#229971` |
| Cadillac | `team-cadillac` / `cadillac` | `#9aa0a6` |

### 6.4 Tipografia

- **Fonte única:** Titillium Web (pesos 400, 600, 700 e 900 e itálico 700), definida em `body` por `--fonte`. **Não existe fonte separada para títulos**: `h1`, `h2` e `h3` usam a mesma fonte, com `text-transform: uppercase`, `letter-spacing: .02em` e `line-height: 1.1`.
- É carregada do Google Fonts no `<head>` de cada HTML. Se falhar, o CSS cai para `"Segoe UI"`, `Arial` e a fonte sem serifa do sistema.
- O estilo "corrida" usa muito `font-style: italic` com `font-weight: 900` (logo, números, títulos de seção, ficha técnica, `.stats strong`). **[INTERPRETAÇÃO]** O `<link>` carrega o itálico apenas no peso 700; para o itálico 900 o navegador usa a variante mais próxima ou sintetiza o itálico. O resultado visual exato não foi verificado.
- Tamanhos fluidos com `clamp()` (7 usos): título do hero `clamp(2.6rem, 7vw, 5.2rem)` (e `clamp(2.2rem, 12vw, 2.6rem)` abaixo de 360px), títulos de seção `clamp(1.9rem, 4vw, 2.8rem)`, `.caixa-destaque strong` `clamp(1.3rem, 4vw, 2rem)`, `.classif-titulo` `clamp(1.4rem, 3vw, 2rem)`, texto de reserva `.media::after` `clamp(1.6rem, 3vw, 2.4rem)` e nome da equipe sem logo `clamp(1.5rem, 3vw, 2rem)`.
- `body` usa `overflow-wrap: break-word` e `overflow-x: clip` para evitar estouro horizontal em telas pequenas.
- **Numeração automática das seções:** o CSS usa contador (`counter-reset: secao` em `main`, `counter-increment` em `.section-head h2`) e mostra "01", "02"... acima de cada título. No `index.html` são 6 títulos numerados (F1, Carros, Pilotos, Equipes, Circuitos, Calendário); o Admin usa `h1`, que não entra na contagem.

### 6.5 Componentes principais

| Classe / ID | Função na interface |
|---|---|
| `.container` | Largura `min(1150px, 100% - 40px)`, centralizada (`100% - 32px` em ≤ 480px). |
| `.site-header`, `.header-bar`, `.logo`, `.menu`, `.btn-login` | Cabeçalho fixo no topo (`position: sticky`), com desfoque (`backdrop-filter`), altura 64px e menu horizontal. |
| `.menu-toggle`, `.menu-btn` | Checkbox escondido e botão ☰/✕ do menu mobile (só aparecem em ≤ 850px). |
| `.hero`, `img.hero-bg`, `.eyebrow`, `.hero-texto`, `.hero-botoes`, `.stats`, `.nota`, `.atalhos`, `.atalho` | Seção inicial, foto, textos, botões, números e atalhos. |
| `.btn`, `.btn-primary`, `.btn-outline`, `.btn-sm` | Botões (sólido com cantos cortados por `clip-path`, contorno e pequeno). Altura mínima de 44px. |
| `.section`, `.section--alt`, `.section-head`, `.grid` | Seções, seções com fundo alternado (faixa quadriculada no topo e na base), cabeçalho de seção e grade responsiva de cards. |
| `.sobre`, `.sobre-texto`, `.sobre-cards`, `.info`, `.info--largo`, `.info--destaque` | Bloco "Sobre a F1" e seus cards com hierarquia. |
| `.card`, `.card-body`, `.media`, `.tag`, `.link-seta`, `.dados` | Card reutilizado em carros, pilotos, equipes e circuitos. |
| `.media--car`, `.media--driver`, `.driver`, `.driver-num`, `.car-pilotos`, `.posicao` | Variações do card de carro e de piloto. |
| `.team-logo`, `.team-*` | Área do logo da equipe e cor da equipe (`--team`). |
| `.chips`, `.circuit`, `.ficha` | Lista de circuitos e ficha técnica (km e curvas). |
| `.tracado`, `.tracado-fundo`, `.tracado-caixa`, `.tracado-fechar`, `.pista` | Janela (modal) com o traçado do circuito. |
| `.cal`, `.calendario`, `.corrida`, `.num`, `.data`, `.status` | Contêiner, linhas e colunas do calendário. |
| `.filtros`, `.filtros-eq`, `.classif`, `.classif-titulo`, `.rank`, `.rank-p`, `.rank-cab`, `.painel-p`, `.painel-c`, `.pos`, `.nome`, `.vit`, `.pts`, `.caixa-destaque` | Abas, filtros, tabelas de classificação e caixas de destaque. |
| `.acordeao`, `.conteudo` | Acordeões (`details`). |
| `.auth`, `.form-card`, `.form-sub`, `.campo`, `.aviso`, `.dica`, `.pendente`, `.form-links` | Telas de login e cadastro (os campos `.campo` também são usados no Admin). |
| `.admin-painel`, `.admin-form`, `.admin-botoes`, `.admin-msg`, `.admin-msg--erro`, `.admin-ferramentas`, `.lista-usuarios`, `.usuario`, `.usuario-info`, `.usuario-data`, `.usuario-nome`, `.usuario-email`, `.admin-vazio` | Página Admin. |
| `.icone`, `.rede`, `.sr-only`, `[hidden]` | Ícones de redes (imagens), alinhamento dos links de redes e utilitários. |
| `.site-footer`, `.footer-grid`, `.footer-fim` | Rodapé. |

**Hero em detalhe [IDENTIFICADO].** `.hero` é uma coluna flexível com `min-height: 88vh`. Como a foto é uma `<img class="hero-bg">`, o CSS usa `img.hero-bg` (cobre 100% da largura e da altura do hero, `object-fit: cover`, `z-index: -2`) e recria o degradê escuro, o brilho vermelho e as listras inclinadas nos pseudo-elementos `.hero:has(>img.hero-bg)::before` e `::after` (`z-index: -1`). Se a foto falhar ao carregar, aparece o fundo reserva da própria `<img>` (degradê radial). Em ≤ 700px o hero perde a altura mínima (`min-height: auto`). A foto continua como fundo em todas as larguras (ela não vira um bloco separado no topo).

**Imagens nos cards [IDENTIFICADO].** `.media` tem proporção fixa (`aspect-ratio: 16/10`; carros 4/3; pilotos 4/5 com `max-height: 520px`). `.media>img` ocupa 100% da caixa (`position: absolute; inset: 0; object-fit: cover`), por isso fotos de tamanhos diferentes não deformam o card. Pilotos usam `object-position: center top` para manter o rosto visível. O texto de `data-label` fica atrás da foto (`.media::after`, `z-index: 0`), e `.media::before` desenha um degradê escuro na base da foto (bloco 17E). Os logos das equipes usam `object-fit: contain` (sem corte) numa área `.team-logo` de 150px de altura; quando a equipe não tem `<img>`, `.team-logo:not(:has(img))` centraliza o `<span>` com o nome, na cor da equipe. As janelas de traçado usam `object-fit: contain` com `max-height: min(60vh, 520px)`.

**Imagem por variável (legado).** `.hero-bg` (bloco 5) e `.media::before` (bloco 8) ainda declaram `background: var(--img, none)`. **[INTERPRETAÇÃO]** Como `--img` não é declarada em lugar nenhum, essas camadas não produzem imagem: `img.hero-bg` sobrescreve o fundo do hero e o bloco 17E substitui o fundo de `.media::before`. Os comentários dos blocos 5 e 8 ("troque o caminho em --img no HTML", "a foto entra pela variável --img") descrevem o mecanismo antigo e estão desatualizados.

### 6.6 Técnicas de layout e interação [IDENTIFICADO]

**Flexbox** (header, menu, botões, filtros, chips, hero, cards, `dl.dados`, acordeões, links de redes, `.admin-ferramentas`, `.admin-botoes`) e **CSS Grid** (`.grid` de cards, `.sobre`, `.sobre-cards`, `.stats`, `.atalhos`, `.corrida`, `.rank`, `.footer-grid`, `.auth`, `.admin-form`, `.lista-usuarios`, `.usuario`, `.ficha`, `.tracado`).

Exemplo do grid responsivo: `.grid{display:grid;gap:24px;grid-template-columns:repeat(auto-fit,minmax(min(100%,250px),1fr))}` — o navegador decide quantas colunas cabem, sem media query. **Todas** as grades de cards (carros, pilotos, equipes e circuitos) usam esse mesmo mínimo de 250px.

**Mecanismos "sem JavaScript"** (todos dependem de `:has()`, `:target` ou `:checked`):

| Recurso | Como funciona no CSS |
|---|---|
| Menu hambúrguer | `.menu-toggle:checked~nav .menu{display:flex}`; aberto, o ☰ some (`font-size:0`) e `.menu-btn::after` mostra "✕" |
| Link ativo do menu | `body:has(#f1:target) .menu a[href="#f1"]`, etc.; `body:not(:has(:target))` marca "Início"; o bloco 17A acrescenta `#inicio:target`, `#equipes .card:target`, `#pistas .card:target` e `.tracado:target` (marca "Pistas") |
| Página atual no menu (Admin) | `.menu a[aria-current="page"]` |
| Destaque de card-alvo | `.circuit:target{border-color:var(--accent)}` e `.card:target` (borda e sombra na cor da equipe) |
| Chip da pista aberta | `body:has(#interlagos:target) .chips a[href="#interlagos"]` (e as outras 3 pistas) |
| Janela de traçado | `.tracado{display:none}` / `.tracado:target{display:grid}`; `body:has(.tracado:target){overflow:hidden}` trava a rolagem |
| Abas Pilotos/Construtores | `.classif:has(#tab-c:checked) .painel-p`, etc. (na aba Construtores o painel de pilotos e o filtro por equipe somem) |
| Filtro por equipe | 11 regras do tipo `.classif:has(#t-ferrari:checked) .rank-p li:not([data-t="ferrari"]){display:none}` (a opção "Todas" não tem regra) |
| Filtro do calendário | `.cal:has(#c-real:checked) .corrida:not(.corrida--realizada){display:none}` e `.cal:has(#c-prox:checked) .corrida--realizada{display:none}` |
| Acordeões | `details[open]` + ícone "+" / "−" via `summary::after` |
| Campo inválido / válido | `.campo input:not(:placeholder-shown):invalid{border-color:#ff8a4d}` e `:valid:not(:focus){border-color:#3ddc84}` |

**Efeitos de `:hover` e `:focus` [IDENTIFICADO]:**

- `.card:hover, .card:focus-within`: sobe 6px, muda a cor da borda (cor da equipe, se houver), aumenta a sombra e a linha inferior (`.card::after`) cresce até 100% da largura. A foto ganha zoom (`.card:hover .media>img{transform:scale(1.06)}`).
- `.atalho:hover`, `.info:hover`: sobem 4px e a borda ganha cor; a seta do atalho anda 5px.
- `.corrida:hover`, `.rank li:hover`, `.usuario:hover`: deslocam para a direita e clareiam o fundo.
- `.btn-primary:hover` / `.btn-outline:hover`: sobem 3px, com sombra vermelha no primário; `.btn:active` encolhe levemente.
- `.menu a:hover`: sublinhado vermelho animado (`::after` com `scaleX`).
- `.link-seta:hover`: aumenta o espaçamento entre letras e muda a cor.
- `.chips a:hover`, `.filtros label:hover`, `.tracado-fechar:hover`: realce de borda ou fundo vermelho.
- `:focus-visible` global: contorno de 3px em `--accent-text`; `.campo input:focus` troca a borda e cria um anel (`box-shadow`) vermelho; `.filtros input:focus-visible+label` e `.menu-toggle:focus-visible+.menu-btn` têm contorno próprio; `.btn-primary:focus-visible` remove o `clip-path` para o contorno não ser cortado.
- Em telas sem mouse (`@media (hover:none)`, dois blocos) os deslocamentos de `:hover` são desligados.

**Funções e propriedades modernas usadas:** `clamp()`, `min()`, `calc()`, `aspect-ratio`, `object-fit`, `backdrop-filter`, `-webkit-text-stroke` (número dos pilotos), `clip-path`, `conic-gradient`, `color-mix()`, contadores CSS, a propriedade `translate`, unidade `dvh`, `:has()`, variáveis CSS, `color-scheme: dark`, `scrollbar-color`, `animation-timeline` (`scroll()` e `view()`) e `@view-transition`. O comentário do bloco 17 informa que os efeitos ligados à rolagem funcionam em Chrome, Edge e Safari recentes e que, onde o navegador não suportar, a página continua normal, sem o efeito (`@supports` protege esses trechos). **[NÃO DETERMINADO]** o comportamento real em cada navegador, pois o código não foi renderizado.

### 6.7 Animações [IDENTIFICADO]

| `@keyframes` | Usado em | Efeito |
|---|---|---|
| `entrada` | `.section` e `.form-card` | Elemento sobe e aparece ao carregar. Em `.section` ela é desligada (`animation: none`) pelo bloco 17J quando o navegador suporta `animation-timeline: view()` e o usuário não pediu menos movimento. |
| `revela` | `.card, .info, .corrida, .atalho, .section-head` | Aparecem enquanto entram na tela (`animation-timeline: view()`, faixa `entry 0% entry 65%`), usando `translate` e `opacity`. |
| `sobe` | `.hero .eyebrow, .hero h1, .hero-texto, .hero-botoes, .stats li` | Entrada escalonada do hero (atrasos de .1s a .7s). |
| `zoom-lento` | `img.hero-bg` | Zoom de 1 a 1.08 em 20s, uma vez só. |
| `header-rolagem` | `.site-header` | O header escurece e ganha sombra nos primeiros 160px de rolagem (`animation-timeline: scroll(root)`). |
| `progresso` | `.site-header::after` | Barra vermelha de progresso de leitura na base do header (`scroll(root)`). |
| `menu-desce` | `.menu` aberto (≤ 850px) | Menu mobile desce com fade. |
| `pulso` | `.corrida--proxima .status::before` | Bolinha branca pulsando ao lado de "Próxima". |
| `tracado-fundo` | `.tracado-fundo` | Escurecimento gradual do fundo da janela. |
| `tracado-entra` | `.tracado-caixa` | Caixa do traçado sobe e cresce levemente. |

Há também transições (`transition`) com `var(--ease)` em botões, cards, links e campos, e `@view-transition { navigation: auto }` (troca suave entre páginas, que, segundo o comentário do CSS, só funciona com o site hospedado em http/https, não ao abrir o arquivo direto do computador). Os efeitos de rolagem, do hero e da transição entre páginas ficam dentro de `@media (prefers-reduced-motion: no-preference)`. `@media (prefers-reduced-motion: reduce)` aparece **duas vezes**: no bloco 12b (remove as animações do traçado) e no bloco 16 (zera `animation` e `transition` de todos os elementos e volta `scroll-behavior` para `auto`).

### 6.8 Responsividade (media queries) [IDENTIFICADO]

O CSS é "desktop primeiro" (apenas `max-width`, com uma faixa extra de 851px a 1100px):

| Condição | O que muda |
|---|---|
| `max-width: 1024px` | "Sobre" vira 1 coluna; rodapé vira 2 colunas. |
| `min-width: 851px` e `max-width: 1100px` (bloco 17A) | Menu mais compacto (menos espaçamento e fonte menor), para o logo e os 9 itens caberem em uma linha. |
| `max-width: 850px` | Aparece o botão ☰ e o menu vira lista vertical (com rolagem própria se a tela for baixa); itens do menu maiores para toque; seções com 76px de espaçamento; calendário em 2 linhas por corrida (3 colunas). |
| `max-width: 700px` | Seções com 64px; hero sem altura mínima; cards "Sobre" em 1 coluna; calendário em coluna compacta (2 colunas); rodapé em 1 coluna; formulário com menos padding; formulário do Admin em 1 coluna e painel com menos padding; linhas da classificação com colunas mais estreitas. |
| `max-width: 480px` | Margens laterais de 16px; seções com 56px; lista de usuários do Admin em 1 coluna e botões do Admin em largura total. |
| `max-width: 360px` | Título do hero, logo e título dos formulários menores; menos padding em `.auth` e no formulário. |
| `hover: none` (2 blocos) | Desliga os deslocamentos de `:hover` em telas de toque. |
| `prefers-reduced-motion: reduce` | Desativa animações e transições. |

Os atalhos e os números do hero se ajustam sozinhos com `auto-fit` (`minmax(170px, 1fr)` e `minmax(150px, 1fr)`), sem media query.

### 6.9 Classes usadas no HTML e comportamento no CSS

- **[IDENTIFICADO]** Todas as classes usadas nos HTML e no `script.js` têm regra no CSS.
- **[IDENTIFICADO]** `corrida--realizada` é usada pelas 20 etapas realizadas (a grafia é a mesma em todas), tem estilo próprio (opacidade .82, sobe para 1 no `:hover` e o texto do status ganha o prefixo "✓") e é a classe que os **filtros do calendário** usam: "Realizadas" esconde o que não tem `corrida--realizada`; "Restantes" esconde o que tem. Por isso a classe e o texto do status devem ser trocados juntos ao atualizar uma etapa.
- `corrida--proxima` (borda e fundo vermelhos, destaque com sombra e bolinha pulsante no status) e `corrida--breve` (status com contorno metálico) têm regras próprias.

---

## 7. JavaScript (`script.js`)

**[IDENTIFICADO]** Existe **um** arquivo JavaScript, com 238 linhas, em modo estrito (`"use strict"`), usando apenas DOM e Web Storage (sem bibliotecas). Ele é carregado **somente** por `admin.html` (`<script src="script.js" defer>`). As páginas `index.html`, `login.html` e `cadastro.html` **não** têm `<script>`: todo o comportamento interativo delas vem de HTML e CSS.

### 7.1 Constantes e elementos da página

| Nome | Valor / função |
|---|---|
| `CHAVE_STORAGE` | `"usuarios"`: chave única do `localStorage`. |
| `EMAIL_VALIDO` | Expressão regular `/^[^\s@]+@[^\s@]+\.[^\s@]+$/` (texto@dominio.ext, sem espaços). |
| `formulario` | `#form-usuario` |
| `campoNome` | `#nome-usuario` |
| `campoEmail` | `#email-usuario` |
| `botaoLimpar` | `#btn-limpar` |
| `campoPesquisa` | `#pesquisa` |
| `botaoExcluirTodos` | `#btn-excluir-todos` |
| `lista` | `#lista-usuarios` |
| `mensagemVazia` | `#mensagem-vazia` |
| `mensagem` | `#mensagem` |

### 7.2 Funções

| Função | O que faz |
|---|---|
| `carregarUsuarios()` | Lê a chave `"usuarios"` do `localStorage` e faz `JSON.parse`. Devolve `[]` se não houver nada, se o JSON estiver quebrado (erro registrado com `console.error`) ou se o conteúdo não for um array. Filtra o array mantendo só itens que sejam objetos. |
| `salvarUsuarios(usuarios)` | Grava o array inteiro com `JSON.stringify`. Devolve `true` em caso de sucesso e `false` se o navegador recusar (erro registrado no console). |
| `gerarId()` | Gera um id simples: `Date.now()` + `"-"` + número aleatório de 0 a 999999. |
| `normalizarTexto(texto)` | Converte para string, remove acentos (`normalize("NFD")` + remoção de `̀-ͯ`), passa para minúsculas e aplica `trim()`. Usada na pesquisa para "José" e "jose" serem equivalentes. |
| `mostrarMensagem(texto, ehErro)` | Escreve o texto em `#mensagem` e alterna a classe `admin-msg--erro` conforme `ehErro`. |
| `criarItem(usuario)` | Monta um `<li class="usuario">` (com `data-id`) contendo `div.usuario-info` (`span.usuario-data`, `strong.usuario-nome`, `span.usuario-email`) e um botão "Excluir" (`btn btn-outline btn-sm`, `aria-label="Excluir usuário <nome>"`) que chama `excluirUsuario(usuario.id)`. Usa `textContent`, nunca `innerHTML`. |
| `renderizarLista(filtro = "")` | Lê os usuários, aplica o filtro (nome **ou** e-mail contém o termo normalizado), esvazia a `<ul>` e recria os itens. Esconde a `<ul>` (`hidden`) e mostra `#mensagem-vazia` quando não há itens visíveis, com o texto "Nenhum usuário cadastrado." (lista realmente vazia) ou "Nenhum usuário encontrado para a pesquisa." (filtro sem resultado). |
| `cadastrarUsuario(evento)` | Tratador do `submit`: valida, cria o objeto, salva, atualiza a lista e limpa o formulário (fluxo na seção 7.4). |
| `excluirUsuario(id)` | Remove um usuário pelo id (comparando como texto), regrava, redesenha a lista mantendo a pesquisa atual e devolve o foco do teclado a um botão próximo. |
| `excluirTodos()` | Pede confirmação com `confirm(...)` e, se confirmado, remove a chave `"usuarios"` do `localStorage`. |
| `pesquisarUsuarios()` | Chama `renderizarLista(campoPesquisa.value)`. |
| `limparFormulario()` | `formulario.reset()`, apaga a mensagem e devolve o foco ao campo de nome. |

### 7.3 Eventos e acionamentos

Registrados no final do arquivo, dentro de `if (formulario && lista) { ... }`:

| Evento | Elemento | Função chamada |
|---|---|---|
| `submit` | `#form-usuario` | `cadastrarUsuario` |
| `click` | `#btn-limpar` | `limparFormulario` |
| `click` | `#btn-excluir-todos` | `excluirTodos` |
| `input` | `#pesquisa` | `pesquisarUsuarios` (filtra a cada tecla digitada) |
| `click` | cada botão "Excluir" (criado em `criarItem`) | `excluirUsuario(id)` |

Na inicialização, o script chama `renderizarLista()` para exibir os usuários já salvos.

### 7.4 Fluxo de cadastro

1. O usuário preenche nome e e-mail e envia o formulário (a validação nativa — `required`, `type="email"`, `maxlength` — roda primeiro).
2. `cadastrarUsuario` chama `evento.preventDefault()` (a página não recarrega).
3. O nome é tratado com `trim()` e espaços repetidos viram um único espaço (`replace(/\s+/g, " ")`); o e-mail recebe `trim()`.
4. Validações do script (necessárias porque o `required` do HTML aceita só espaços): nome vazio → mensagem de erro "Informe o nome do usuário." e foco em `#nome-usuario`; e-mail fora do formato de `EMAIL_VALIDO` → "Informe um e-mail válido, como nome@dominio.com." e foco em `#email-usuario`.
5. O novo objeto `{ id, data, nome, email }` é acrescentado ao array: `id` por `gerarId()` e `data` por `new Date().toLocaleString("pt-BR")` (data e hora do envio).
6. `salvarUsuarios` grava o array. Se falhar: "Não foi possível salvar. Verifique se o navegador permite armazenamento local."
7. Em caso de sucesso: o campo de pesquisa é limpo (para o novo usuário aparecer), a lista é redesenhada, o formulário é limpo e aparece a mensagem de sucesso `Usuário "<nome>" cadastrado com sucesso.`

### 7.5 Pesquisa e exclusão

- **Pesquisa:** em tempo real; compara o termo (sem acentos, sem diferença de maiúsculas) com o nome e com o e-mail. Os dados não são apagados, só a exibição é filtrada.
- **Exclusão individual:** `excluirUsuario` guarda a posição do item, grava a lista sem o id removido (mensagem de erro "Não foi possível excluir o usuário." se o salvamento falhar), redesenha a lista com o filtro atual, exibe "Usuário excluído." e move o foco para o botão que ocupou a posição (ou para o campo de pesquisa se a lista ficar vazia).
- **Exclusão total:** sem usuários, mostra "Não há usuários para excluir." (erro). Com usuários, abre `confirm("Tem certeza de que deseja excluir TODOS os usuários? Esta ação não pode ser desfeita.")`. Se confirmado, remove a chave do `localStorage`, limpa a pesquisa, redesenha a lista e mostra "Todos os usuários foram excluídos." **[IDENTIFICADO]** Se `removeItem` falhar, o erro só vai para o console e a mensagem de sucesso ainda é exibida.

### 7.6 Manipulação do DOM e segurança de conteúdo

**[IDENTIFICADO]** Os itens da lista são criados com `document.createElement`, `append` e `textContent`. O comentário do código explica a decisão: qualquer `<tag>` digitada no nome ou no e-mail aparece como texto e nunca vira HTML, evitando injeção de HTML. Também há preocupação com acessibilidade: `role="status"` na mensagem, `aria-label` em cada botão Excluir e devolução do foco após excluir.

### 7.7 Relação entre o JavaScript e a página administrativa

O `script.js` depende dos nove `id` de `admin.html` (seção 7.1) e das classes `usuario`, `usuario-info`, `usuario-data`, `usuario-nome`, `usuario-email`, `admin-msg--erro`, `btn`, `btn-outline` e `btn-sm`, estilizadas em `style.css` (bloco 19). Renomear qualquer um desses `id` ou classes sem ajustar o script quebra a página. A guarda `if (formulario && lista)` impede que a inicialização aconteça em página sem esses elementos; porém as buscas por `getElementById` do topo do arquivo não têm guarda e, em uma página sem os elementos, devolveriam `null`. Hoje isso não ocorre, pois o script só é carregado no `admin.html`.

---

## 8. Fluxo dos dados

```
Conteúdo do site (cards, classificação, calendário, números)
        ↓ (escrito manualmente no HTML)
index.html ──► navegador ──► tela

Entrada do usuário em login.html / cadastro.html
        ↓
Formulário HTML (validação nativa: required, type="email", minlength, pattern do telefone)
        ↓
Envio (submit) ──► apenas navega para a página definida em "action"
        ↓
Nenhum dado é lido, enviado, processado ou salvo

Entrada do usuário em admin.html
        ↓
Formulário #form-usuario (validação nativa)
        ↓
script.js: cadastrarUsuario → validações → objeto { id, data, nome, email }
        ↓
localStorage["usuarios"] (array em JSON)
        ↓
renderizarLista → criarItem → <ul id="lista-usuarios"> (pesquisa e exclusão repetem o ciclo)
```

**[INTERPRETAÇÃO]** Nos formulários de login e cadastro, como os `<input>` não têm `name` e não há script, o navegador não envia os valores digitados; o envio apenas troca de página. No Admin o `submit` é interceptado por `preventDefault()` e os dados ficam só no navegador.

---

## 9. Dependências e tecnologias

| Tecnologia | Onde é usada | Evidência |
|---|---|---|
| HTML5 | As 4 páginas | `<!DOCTYPE html>`, `lang="pt-BR"`, elementos semânticos |
| CSS3 | `style.css` | Variáveis, Flexbox, Grid, `:has()`, `:target`, media queries, animações (inclusive por rolagem), `color-mix()` |
| JavaScript (puro) | `script.js` | DOM, `localStorage`, `JSON`, `Date`, expressão regular, `confirm()` |
| Web Storage (`localStorage`) | `script.js` (Admin) | `localStorage.getItem / setItem / removeItem` |
| **Google Fonts — Titillium Web** (externa) | As 4 páginas | `<link>` para `fonts.googleapis.com` e `fonts.gstatic.com` no `<head>`; usada por `--fonte` |
| Links externos de redes sociais | Rodapé do `index.html` e do `admin.html` | Instagram, YouTube, X e TikTok da conta oficial da F1, com `target="_blank"` |

**[IDENTIFICADO]** Não há frameworks, bibliotecas, CDNs de scripts, APIs, nem ferramentas de build visíveis nos arquivos. Titillium Web é a única fonte carregada.

---

## 10. Armazenamento e persistência

- **`admin.html` + `script.js`: há persistência.** Uma única chave do `localStorage`, `"usuarios"`, guarda um array JSON de objetos `{ id, data, nome, email }` (`data` em formato `pt-BR`, por exemplo "dd/mm/aaaa, hh:mm:ss"; `id` no formato `milissegundos-numeroAleatorio`).
- **[INTERPRETAÇÃO]** O `localStorage` pertence ao navegador e à origem (endereço) do site: os dados não são compartilhados entre navegadores ou computadores, e não há servidor, API ou banco de dados. A própria página informa: "Os dados ficam salvos somente neste navegador (localStorage)."
- Senhas, telefones e demais campos de `login.html` e `cadastro.html` **não** são salvos em lugar nenhum.
- Não há `sessionStorage`, cookies ou IndexedDB. Nenhum arquivo JSON ou banco de dados foi encontrado.
- Se o JSON da chave estiver corrompido, o script trata como lista vazia (não trava a página).

---

## 11. Interação entre componentes

```
index.html / admin.html  (cabeçalho, conteúdo e rodapé)      login.html / cadastro.html  (cartão central)
 ├── style.css                                                 └── style.css
 │     └── fonte Titillium Web (declarada em --fonte; carregada pelo <link> dos HTML)
 ├── Google Fonts (externo, carregado no <head> das 4 páginas)
 ├── IMAGENS/... (index.html: 24 <img> com caminhos ./IMAGENS/...; admin.html: 4 ícones de redes)
 └── script.js (somente admin.html)
       ├── ids de admin.html (form-usuario, nome-usuario, email-usuario, ...)
       └── localStorage["usuarios"]
```

Relações entre páginas: ver o fluxo em 3.3.

---

## 12. Funcionalidades identificadas

### 12.1 Funcionalidades operacionais

| Funcionalidade | Onde | Como funciona |
|---|---|---|
| Menu de navegação por âncoras | `index.html` | Links `#inicio`, `#f1` etc. levam às seções (`scroll-behavior: smooth` e `scroll-padding-top: 80px` no CSS). |
| Destaque do link ativo | `style.css` | `:target` + `body:has(...)`; no Admin, `aria-current="page"`. |
| Menu hambúrguer (≤ 850px) | HTML + `style.css` | Checkbox + `:checked`; o botão vira "✕" quando aberto. |
| Acordeões | `index.html` | `<details>/<summary>` nativos. |
| Cards de conteúdo | `index.html` | Dados escritos no HTML; imagens com `<img>` e texto de reserva em `data-label`. |
| "Ver detalhes →" dos carros | `index.html` | Leva ao card da equipe correspondente na seção Equipes (`#ferrari`, `#mclaren`, `#mercedes`), que fica destacado por `:target`. |
| Classificação com abas | `index.html` + `style.css` | Rádios `f-tab` + `:has(:checked)`. |
| Filtro de pilotos por equipe | `index.html` + `style.css` | Rádios `f-eq` + atributo `data-t` de cada `<li>`. |
| Seleção de circuito por chips | `index.html` + `style.css` | Chip leva ao card (`#interlagos` etc.) e `:target` destaca a borda e o chip. |
| Janela de traçado do circuito | `index.html` + `style.css` | "Ver circuito" → `#tracado-nome` → `:target` exibe a janela; fundo e ✕ voltam ao card. |
| Filtro do calendário | `index.html` + `style.css` | Rádios `f-cal` + `:has(:checked)` (ver 6.9). |
| Calendário com estados visuais | `index.html` + `style.css` | `--realizada` (esmaecida, com ✓), `--proxima` (vermelho, com bolinha pulsante), `--breve` (borda metálica). |
| Links de redes sociais | Rodapé de `index.html` e `admin.html` | Links externos reais para os perfis oficiais da F1. |
| **Cadastro de usuários (Admin)** | `admin.html` + `script.js` | Valida nome e e-mail, grava no `localStorage` e exibe na lista. |
| **Pesquisa de usuários** | `admin.html` + `script.js` | Filtra por nome ou e-mail, sem diferenciar acentos e maiúsculas, a cada tecla. |
| **Exclusão individual e total** | `admin.html` + `script.js` | Botão "Excluir" por item; "Excluir todos" com `confirm()`. |
| Layout responsivo | `style.css` | 5 breakpoints principais + faixa de 851px a 1100px + `auto-fit` + `hover: none` + `prefers-reduced-motion`. |
| Efeitos ligados à rolagem | `style.css` | Header que escurece, barra de progresso de leitura e revelação dos cards (`animation-timeline`); só onde o navegador suporta. |

### 12.2 Demonstrações de interface (aparência sem funcionalidade real)

- **Login** (`login.html`): campos obrigatórios com validação nativa do navegador; o envio só leva a `index.html`. Nada é verificado nem guardado.
- **Cadastro** (`cadastro.html`): campos obrigatórios, telefone com `pattern`, senha com mínimo de 8 caracteres; o envio só leva a `login.html`. Nada é enviado nem salvo.
- **"Recuperação de senha indisponível nesta demonstração"**: apenas um texto (`span.pendente`), não é link.
- **Dados da temporada** (números do hero, classificação, equipes, calendário, "Próxima corrida"): texto fixo escrito no HTML; não são lidos de nenhuma fonte.
- **Bolinha pulsante** ao lado de "Próxima": efeito visual do CSS, sem relação com data ou horário real.

### 12.3 Funcionalidades NÃO existentes (apesar de sugeridas pela interface ou pelo nome)

- Autenticação real e criação real de conta (login e cadastro não verificam nem gravam nada).
- Recuperação de senha.
- Conferência de "Senha" igual a "Confirmar senha": **não há mecanismo** (sem script e sem `pattern` que compare os campos).
- Controle de acesso ao Admin: **não há**; qualquer pessoa que abra `admin.html` vê e altera os dados (não existe vínculo com o login).
- Acesso ao Admin a partir de `login.html` e `cadastro.html`: essas telas não têm menu nem link para o Admin.
- Edição de um usuário já cadastrado no Admin (só cadastrar, pesquisar e excluir).
- Verificação de e-mail duplicado no Admin (o código não faz essa checagem).
- Ligação entre o cadastro (`cadastro.html`) e a lista do Admin.
- Link "Currículo" (`URL_DO_CURRICULO`): ainda sem destino real, em `index.html` e `admin.html`.
- Página de detalhes de carros ou equipes: "Ver detalhes →" só leva ao card da equipe na mesma página.
- Cards de circuito, piloto ou equipe para todo o grid: há 4 pilotos em destaque (a classificação lista 25), 4 circuitos (o calendário lista 23 etapas) e 11 equipes.
- Atualização automática dos dados da temporada (classificação, calendário e números são texto fixo no HTML).

---

## 13. Regras de negócio

**[IDENTIFICADO]** Regras do Admin (`script.js`):

- O nome não pode ficar vazio nem conter só espaços; espaços repetidos são reduzidos a um.
- O e-mail deve seguir o formato `texto@dominio.ext`, sem espaços.
- Limites de tamanho vindos do HTML: nome até 80 e e-mail até 120 caracteres.
- Cada usuário recebe um `id` único gerado no cadastro e a data/hora do envio.
- A exclusão total exige confirmação do usuário.
- A pesquisa ignora acentos e diferença entre maiúsculas e minúsculas.

**[IDENTIFICADO]** Validações nativas do navegador nas telas de demonstração:

- Login: e-mail em formato válido e senha preenchidos.
- Cadastro: nome, e-mail e telefone preenchidos (e-mail válido; telefone no padrão DDD + número, com ou sem parênteses e hífen); senha e confirmação com no mínimo 8 caracteres.

**Regras visuais:** borda laranja em campo preenchido e inválido e borda verde em campo preenchido e válido (fora de foco); a classe da etapa (`--realizada`, `--proxima`, `--breve`) define estado e cor no calendário; destaque vermelho às três primeiras posições da classificação (`.rank li:nth-child(-n+3) .pos`) e faixa na cor da equipe à esquerda de cada linha (`data-t`).

---

## 14. Telas e interfaces

### `index.html`
Finalidade: apresentar a F1. Elementos: ver seção 5.2. Navegação: âncoras internas, `admin.html` e `login.html` (menu); `admin.html` também no rodapé.

### `login.html`
Finalidade: tela de entrada (demonstração). Elementos: cartão centralizado com logo, título "Entrar", aviso, 2 campos, botão e links (texto de recuperação indisponível, "Criar conta" e "← Voltar ao site"). Navegação: `index.html` (logo, envio e "Voltar ao site") e `cadastro.html`. Não tem menu nem rodapé.

### `cadastro.html`
Finalidade: tela de criação de conta (demonstração). Elementos: cartão centralizado com logo, título "Criar conta", aviso, 5 campos (nome, e-mail, telefone, senha, confirmar senha) e botão. Navegação: `login.html` (envio e "Entrar") e `index.html` (logo e "Voltar ao site"). Não tem menu nem rodapé.

### `admin.html`
Finalidade: administrar usuários guardados no navegador. Elementos: cabeçalho e rodapé do site, painel com formulário (nome, e-mail, Cadastrar, Limpar), mensagem de status, pesquisa, "Excluir todos" e lista de usuários (data e hora, nome, e-mail e botão Excluir), ou a mensagem de lista vazia. Navegação: menu e rodapé para `index.html` (e âncoras) e `login.html` (botão Login do menu).

---

## 15. Arquitetura identificada

**[IDENTIFICADO]** **Site estático de múltiplas páginas: HTML + CSS, com um único script de front-end (`script.js`) usado apenas pela página Admin.** Sem backend, sem API e sem banco de dados; a persistência do Admin é feita no `localStorage` do navegador. Uma única folha de estilos compartilhada pelas 4 páginas.

---

## 16. Pontos importantes para manutenção

- **Arquivo central de estilos:** `style.css`. Cores e medidas ficam no bloco `:root` (bloco 2). Como os blocos 17, 18 e 19 vêm depois e sobrescrevem regras anteriores, ao mudar um seletor procure-o em todos os blocos (ver 6.1).
- **Ponto de entrada:** `index.html`. `login.html` e `cadastro.html` são acessadas pelo botão Login do menu (e uma pela outra); o Admin, pelo menu ou pelo rodapé de `index.html` e `admin.html`. `login.html` e `cadastro.html` não têm menu e não levam ao Admin.
- **Atualizar conteúdo:** os dados (carros, pilotos, classificação, equipes, circuitos, calendário, números do hero) estão escritos direto no HTML. Os comentários do `index.html` indicam onde editar. Ao atualizar o calendário, troque a classe da etapa **e** o texto do status, e ajuste os rótulos do filtro ("Todas (23)", "Realizadas (20)", "Restantes (3)"), os números do hero (por exemplo "20 etapas disputadas até 08/11"), a caixa "Próxima corrida" e as notas de data de conferência.
- **Foto do hero ausente:** `./IMAGENS/TVYSUDS5GVD2JNG3MAEZQXG4PM.avif` não consta entre os arquivos recebidos (ver 1.2). Confira se foi enviada ao repositório.
- **Caminho com cedilha:** as imagens de traçado ficam em `IMAGENS/TRAÇADO/TRAÇADO_*`. Se a grafia da pasta ou dos arquivos mudar (maiúsculas, acento) sem ajustar o `index.html`, a imagem deixa de carregar em servidores que diferenciam essas diferenças. Ver 1.2 sobre a codificação do nome no ZIP.
- **Dados da temporada [IDENTIFICADO]:**
  - O conteúdo é estático e traz datas de referência próprias: números do hero e notas do calendário "conferidos em 19/11/2026", classificação "atualizada em 08/11/2026" e "Próxima corrida" em 21/11/2026. Nada se atualiza sozinho.
  - Os totais de Red Bull Racing (415, contra 401 dos pilotos) e de Racing Bulls (114, contra 128) não batem com a soma dos pilotos; o próprio HTML avisa disso e pede conferência em formula1.com.
  - A caixa de destaque da classificação afirma que o título de Antonelli foi garantido uma semana antes do GP do Brasil e que a Mercedes já é campeã de construtores; essas afirmações não são demonstráveis pelos arquivos.
  - Os comentários do `index.html` pedem conferência em formula1.com antes de apresentar. **Este documento não verificou a correção desses dados.**
- **Acessibilidade da janela de Interlagos:** o `aria-labelledby` de `#tracado-interlagos` aponta para `tracado-interlagos-titulo`, mas o `id` do `h3` é `traçado-interlagos-titulo` (ver 5.2). As outras três janelas estão corretas.
- **Comentários desatualizados no código [IDENTIFICADO]:** no `style.css`, os blocos 5 e 8 falam em trocar o caminho "em --img no HTML" (o hero e os cards usam `<img>`); o cabeçalho do bloco 18 diz que ele foi "trazido da pasta EM_ANDAMENTO e vestido com o estilo da FORMULA_1"; e há um trecho comentado no bloco 17I com `IMAGENS/hero.jpg`, arquivo que não existe. Valem os caminhos e a estrutura descritos neste documento.
- **Imagens:** carregadas por `<img>` com `loading="lazy"` (exceto hero e ícones). Sem foto, aparece o texto de `data-label` (nos cards `.media`). Nomes de arquivos de carros/pilotos são abreviados (ver 1.3).
- **Menu, abas, filtros e janelas** dependem de `:has()`, `:target` e `:checked`. Qualquer mudança em IDs de seção, em `name`/`id` dos rádios (`f-tab`, `f-eq`, `f-cal`, `tab-*`, `t-*`, `c-*`), em `data-t` ou na ordem `input → label → nav` do cabeçalho pode quebrar o recurso. Ao adicionar uma equipe, é preciso criar o card em Equipes (com `id` e classe `team-*`), o rádio e o `label` do filtro de pilotos, a regra `:has(#t-...:checked)` (bloco 18), a cor por `data-t` (bloco 18) e a cor `--team` (bloco 17F).
- **Admin:** depende dos `id` listados em 7.1 e das classes do bloco 19 do CSS. A chave `"usuarios"` do `localStorage` é a única fonte de dados; limpar os dados do navegador apaga todos os usuários.
- **Rodapé:** existe só em `index.html` e `admin.html` (mesmo conteúdo, com ícones de redes em `<img>` e links reais). `URL_DO_CURRICULO` não foi preenchido em nenhuma das duas páginas (cada uma tem um comentário e um `href` com esse texto).
- **Fonte e itálico:** a Titillium Web é carregada com itálico só no peso 700, enquanto o CSS usa itálico 900 em vários elementos (ver 6.4).
- **Documentação duplicada:** `DOCUMENTO/CONTEXTO_PROJETO.md` e `DOCUMNTOS/CONTEXTO_PROJETO.md` devem ser mantidos idênticos. O nome `DOCUMNTOS` (sem o "E") é mantido como está no projeto.

---

## 17. Limitações da documentação

- **[NÃO DETERMINADO]** Se o arquivo `IMAGENS/TVYSUDS5GVD2JNG3MAEZQXG4PM.avif` existe no repositório (não estava entre os arquivos recebidos).
- **[NÃO DETERMINADO]** Como o site é publicado ou hospedado (os comentários mencionam GitHub Pages, mas não há arquivo de configuração).
- **[NÃO DETERMINADO]** A correção dos dados da temporada 2026 (pilotos, equipes, números, resultados, datas, classificação, título de Antonelli). Estão como foram escritos nos arquivos.
- **[NÃO DETERMINADO]** Aparência final e comportamento no navegador (a análise foi feita lendo o código, sem renderizar as páginas nem executar o JavaScript), inclusive o suporte de cada navegador a `:has()`, `animation-timeline` e `@view-transition`.
- **[NÃO DETERMINADO]** Como a pasta `TRAÇADO` está nomeada no repositório remoto (o ZIP recebido guarda os nomes em codificação antiga).
- **[NÃO DETERMINADO]** Dimensões e peso ideal das imagens (não foram avaliados).
- **[NÃO DETERMINADO]** Conteúdo e histórico da pasta `.git` (não foi analisada).
- A fonte Titillium Web depende de acesso à internet para ser carregada.

---

## 18. Conclusão

**Pit Lane F1** é um site informativo estático e acadêmico sobre Fórmula 1, com 4 páginas (`index.html`, `login.html`, `cadastro.html`, `admin.html`), 1 folha de estilos (`style.css`), 1 script (`script.js`) e uma pasta de imagens organizada por categoria (`IMAGENS/`). A página inicial apresenta carros, pilotos, classificação (25 pilotos e 11 construtores), 11 equipes, circuitos (com janela de traçado) e o calendário de 23 etapas, com abas, filtros, acordeões e menu responsivo feitos só com HTML e CSS (`:has()`, `:target`, `:checked`), além de efeitos de rolagem em CSS. As telas de login e cadastro são apenas demonstração de interface e não têm menu nem rodapé. A página Admin é a parte dinâmica do projeto: em JavaScript puro, cadastra, pesquisa e exclui usuários, guardando os dados no `localStorage` do navegador. A única dependência externa é a fonte Titillium Web do Google Fonts. O fluxo principal é: o usuário navega pelas seções do `index.html`, pode abrir login e cadastro (cujos envios apenas trocam de página) e pode gerenciar usuários locais na página Admin.
