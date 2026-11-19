# CONTEXTO DO PROJETO — Pit Lane F1

> Documento de referência elaborado a partir da leitura dos arquivos do projeto: `index.html`, `login.html`, `cadastro.html`, `admin.html`, `style.css`, `script.js`, `README.md` e a pasta `IMAGENS/`.
> Esta revisão complementa e atualiza a versão anterior (que cobria apenas `index.html`, `login.html`, `cadastro.html` e `style.css`). Nenhum arquivo de código do projeto foi alterado.

**Legenda usada neste documento**

| Marca | Significado |
|---|---|
| **[IDENTIFICADO]** | Está escrito diretamente nos arquivos. |
| **[INTERPRETAÇÃO]** | Conclusão necessária para explicar o funcionamento, baseada em evidências dos arquivos. |
| **[NÃO DETERMINADO]** | Não dá para saber só com os arquivos recebidos. |

---

## 1. Inventário do projeto

### 1.1 Arquivos recebidos

```
EM_ANDAMENTO/
├── index.html            (509 linhas)
├── login.html            (94 linhas)
├── cadastro.html         (107 linhas)
├── admin.html            (115 linhas)
├── style.css             (470 linhas)
├── script.js             (238 linhas)
├── README.md
├── DOCUMNTOS/
│   └── CONTEXTO_PROJETO.md   (este documento)
└── IMAGENS/
    ├── CARROS/           (3 arquivos)
    ├── PILOTOS/          (4 arquivos)
    ├── MONTADORA/        (4 arquivos)
    ├── CIRCUITO/         (4 arquivos)
    ├── TRAÇADO/          (4 arquivos)
    └── ICONES_REDES/     (4 arquivos)
```

**[IDENTIFICADO]** O nome da pasta de documentação é `DOCUMNTOS` (sem o "E"), exatamente como existe no projeto.

| Tipo | Arquivos | Quantidade |
|---|---|---|
| HTML | `index.html`, `login.html`, `cadastro.html`, `admin.html` | 4 |
| CSS | `style.css` | 1 |
| JavaScript | `script.js` (carregado somente por `admin.html`) | **1** |
| Markdown | `README.md`, `DOCUMNTOS/CONTEXTO_PROJETO.md` | 2 |
| Imagens | 23 arquivos em 6 subpastas de `IMAGENS/` (ver seção 1.3) | 23 |
| JSON / configuração | — | 0 |
| Fontes locais | — | 0 |
| Bibliotecas / frameworks | — | 0 |

### 1.2 Resolução dos caminhos de imagem

**[IDENTIFICADO]** Todas as imagens são referenciadas por caminho relativo iniciado em `./IMAGENS/...` (o comentário do `index.html` explica que o caminho é relativo e sem barra inicial para funcionar no GitHub Pages).

Conferência feita entre os caminhos escritos nos HTML e os arquivos recebidos:

- **As 23 imagens** de `IMAGENS/` (carros, pilotos, montadoras, circuitos, traçados e ícones de redes) são referenciadas no `index.html` e existem na pasta; nenhuma está sem uso. Os nomes batem, incluindo a pasta com cedilha `TRAÇADO` e os arquivos `TRAÇADO_*.png/.jpg/.webp`.
- **[IDENTIFICADO]** O `index.html` (linha da seção hero) referencia `./IMAGENS/TVYSUDS5GVD2JNG3MAEZQXG4PM.avif`, mas **esse arquivo não está entre os arquivos recebidos**. **[NÃO DETERMINADO]** se ele existe no repositório. Se não existir, a foto do hero não carrega (ver 6.5 para o comportamento do CSS nesse caso).

### 1.3 Estrutura da pasta `IMAGENS/`

**[IDENTIFICADO]** As imagens são organizadas por categoria, uma subpasta para cada tipo de conteúdo do site:

| Subpasta | Conteúdo | Arquivos | Usada em |
|---|---|---|---|
| `CARROS/` | Fotos dos carros de 2026 | `LF-26.jpg` (Ferrari SF-26), `MCL-40.jpg` (McLaren MCL40), `W17.webp` (Mercedes W17) | Cards da seção Carros (`.media--car`) |
| `PILOTOS/` | Fotos dos pilotos | `MV.jpg` (Max Verstappen), `Ld.jpg` (Lando Norris), `Cl.jpg` (Charles Leclerc), `LW.webp` (Lewis Hamilton) | Cards da seção Pilotos (`.media--driver`) |
| `MONTADORA/` | Logos das equipes | `SCUDERIA-FERRARI-F1-TEAM.jpg`, `MCLAREN-F1-TEAM.jpg`, `AMG-F1-TEAM.jpeg` (Mercedes), `REDBULL-F1-TEAM.jpg` | Cards da seção Equipes (`.team-logo`) |
| `CIRCUITO/` | Fotos dos autódromos | `INTERLAGOS.jpg`, `MONACO.jpg`, `MONZA.jpg`, `SUZUKA.jpg` | Cards da seção Circuitos (`.circuit .media`) |
| `TRAÇADO/` | Desenhos do traçado (mapa da pista) | `TRAÇADO_INTERLAGOS.png`, `TRAÇADO_MONACO.jpg`, `TRAÇADO_MONZA.png`, `TRAÇADO_SUZUKA.webp` | Janelas de traçado (`.tracado` / `img.pista`) |
| `ICONES_REDES/` | Ícones das redes sociais | `INSTA.webp`, `YOUTUBE.png`, `X.webp`, `TIKTOK.png` | Rodapé do `index.html` |

Observações **[IDENTIFICADO]**:

- Formatos usados: `.jpg`, `.jpeg`, `.png` e `.webp`. O hero referencia um `.avif` (ver 1.2).
- Os nomes dos arquivos de carros e pilotos são abreviações: `LF-26.jpg` é a foto do carro identificado na página como **SF-26**; `Ld.jpg` é Lando Norris; `LW.webp` é Lewis Hamilton. O vínculo correto vem do atributo `alt` e do `data-label` de cada card, não do nome do arquivo.
- Todo `<img>` de conteúdo traz `alt` descritivo; os cards, logos e traçados usam também `loading="lazy"` (o hero não). Os ícones de redes do rodapé são decorativos (`alt=""`).
- O arquivo de ícone do TikTok aparece no rodapé com o texto do link "ttk".

### 1.4 Estrutura de diretórios e dependências de caminho

**[IDENTIFICADO]** Os quatro HTML referenciam `style.css` por caminho relativo simples (`href="style.css"`) e `admin.html` referencia `script.js` (`<script src="script.js" defer>`). Portanto, `style.css` e `script.js` devem ficar na mesma pasta dos HTML. A pasta `IMAGENS/` também fica nessa mesma pasta (caminhos `./IMAGENS/...`).

---

## 2. Finalidade do projeto

**[IDENTIFICADO]** É um **site informativo sobre Fórmula 1**, chamado **Pit Lane F1**. Evidências:

- `<title>`: "Pit Lane F1 | Carros, pilotos, equipes e circuitos".
- `<meta name="description">`: "portal sobre Fórmula 1 com carros, pilotos, equipes, circuitos e calendário da temporada".
- Seções do `index.html`: Sobre a F1, Carros, Pilotos (com classificação), Equipes, Circuitos, Calendário.

**[IDENTIFICADO]** É um **projeto acadêmico**: o rodapé traz "Projeto acadêmico", "ADS", "Web Front End" e "© 2026 Pit Lane F1. Projeto acadêmico."

**[IDENTIFICADO]** As telas de **login** e **cadastro** são **demonstração de interface**. Os próprios arquivos avisam: "Demonstração de interface: não existe autenticação real." (login) e "Demonstração de interface: nenhum dado é enviado ou salvo." (cadastro).

**[IDENTIFICADO]** A página **admin** (`admin.html`) é a única parte do projeto com comportamento programado e dados persistidos: um CRUD simplificado de usuários (cadastrar, listar, pesquisar, excluir) que grava no `localStorage` do navegador.

---

## 3. Visão geral do sistema

### 3.1 O que o usuário consegue fazer

- Ler informações sobre a F1, 3 carros, 4 pilotos, 4 equipes, 4 circuitos e as 23 etapas do calendário 2026.
- Consultar a classificação 2026 de pilotos (com filtro por equipe) e de construtores.
- Abrir acordeões com explicações (fim de semana de GP, pontuação, bandeiras, "nova era de 2026").
- Abrir uma janela com o traçado de cada circuito e filtrar o calendário (todas, realizadas, restantes).
- Navegar entre as seções da página inicial pelo menu, pelos atalhos e pelos botões.
- Abrir as telas de login e cadastro, preencher os campos e enviar o formulário (apenas navega para outra página).
- Na página **Admin**: cadastrar usuários (nome e e-mail), pesquisar, excluir um ou todos. Os dados ficam salvos no navegador.

### 3.2 Telas existentes

| Tela | Arquivo | Usa JavaScript? |
|---|---|---|
| Página inicial (site completo) | `index.html` | Não |
| Entrar | `login.html` | Não |
| Criar conta | `cadastro.html` | Não |
| Administração de usuários | `admin.html` | **Sim** (`script.js`) |

### 3.3 Fluxo de navegação

```
index.html ◄──(menu: Início, F1, Carros, ... → index.html#secao; logo)──► admin.html
    │                                                                        ▲
    │ (botão "Login" do menu)                                                │
    ▼                                                                        │
login.html ──(link "Criar conta")──► cadastro.html                           │
    │  ▲                                  │                                  │
    │  └────────(link "Entrar")───────────┤                                  │
    └──(envio do login)──► index.html     └──(envio do cadastro)──► login.html

Em login.html e cadastro.html o menu também leva ao Admin (admin.html);
"← Voltar ao site" e o logo levam a index.html.
```

**[IDENTIFICADO]** O cabeçalho (`.site-header`) e o menu são repetidos nas quatro páginas. Em `login.html`, `cadastro.html` e `admin.html` os links das seções apontam para `index.html#secao`; no `index.html` apontam para `#secao`. O link "Admin" existe no menu e no rodapé de todas as páginas. Em `admin.html` ele traz `aria-current="page"`.

**[IDENTIFICADO]** Não há ligação funcional entre `cadastro.html` e `admin.html`: o cadastro não grava nada, e o Admin só lê e grava o que foi digitado no próprio formulário do Admin.

---

## 4. Estrutura e responsabilidade dos arquivos

| Arquivo | Responsabilidade | Depende de |
|---|---|---|
| `index.html` | Página principal. Todo o conteúdo informativo (texto e dados) está escrito direto no HTML. | `style.css`, Google Fonts, imagens em `IMAGENS/` |
| `login.html` | Tela de login (formulário com e-mail e senha). | `style.css`, Google Fonts |
| `cadastro.html` | Tela de cadastro (nome, e-mail, telefone, senha e confirmação). | `style.css`, Google Fonts |
| `admin.html` | Página administrativa: formulário de usuário, pesquisa e lista. Estrutura vazia da lista, preenchida pelo JavaScript. | `style.css`, `script.js`, Google Fonts |
| `style.css` | Único arquivo de estilos, usado pelas 4 páginas (inclui os estilos do Admin, bloco 18). | Fontes Montserrat e Oswald (carregadas no `<head>` dos HTML) |
| `script.js` | Lógica do Admin: validação, gravação no `localStorage`, listagem, pesquisa e exclusão. | Os `id` presentes em `admin.html` |
| `README.md` | Apresentação curta do repositório, com acesso a este documento. | — |
| `DOCUMNTOS/CONTEXTO_PROJETO.md` | Este documento. | — |

---

## 5. HTML

### 5.1 Estrutura comum às quatro páginas

**[IDENTIFICADO]** Todas as páginas têm `<!DOCTYPE html>`, `lang="pt-BR"`, `meta charset`, `meta viewport`, `meta description`, `<title>` próprio, as mesmas fontes do Google Fonts e `style.css`. Em comum, também:

- **Sprite de ícones SVG** (`<svg class="sprite" aria-hidden="true">`) no topo do `<body>`, com 5 `<symbol>`: `i-usuario`, `i-bandeira`, `i-instagram`, `i-youtube` e `i-x`. Cada ícone é usado com `<svg class="icone"><use href="#i-nome"></use></svg>` e herda a cor do texto (`currentColor`).
- **Cabeçalho** `header.site-header` com logo "PIT LANE F1" (link), checkbox `#menu-toggle` + `label.menu-btn` (menu mobile sem JavaScript) e `nav aria-label="Menu principal"` com a lista `ul.menu`: Início, F1, Carros, Pilotos, Equipes, Pistas, Calendário, Admin e o botão Login (`.btn-login`, com ícone de usuário).
- **Rodapé** `footer.site-footer` com 4 colunas (`.footer-grid`): descrição, Navegação, Redes e Informações, além da linha final `.footer-fim`.

### 5.2 `index.html`

Estrutura (nesta ordem):

| Bloco | ID | Conteúdo |
|---|---|---|
| `<header class="site-header">` | — | Logo, menu (7 âncoras + Admin + Login). |
| Hero | `inicio` | `<img class="hero-bg">`, título, texto, 2 botões, 4 números (`.stats`) e uma nota (`.nota`). |
| Atalhos (`div.atalhos`) | — | 5 links (`.atalho`): Calendário, Pilotos, Equipes, Circuitos e Carros, cada um com o ícone de bandeira. |
| Sobre a Fórmula 1 | `f1` | Texto + 6 cards informativos (`.info`: FIA, Grandes Prêmios, Pilotos, Construtores, Pontuação, Pit Stop) + 4 acordeões (`details`). |
| Carros | `carros` | 3 cards: Ferrari SF-26, McLaren MCL40, Mercedes W17. |
| Pilotos | `pilotos` | 4 cards (Verstappen, Norris, Leclerc, Hamilton) + bloco de classificação (`#classificacao`). |
| Equipes | `equipes` | 4 cards: Ferrari, McLaren, Mercedes, Red Bull Racing. |
| Circuitos | `pistas` | Lista de "chips" + 4 cards (Interlagos, Mônaco, Monza, Suzuka) + 4 janelas de traçado. |
| Calendário | `calendario` | Caixa de destaque, filtro e lista ordenada (`<ol class="calendario">`) com 23 etapas. |
| `<footer class="site-footer">` | — | Descrição, navegação, redes, informações. |

**Hero.** A foto é uma tag `<img class="hero-bg" src="./IMAGENS/TVYSUDS5GVD2JNG3MAEZQXG4PM.avif">` com `alt`. Os 4 números (`.stats`) são: 1950 (ano de fundação), 20+ (GPs por ano), 11 (equipes do grid 2026) e 17 (etapas disputadas até 11/10). A nota abaixo informa "Dados conferidos em 15/10/2026; mudam a cada corrida."

**Sobre a F1 e acordeões.** Os acordeões usam o elemento nativo `<details>/<summary>`, que abre e fecha sem JavaScript: "Como é um fim de semana de GP" (cita as 6 sprints de 2026: China, Miami, Canadá, Grã-Bretanha, Países Baixos e Singapura), "Como funciona a pontuação" (25-18-15-12-10-8-6-4-2-1 e sprint 8 a 1), "O que significam as bandeiras" e "A nova era de 2026" (novos motores, Audi e Cadillac, 11 equipes, Madri no calendário, Zandvoort pela última vez).

**Carros.** Cada card tem `div.media.media--car` (com `data-label` e `<img>`), `p.tag` (equipe · ano), `h3` com o modelo, `p.car-pilotos` com os pilotos e o link "Ver detalhes →" (todos apontam para `#equipes`). Somente o card da McLaren tem um parágrafo extra ("Identificada pelo laranja papaia.").

**Pilotos.** Cada card (`article.card.driver`) tem a foto, o número do piloto (`span.driver-num`: Verstappen 3, Norris 1, Leclerc 16, Hamilton 44), a equipe (`.tag`), nome em `h3` com o primeiro nome em `<span>`, país, uma frase de destaque e a linha `p.posicao` com colocação, pontos e vitórias em 2026.

**Classificação 2026 (`#classificacao`).** Estrutura **[IDENTIFICADO]**:

- Título "Classificação 2026 após o GP de Singapura" e uma `caixa-destaque` com o líder do campeonato (Kimi Antonelli, Mercedes, 340 pontos, 8 vitórias).
- **Duas abas** (Pilotos / Construtores): `input[type=radio][name="f-tab"]` (`#tab-p`, `#tab-c`) com `label` associado.
- **Filtro por equipe** (somente na aba Pilotos): 12 rádios `name="f-eq"` — `#t-todas`, `#t-mercedes`, `#t-ferrari`, `#t-mclaren`, `#t-redbull`, `#t-racingbulls`, `#t-alpine`, `#t-haas`, `#t-audi`, `#t-williams`, `#t-aston`, `#t-cadillac`.
- **Painel de pilotos** (`.painel-p`): lista ordenada `ol.rank.rank-p` com 23 pilotos; cada `<li>` tem `data-t="equipe"` (usado pelo filtro) e as células `.pos`, `.nome` (`strong` + `small` com país e equipe), `.vit` e `.pts`.
- **Painel de construtores** (`.painel-c`): lista `ol.rank` com 11 equipes (posição, nome, vitórias, pontos).
- **[IDENTIFICADO]** Os totais da tabela de construtores batem com a soma dos pilotos de cada equipe (por exemplo Mercedes: 340 + 238 = 578 pontos e 8 + 3 = 11 vitórias; Ferrari: 229 + 215 = 444).
- Há um comentário HTML com a fonte ("Crash.net, atualizado em 11/10/2026") em um `<p class="nota">` que está **comentado** e, portanto, não aparece na página.

**Equipes.** Cada card traz `div.team-logo` com `<img>` do logo e `dl.dados` com Pilotos, Carro e Sede (Ferrari: Leclerc e Hamilton, SF-26, Maranello; McLaren: Norris e Piastri, MCL40, Woking; Mercedes: Russell e Antonelli, W17, Brackley; Red Bull Racing: Verstappen e Hadjar, RB22, Milton Keynes). **[IDENTIFICADO]** Só 4 das 11 equipes do grid têm card nesta seção.

**Circuitos.** A lista `ul.chips` tem 4 âncoras (`#interlagos`, `#monaco`, `#monza`, `#suzuka`) que levam ao card do circuito. Cada `article.card.circuit` traz foto, país/cidade (`.tag`), nome, ficha técnica (`.ficha`: extensão em km e número de curvas), descrição e o botão "Ver circuito", que aponta para `#tracado-nome`.

| Circuito | km | Curvas |
|---|---|---|
| Interlagos | 4,309 | 15 |
| Mônaco | 3,337 | 19 |
| Monza | 5,793 | 11 |
| Suzuka | 5,807 | 18 |

**Janelas de traçado (`.tracado`).** Quatro `div` (`#tracado-interlagos`, `#tracado-monaco`, `#tracado-monza`, `#tracado-suzuka`) com `role="dialog"` e `aria-labelledby`. Cada uma contém: um link de fundo `.tracado-fundo` e um link `.tracado-fechar` (✕), ambos com `aria-label="Fechar traçado"` e `href` de volta ao card do circuito; a caixa `.tracado-caixa` com `p.tag`, `h3`, `<img class="pista">` e a nota "Imagem ilustrativa do traçado, sem escala." A abertura e o fechamento são feitos só por CSS (ver 6.4).

**Calendário.** Estrutura **[IDENTIFICADO]**:

- `caixa-destaque` "Próxima corrida": GP do Brasil, Grande Prêmio de São Paulo, 08 de novembro de 2026.
- Filtro com 3 rádios `name="f-cal"` (`#c-todas` "Todas (23)", `#c-real` "Realizadas (17)", `#c-prox` "Restantes (6)").
- `ol.calendario` com 23 `li.corrida`, cada um com número (`.num`), GP e país, circuito e cidade, data (`.data`) e status (`.status`). Seis etapas trazem "com sprint" na data (China, Miami, Canadá, Grã-Bretanha, Países Baixos e Singapura, o que confere com o acordeão da seção F1).
- Classes de estado: `corrida--realizada` (etapas 01 a 17), `corrida--Realizada` com R maiúsculo (etapas 18 e 19), `corrida--proxima` (20, Brasil) e `corrida--breve` (21 a 23). Ver 6.6 e 16 para a consequência dessa grafia.
- Nota final sobre cancelamentos (Bahrein e Arábia Saudita), GP do Bahrein disputado em Sepang e Catar/Abu Dhabi sujeitos a confirmação.

**Rodapé do `index.html`.** Redes com **links reais** (Instagram `instagram.com/f1`, YouTube `@Formula1`, X `x.com/F1` e TikTok `@f1`), cada um com `<img class="icone">` decorativo (`alt=""`, `aria-hidden="true"`) apontando para `IMAGENS/ICONES_REDES/`. Em "Informações": Projeto acadêmico, ADS, Web Front End, "Desenvolvido por: JOSE GILSON CAVALCANTE FILHO" e um link "Currículo" com `href="URL_DO_CURRICULO"` (valor ainda não preenchido).

**Elementos semânticos usados [IDENTIFICADO]:** `header`, `nav`, `main`, `section`, `article`, `footer`, `ol`, `ul`, `dl/dt/dd`, `details/summary`, `h1` a `h3`. Há `aria-label`, `aria-labelledby`, `aria-hidden`, `role="radiogroup"`, `role="dialog"`, `role="note"` em vários elementos.

**Menu mobile sem JavaScript [IDENTIFICADO]:** `<input type="checkbox" id="menu-toggle" class="menu-toggle" aria-label="Abrir menu">` escondido e `<label for="menu-toggle" class="menu-btn">` com um `<span class="sr-only">`. O CSS usa o estado `:checked` do checkbox para abrir o menu e desenha o ícone ☰/✕ por `::before`.

**Imagens [IDENTIFICADO]:** o hero, os cards de carros, pilotos e circuitos, os logos das equipes, as janelas de traçado e os ícones do rodapé usam a tag `<img>`. Cada `.media` mantém um `data-label` (ex.: "SF-26", "MV", "INTERLAGOS") exibido atrás da foto como texto de reserva.

**Links do menu (no `index.html`):** `#inicio`, `#f1`, `#carros`, `#pilotos`, `#equipes`, `#pistas`, `#calendario`, `admin.html` e `login.html`.

### 5.3 `login.html`

- `<form class="form-card" action="index.html">` dentro de `<main class="auth">`.
- Campos: **E-mail** (`type="email"`, `required`, id `email`, `autocomplete="email"`) e **Senha** (`type="password"`, `required`, id `senha`, `autocomplete="current-password"`).
- Botão "Entrar" (`type="submit"`).
- Aviso visível `p.aviso[role="note"]`: demonstração de interface.
- Links: "Criar conta" (`cadastro.html`), "← Voltar ao site" (`index.html`). **[IDENTIFICADO]** A recuperação de senha agora é um `<span class="pendente">` com o texto "Recuperação de senha indisponível nesta demonstração" (não é mais um link `#`).
- **[IDENTIFICADO]** O arquivo começa com `<<!DOCTYPE html>` (há um `<` a mais antes do doctype, na linha 1). **[INTERPRETAÇÃO]** Pela especificação HTML, um caractere antes do doctype leva o navegador ao modo de compatibilidade (*quirks mode*) e o `<` pode aparecer como texto na página. Não foi renderizada a página para confirmar o efeito visual. Os demais HTML começam com `<!DOCTYPE html>` correto.

### 5.4 `cadastro.html`

- `<form class="form-card" action="login.html">` dentro de `<main class="auth">`.
- Campos (5): **Nome** (`text`, `required`, id `nome`), **E-mail** (`email`, `required`, id `email`), **Telefone** (`tel`, `required`, id `telefone`, `inputmode="tel"`, com `pattern="\(?\d{2}\)?\s?9?\d{4}-?\d{4}"` e `title` de ajuda), **Senha** (`password`, `required`, `minlength="8"`, `aria-describedby="dica-senha"`, dica "Use pelo menos 8 caracteres.") e **Confirmar senha** (`password`, `required`, `minlength="8"`, id `senha2`).
- Botão "Cadastrar".
- Links: "Entrar" (`login.html`), "← Voltar ao site" (`index.html`).
- Aviso visível: "Demonstração de interface: nenhum dado é enviado ou salvo."

**[IDENTIFICADO]** Nos formulários de login e cadastro, os `<input>` **não têm atributo `name`** (os únicos `name` nesses arquivos pertencem às `<meta>`), e os comentários dos arquivos confirmam: "os campos não têm 'name', então nenhum dado é enviado".

### 5.5 `admin.html`

Estrutura em ordem:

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
- O rodapé do `admin.html` (como o de `login.html` e `cadastro.html`) usa os ícones SVG do sprite, links de redes com `href="#"` e os textos-modelo `NOME_1, NOME_2, NOME_3` e `URL_DO_CURRICULO` ainda não substituídos.

---

## 6. CSS (`style.css`)

### 6.1 Organização

O arquivo tem 470 linhas e é dividido em blocos numerados, listados no comentário do topo: 1 Reset, 2 Variáveis, 3 Base, 4 Header, 5 Hero, 6 Botões, 7 Seções, 8 Cards, 9 Carros, 10 Pilotos, 11 Equipes, 12 Circuitos (mais **12b** Traçado do circuito), 13 Calendário, 14 Formulários, 15 Footer, 16 Responsivo, **17 Filtros, classificação e acordeões** e **18 Ícones, utilitários e página Admin**. Os blocos 17 e 18 ficam depois do bloco 16 (responsivo) no arquivo, e o bloco 18 tem seus próprios `@media`.

### 6.2 Variáveis (bloco 2, `:root`)

| Variável | Valor | Função |
|---|---|---|
| `--bg-primary` | `#0a0a0c` | Fundo principal (preto). |
| `--bg-secondary` | `#111115` | Fundo das seções alternadas (`.section--alt`). |
| `--bg-card` | `#18181d` | Fundo de cards, atalhos, listas e painéis. |
| `--accent` | `#e10600` | Vermelho de destaque (botões, filetes, ícones). |
| `--accent-dark` | `#a80500` | Vermelho escuro (bordas, hover de botão). |
| `--accent-text` | `#ff5a52` | Vermelho claro para textos pequenos (contraste). |
| `--text-primary` | `#f5f5f7` | Texto principal. |
| `--text-secondary` | `#a8a8b3` | Texto secundário. |
| `--metal` | `#c9ccd1` | Cinza metálico (rótulos, contornos de botão). |
| `--border` | `#2a2a32` | Bordas. |
| `--shadow` | `0 10px 30px rgba(0,0,0,.45)` | Sombra padrão. |
| `--radius` | `12px` | Arredondamento padrão. |
| `--ease` | `.3s ease` | Transição padrão. |
| `--fonte` | Montserrat, "Segoe UI", Arial, sans-serif | Fonte do texto. |
| `--fonte-titulo` | Oswald, Montserrat, "Segoe UI", Arial, sans-serif | Fonte dos títulos `h1`, `h2` e `h3`. |

O comentário do bloco indica que a paleta e as medidas devem ser alteradas somente ali.

### 6.3 Paleta de cores

A identidade visual é **escura com vermelho de corrida**: fundos quase pretos (`--bg-primary`, `--bg-secondary`, `--bg-card`), vermelho `--accent` como cor de ação e destaque, e tons de cinza para texto e bordas. Existem ainda cores avulsas, escritas direto no CSS: `#2a1010` (início do degradê avermelhado de `.atalho:first-child`, `.info--destaque`, `.caixa-destaque` e `.corrida--proxima`), `#1e1e25` (fundo do `.corrida:hover`), `#050506` (fundo do rodapé), `#7a7a86` (cor dos placeholders) e `#ff8a4d` (laranja de campo inválido).

### 6.4 Tipografia

- **Texto:** Montserrat (pesos 400, 700 e 900; itálico 700 e 900), definida em `body` por `--fonte`.
- **Títulos:** Oswald (pesos 500 e 700), aplicada a `h1, h2, h3` por `--fonte-titulo`, com `text-transform: uppercase` e `letter-spacing: .02em`.
- Ambas são carregadas do Google Fonts no `<head>` de cada HTML. Se falharem, o CSS cai para as fontes do sistema.
- O estilo "corrida" usa muito `font-style: italic` e `font-weight: 900` (logo, números, títulos de seção, ficha técnica, `.stats strong`).
- Tamanhos fluidos com `clamp()`: título do hero `clamp(2.6rem, 7vw, 5.2rem)`, títulos de seção `clamp(1.9rem, 4vw, 2.8rem)`, `.caixa-destaque strong` `clamp(1.3rem, 4vw, 2rem)`, `.classif-titulo` `clamp(1.4rem, 3vw, 2rem)`.
- `body` usa `overflow-wrap: break-word` e `overflow-x: clip` para evitar estouro horizontal em telas pequenas.

### 6.5 Componentes principais

| Classe / ID | Função na interface |
|---|---|
| `.container` | Largura `min(1150px, 100% - 40px)`, centralizada (16px de margem em ≤ 480px). |
| `.site-header`, `.header-bar`, `.menu`, `.btn-login` | Cabeçalho fixo no topo (`position: sticky`), com desfoque (`backdrop-filter`), altura 64px e menu horizontal. |
| `.menu-toggle`, `.menu-btn` | Checkbox escondido e botão ☰/✕ do menu mobile (só aparecem em ≤ 850px). |
| `.hero`, `img.hero-bg`, `.stats`, `.atalhos`, `.atalho` | Seção inicial, foto do carro, números e atalhos. |
| `.btn`, `.btn-primary`, `.btn-outline`, `.btn-sm` | Botões (sólido, contorno e pequeno). |
| `.section`, `.section--alt`, `.section-head`, `.grid` | Seções, seções com fundo alternado, cabeçalho de seção e grade responsiva de cards. |
| `.sobre`, `.sobre-cards`, `.info`, `.info--largo`, `.info--destaque` | Bloco "Sobre a F1" e seus cards com hierarquia. |
| `.card`, `.card-body`, `.media`, `.tag`, `.link-seta`, `.dados` | Card reutilizado em carros, pilotos, equipes e circuitos. |
| `.media--car`, `.media--driver`, `.driver-num`, `.car-pilotos`, `.posicao` | Variações do card de carro e de piloto. |
| `.team-logo` | Área do logo da equipe. |
| `.chips`, `.circuit`, `.ficha` | Lista de circuitos e ficha técnica (km e curvas). |
| `.tracado`, `.tracado-fundo`, `.tracado-caixa`, `.tracado-fechar`, `.pista` | Janela (modal) com o traçado do circuito. |
| `.calendario`, `.corrida`, `.num`, `.data`, `.status`, `.cal` | Linhas do calendário e seu contêiner. |
| `.filtros`, `.classif`, `.rank`, `.rank-cab`, `.caixa-destaque` | Abas, filtros, tabelas de classificação e caixas de destaque. |
| `.acordeao` | Acordeões (`details`). |
| `.auth`, `.form-card`, `.campo`, `.aviso`, `.dica`, `.pendente`, `.form-links` | Telas de login e cadastro. |
| `.admin-painel`, `.admin-form`, `.admin-botoes`, `.admin-msg`, `.admin-msg--erro`, `.admin-ferramentas`, `.lista-usuarios`, `.usuario`, `.usuario-info`, `.usuario-data`, `.usuario-nome`, `.usuario-email`, `.admin-vazio` | Página Admin. |
| `.sprite`, `.icone`, `.icone-atalho`, `.rede`, `.sr-only`, `[hidden]` | Ícones SVG e utilitários. |
| `.site-footer`, `.footer-grid`, `.footer-fim` | Rodapé. |

**Hero em detalhe [IDENTIFICADO].** Como a foto é uma `<img class="hero-bg">`, o CSS usa `img.hero-bg` (no desktop: posicionada à direita, `width: 62%`, `object-fit: cover`, `z-index: -2`) e recria o degradê escuro, o brilho vermelho e as listras inclinadas nos pseudo-elementos `.hero:has(>img.hero-bg)::before` e `::after` (`z-index: -1`). Se a foto falhar ao carregar, aparece o fundo reserva da própria `<img>` (degradê radial). Em ≤ 850px a foto sai do fundo e vira um bloco no topo (`position: static`, `aspect-ratio: 16/10`).

**Imagens nos cards [IDENTIFICADO].** `.media` tem proporção fixa (`aspect-ratio: 16/10`; carros 4/3; pilotos 4/5 com `max-height: 520px`). `.media>img` ocupa 100% da caixa (`position: absolute; inset: 0; object-fit: cover`), por isso fotos de tamanhos diferentes não deformam o card. Pilotos usam `object-position: center top` para manter o rosto visível. Os logos das equipes usam `object-fit: contain` (sem corte). As janelas de traçado usam `object-fit: contain` com `max-height: min(60vh, 520px)`.

**Imagem por variável (legado).** `.media::before` e `.hero-bg` (sem `img`) ainda declaram `background: var(--img, none)`. **[INTERPRETAÇÃO]** Como nenhum HTML atual define `--img`, essas regras existem como alternativa herdada da versão anterior do projeto e não produzem imagem hoje. O mesmo vale para `.team-logo span` (nenhum `.team-logo` atual contém `<span>`).

### 6.6 Técnicas de layout e interação [IDENTIFICADO]

**Flexbox** (header, menu, botões, filtros, chips, `#equipes .card` na horizontal, `.admin-ferramentas`, `.admin-botoes`) e **CSS Grid** (`.grid` de cards, `.sobre`, `.sobre-cards`, `.stats`, `.atalhos`, `.corrida`, `.rank`, `.footer-grid`, `.auth`, `.admin-form`, `.lista-usuarios`, `.usuario`, `.ficha`).

Exemplo do grid responsivo: `.grid{display:grid;gap:24px;grid-template-columns:repeat(auto-fit,minmax(min(100%,250px),1fr))}` — o navegador decide quantas colunas cabem, sem media query. Carros (300px), pilotos (230px) e equipes (440px) ajustam o mínimo da coluna.

**Mecanismos "sem JavaScript"** (todos dependem de `:has()`, `:target` ou `:checked`):

| Recurso | Como funciona no CSS |
|---|---|
| Menu hambúrguer | `.menu-toggle:checked~nav .menu{display:flex}` |
| Link ativo do menu | `body:has(#f1:target) .menu a[href="#f1"]`, etc.; `body:not(:has(:target))` marca "Início" |
| Destaque de circuito | `.circuit:target{border-color:var(--accent)}` |
| Janela de traçado | `.tracado{display:none}` / `.tracado:target{display:grid}`; `body:has(.tracado:target){overflow:hidden}` trava a rolagem |
| Abas Pilotos/Construtores | `.classif:has(#tab-c:checked) .painel-p`, etc. |
| Filtro por equipe | 11 regras do tipo `.classif:has(#t-ferrari:checked) .rank-p li:not([data-t="ferrari"]){display:none}` |
| Filtro do calendário | `.cal:has(#c-real:checked) .corrida:not(.corrida--realizada){display:none}` e `.cal:has(#c-prox:checked) .corrida--realizada{display:none}` |
| Acordeões | `details[open]` + ícone "+" / "−" via `summary::after` |
| Campo inválido | `.campo input:not(:placeholder-shown):invalid{border-color:#ff8a4d}` |
| Página atual no menu | `.menu a[aria-current="page"]` |

**Efeitos de `:hover` e `:focus` [IDENTIFICADO]:**

- `.card:hover, .card:focus-within`: sobe 6px, muda a cor da borda, aumenta a sombra e a linha vermelha inferior (`.card::after`) cresce até 100% da largura. A foto ganha zoom (`.card:hover .media>img{transform:scale(1.06)}`).
- `.atalho:hover`, `.info:hover`: sobem 4px e a borda ganha cor.
- `.corrida:hover`: desloca 6px para a direita e clareia o fundo.
- `.btn-primary:hover` / `.btn-outline:hover`: sobem 3px, com sombra vermelha no primário.
- `.menu a:hover`: sublinhado vermelho animado (`::after` com `scaleX`).
- `.link-seta:hover`: aumenta o espaçamento entre letras.
- `.chips a:hover`, `.tracado-fechar:hover`: fundo vermelho.
- `:focus-visible` global: contorno de 3px em `--accent-text`; `.campo input:focus` troca a borda e cria um anel (`box-shadow`) vermelho; `.filtros input:focus-visible+label` e `.menu-toggle:focus-visible+.menu-btn` têm contorno próprio.

**Funções e propriedades modernas usadas:** `clamp()`, `min()`, `calc()`, `aspect-ratio`, `object-fit`, `backdrop-filter`, `-webkit-text-stroke` (número dos pilotos), unidade `dvh`, `:has()` e variáveis CSS.

### 6.7 Animações [IDENTIFICADO]

| `@keyframes` | Usado em | Efeito |
|---|---|---|
| `revela` | `.card, .info, .corrida, .atalho` (`animation: revela .6s ease backwards`) | Elementos sobem e aparecem ao carregar a página. |
| `entrada` | `.form-card` | Entrada do cartão de login/cadastro. |
| `tracado-fundo` | `.tracado-fundo` | Escurecimento gradual do fundo da janela. |
| `tracado-entra` | `.tracado-caixa` | Caixa do traçado sobe e cresce levemente. |

Há também transições (`transition`) com `var(--ease)` em botões, cards, links e campos. `@media (prefers-reduced-motion: reduce)` aparece **duas vezes**: no bloco 12b (remove as animações do traçado) e no final do arquivo (zera `animation` e `transition` de todos os elementos e volta `scroll-behavior` para `auto`).

### 6.8 Responsividade (media queries) [IDENTIFICADO]

O CSS é "desktop primeiro" (apenas `max-width`):

| Condição | O que muda |
|---|---|
| `max-width: 1024px` | "Sobre" vira 1 coluna; rodapé vira 2 colunas. |
| `max-width: 850px` | Aparece o botão ☰ e o menu vira lista vertical; seções com menos espaçamento; calendário em 2 linhas por corrida; hero com a foto no topo; atalhos em 2 colunas. |
| `max-width: 700px` | Menos espaçamento nas seções; cards "Sobre" em 1 coluna; calendário em coluna compacta; rodapé em 1 coluna; formulário com menos padding; formulário do Admin em 1 coluna e painel com menos padding. |
| `max-width: 480px` | Margens laterais de 16px; atalhos em 1 coluna; cards de equipe voltam para coluna; lista de usuários do Admin em 1 coluna e botões do Admin em largura total. |
| `max-width: 360px` | Título do hero e logo menores; formulário e título com padding/fonte reduzidos. |
| `prefers-reduced-motion: reduce` | Desativa animações e transições. |

### 6.9 Classes usadas no HTML e comportamento no CSS

- **[IDENTIFICADO]** A versão anterior deste documento dizia que `corrida--realizada` não tinha regra CSS. Isso mudou: ela agora é usada pelos **filtros do calendário** (`.cal:has(#c-real:checked) .corrida:not(.corrida--realizada)` e `.cal:has(#c-prox:checked) .corrida--realizada`). Ela continua sem estilo visual próprio.
- **[IDENTIFICADO]** As etapas 18 e 19 usam `corrida--Realizada` (R maiúsculo). **[INTERPRETAÇÃO]** Seletores de classe são sensíveis a maiúsculas em páginas em modo padrão (o `index.html` tem `<!DOCTYPE html>` correto), então essas duas linhas **não** são alcançadas pelo seletor `.corrida--realizada`. Na prática: no filtro "Realizadas (17)" elas somem (aparecem só as etapas 01 a 17) e no filtro "Restantes (6)" aparecem junto com as etapas 20 a 23, mesmo com o rótulo "Realizada" no texto do status. Isso coincide com os números dos rótulos dos filtros (17 e 6), mas contradiz o texto de status das etapas 18 e 19.
- **[IDENTIFICADO]** O texto do status da etapa 20 está escrito "Proxima" (sem acento) no HTML.
- `corrida--proxima` e `corrida--breve` têm regras próprias (vermelho e contorno metálico).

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

O `script.js` depende dos nove `id` de `admin.html` (seção 7.1) e das classes `usuario`, `usuario-info`, `usuario-data`, `usuario-nome`, `usuario-email`, `admin-msg--erro`, `btn`, `btn-outline` e `btn-sm`, estilizadas em `style.css` (bloco 18). Renomear qualquer um desses `id` ou classes sem ajustar o script quebra a página. A guarda `if (formulario && lista)` impede que a inicialização aconteça em página sem esses elementos; porém as buscas por `getElementById` do topo do arquivo não têm guarda e, em uma página sem os elementos, devolveriam `null`. Hoje isso não ocorre, pois o script só é carregado no `admin.html`.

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
| CSS3 | `style.css` | Variáveis, Flexbox, Grid, `:has()`, `:target`, media queries, animações |
| JavaScript (puro) | `script.js` | DOM, `localStorage`, `JSON`, `Date`, expressão regular, `confirm()` |
| Web Storage (`localStorage`) | `script.js` (Admin) | `localStorage.getItem / setItem / removeItem` |
| **Google Fonts — Montserrat e Oswald** (externas) | As 4 páginas | `<link>` para `fonts.googleapis.com` e `fonts.gstatic.com` no `<head>`; usadas por `--fonte` e `--fonte-titulo` |
| Links externos de redes sociais | Rodapé do `index.html` | Instagram, YouTube, X e TikTok da conta oficial da F1 |

**[IDENTIFICADO]** Não há frameworks, bibliotecas, CDNs de scripts, APIs, nem ferramentas de build visíveis nos arquivos. A versão anterior deste documento citava a fonte Titillium Web; os arquivos atuais usam Montserrat e Oswald.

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
index.html / login.html / cadastro.html / admin.html
 ├── style.css
 │     └── fontes Montserrat e Oswald (declaradas em --fonte e --fonte-titulo; carregadas pelo <link> dos HTML)
 ├── Google Fonts (externo, carregado no <head>)
 ├── IMAGENS/... (index.html: <img> com caminhos ./IMAGENS/...)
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
| Destaque do link ativo | `style.css` | `:target` + `body:has(...)`. |
| Menu hambúrguer (≤ 850px) | HTML + `style.css` | Checkbox + `:checked`. |
| Acordeões | `index.html` | `<details>/<summary>` nativos. |
| Cards de conteúdo | `index.html` | Dados escritos no HTML; imagens com `<img>` e texto de reserva em `data-label`. |
| Classificação com abas | `index.html` + `style.css` | Rádios `f-tab` + `:has(:checked)`. |
| Filtro de pilotos por equipe | `index.html` + `style.css` | Rádios `f-eq` + atributo `data-t` de cada `<li>`. |
| Seleção de circuito por chips | `index.html` + `style.css` | Chip leva ao card (`#interlagos` etc.) e `:target` destaca a borda. |
| Janela de traçado do circuito | `index.html` + `style.css` | "Ver circuito" → `#tracado-nome` → `:target` exibe a janela; fundo e ✕ voltam ao card. |
| Filtro do calendário | `index.html` + `style.css` | Rádios `f-cal` + `:has(:checked)` (ver 6.9 sobre as etapas 18 e 19). |
| Calendário com estados visuais | `index.html` + `style.css` | `--proxima` (vermelho), `--breve` (borda metálica), `--realizada` (usada pelo filtro). |
| Login (interface) | `login.html` | Campos obrigatórios, e-mail com validação nativa; envia para `index.html`. |
| Cadastro (interface) | `cadastro.html` | Campos obrigatórios, telefone com `pattern`, senha com mínimo de 8 caracteres; envia para `login.html`. |
| **Cadastro de usuários (Admin)** | `admin.html` + `script.js` | Valida nome e e-mail, grava no `localStorage` e exibe na lista. |
| **Pesquisa de usuários** | `admin.html` + `script.js` | Filtra por nome ou e-mail, sem diferenciar acentos e maiúsculas, a cada tecla. |
| **Exclusão individual e total** | `admin.html` + `script.js` | Botão "Excluir" por item; "Excluir todos" com `confirm()`. |
| Layout responsivo | `style.css` | 5 breakpoints + `auto-fit` + `prefers-reduced-motion`. |

### 12.2 Funcionalidades NÃO existentes (apesar de sugeridas pela interface)

- Autenticação real e criação real de conta (login e cadastro não verificam nem gravam nada).
- Recuperação de senha (apenas o texto "indisponível nesta demonstração").
- Conferência de "Senha" igual a "Confirmar senha": **não há mecanismo** (sem script e sem `pattern` que compare os campos).
- Controle de acesso ao Admin: **não há**; qualquer pessoa que abra `admin.html` vê e altera os dados (não existe vínculo com o login).
- Edição de um usuário já cadastrado no Admin (só cadastrar, pesquisar e excluir).
- Verificação de e-mail duplicado no Admin (o código não faz essa checagem).
- Ligação entre o cadastro (`cadastro.html`) e a lista do Admin.
- Redes sociais nas páginas `login.html`, `cadastro.html` e `admin.html`: os links continuam `href="#"` (apenas o rodapé do `index.html` tem links reais).
- Link "Currículo" (`URL_DO_CURRICULO`): ainda sem destino real.
- "Ver detalhes →" dos carros só leva à seção `#equipes`; não existe página de detalhes.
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

**Regras visuais:** borda laranja em campo preenchido e inválido; classe da etapa (`--proxima`, `--breve`) define cor/estado no calendário; destaque vermelho às três primeiras posições da classificação (`.rank li:nth-child(-n+3) .pos`).

---

## 14. Telas e interfaces

### `index.html`
Finalidade: apresentar a F1. Elementos: ver seção 5.2. Navegação: âncoras internas, `admin.html` e `login.html` (menu).

### `login.html`
Finalidade: tela de entrada (demonstração). Elementos: card centralizado com título "Entrar", aviso, 2 campos, botão e links. Navegação: `index.html` (logo, envio e "Voltar ao site"), `cadastro.html`, `admin.html` (menu).

### `cadastro.html`
Finalidade: tela de criação de conta (demonstração). Elementos: card centralizado com título "Criar conta", aviso, 5 campos (nome, e-mail, telefone, senha, confirmar senha) e botão. Navegação: `login.html` (envio e "Entrar"), `index.html`, `admin.html` (menu).

### `admin.html`
Finalidade: administrar usuários guardados no navegador. Elementos: painel com formulário (nome, e-mail, Cadastrar, Limpar), mensagem de status, pesquisa, "Excluir todos" e lista de usuários (data e hora, nome, e-mail e botão Excluir), ou a mensagem de lista vazia. Navegação: menu e rodapé para `index.html` (e âncoras) e `login.html`.

---

## 15. Arquitetura identificada

**[IDENTIFICADO]** **Site estático de múltiplas páginas: HTML + CSS, com um único script de front-end (`script.js`) usado apenas pela página Admin.** Sem backend, sem API e sem banco de dados; a persistência do Admin é feita no `localStorage` do navegador. Uma única folha de estilos compartilhada pelas 4 páginas.

---

## 16. Pontos importantes para manutenção

- **Arquivo central de estilos:** `style.css`. Cores e medidas ficam no bloco `:root` (bloco 2).
- **Ponto de entrada:** `index.html`. As telas de login, cadastro e Admin são acessadas pelo menu.
- **Atualizar conteúdo:** os dados (carros, pilotos, classificação, equipes, circuitos, calendário, números do hero) estão escritos direto no HTML. Os comentários do `index.html` indicam onde editar.
- **Foto do hero ausente:** `./IMAGENS/TVYSUDS5GVD2JNG3MAEZQXG4PM.avif` não consta entre os arquivos recebidos (ver 1.2). Confira se foi enviada ao repositório.
- **Calendário e dados da temporada:** o calendário traz datas reais para as 23 etapas; só Catar e Abu Dhabi estão "(a confirmar)". Há pontos de atenção **[IDENTIFICADO]**: (a) os textos de data de conferência ("Dados conferidos em 15/10/2026", "17 etapas até 11/10", classificação "após o GP de Singapura") são anteriores às etapas 18 e 19, marcadas como "Realizada"; (b) as etapas 18 e 19 usam `corrida--Realizada` (R maiúsculo), o que as tira do filtro "Realizadas" (ver 6.9); (c) a etapa 20 tem o status "Proxima" sem acento; (d) a caixa de destaque chama Antonelli de "Atual Campeão mundial de 2026" e, ao mesmo tempo, diz que ele "pode garantir o título já no GP dos Estados Unidos", etapa que o calendário já marca como realizada. Os comentários do `index.html` pedem conferência em formula1.com antes de apresentar. **Este documento não verificou a correção desses dados.**
- **`login.html` começa com `<<!DOCTYPE html>`** (um `<` a mais). Ver 5.3.
- **Comentários desatualizados no código [IDENTIFICADO]:** alguns comentários descrevem o funcionamento antigo, por exemplo "salve em img/equipes/", "IMAGENS/TRACADO/TRACADO_NOME.png" (a pasta real é `IMAGENS/TRAÇADO/` com cedilha), "troque o caminho em --img no HTML" (o hero e os cards usam `<img>`), e o comentário do `cadastro.html` menciona "tipos (email, tel)". Valem os caminhos e a estrutura descritos neste documento.
- **Imagens:** carregadas por `<img>` com `loading="lazy"`. Sem foto, aparece o texto de `data-label` (nos cards `.media`). Nomes de arquivos de carros/pilotos são abreviados (ver 1.3).
- **Menu, abas, filtros e janelas** dependem de `:has()`, `:target` e `:checked`. Qualquer mudança em IDs de seção, em `name`/`id` dos rádios (`f-tab`, `f-eq`, `f-cal`, `tab-*`, `t-*`, `c-*`), em `data-t` ou na ordem `input → label → nav` do cabeçalho pode quebrar o recurso. Ao adicionar uma equipe ao filtro de pilotos, é preciso criar o rádio, o `label` **e** a regra CSS correspondente em `style.css` (bloco 17).
- **Admin:** depende dos `id` listados em 7.1 e das classes do bloco 18 do CSS. A chave `"usuarios"` do `localStorage` é a única fonte de dados; limpar os dados do navegador apaga todos os usuários.
- **Rodapé:** o `index.html` tem links reais de redes sociais, ícones em `<img>` e o nome do desenvolvedor; `login.html`, `cadastro.html` e `admin.html` mantêm `NOME_1, NOME_2, NOME_3`, `href="#"` nas redes e ícones SVG do sprite. `URL_DO_CURRICULO` não foi preenchido em nenhuma página. No `index.html`, o `aria-label` do link do X diz "twitter.com/f1", enquanto o `href` aponta para `x.com/F1`.
- **Links que apontam para destinos genéricos:** "Ver detalhes →" dos carros leva a `#equipes`. (Atualização: "Ver circuito" dos circuitos agora abre a janela de traçado de cada pista.)
- **Pasta `DOCUMNTOS`:** nome sem o "E", mantido como está no projeto.

---

## 17. Limitações da documentação

- **[NÃO DETERMINADO]** Se o arquivo `IMAGENS/TVYSUDS5GVD2JNG3MAEZQXG4PM.avif` existe no repositório (não estava entre os arquivos recebidos).
- **[NÃO DETERMINADO]** Como o site é publicado ou hospedado (os comentários mencionam GitHub Pages, mas não há arquivo de configuração).
- **[NÃO DETERMINADO]** A correção dos dados da temporada 2026 (pilotos, equipes, números, resultados, datas, classificação). Estão como foram escritos nos arquivos.
- **[NÃO DETERMINADO]** Aparência final no navegador, inclusive o efeito do `<` extra no início de `login.html` (a análise foi feita lendo o código, sem renderizar as páginas nem executar o JavaScript).
- **[NÃO DETERMINADO]** Dimensões e peso ideal das imagens (não foram avaliados).
- As fontes Montserrat e Oswald dependem de acesso à internet para serem carregadas.

---

## 18. Conclusão

**Pit Lane F1** é um site informativo estático e acadêmico sobre Fórmula 1, com 4 páginas (`index.html`, `login.html`, `cadastro.html`, `admin.html`), 1 folha de estilos (`style.css`), 1 script (`script.js`) e uma pasta de imagens organizada por categoria (`IMAGENS/`). A página inicial apresenta carros, pilotos, classificação, equipes, circuitos (com janela de traçado) e calendário, com abas, filtros, acordeões e menu responsivo feitos só com HTML e CSS (`:has()`, `:target`, `:checked`). As telas de login e cadastro são apenas demonstração de interface. A página Admin é a parte dinâmica do projeto: em JavaScript puro, cadastra, pesquisa e exclui usuários, guardando os dados no `localStorage` do navegador. As únicas dependências externas são as fontes Montserrat e Oswald do Google Fonts. O fluxo principal é: o usuário navega pelas seções do `index.html`, pode abrir login e cadastro (cujos envios apenas trocam de página) e pode gerenciar usuários locais na página Admin.
