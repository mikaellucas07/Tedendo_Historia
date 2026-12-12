# Documentação Técnica – Tecendo Histórias

Documento de referência para quem for manter, alterar ou hospedar o site.

## Sumário

1. [Visão geral](#1-visão-geral)
2. [Arquitetura](#2-arquitetura)
3. [Estrutura de arquivos](#3-estrutura-de-arquivos)
4. [Navegação (roteamento por hash)](#4-navegação-roteamento-por-hash)
5. [Seções (views)](#5-seções-views)
6. [CSS: design tokens e componentes](#6-css-design-tokens-e-componentes)
7. [JavaScript](#7-javascript)
8. [Acessibilidade](#8-acessibilidade)
9. [Imagens e mídia](#9-imagens-e-mídia)
10. [Dependências externas](#10-dependências-externas)
11. [Publicação](#11-publicação)
12. [Guia de manutenção](#12-guia-de-manutenção)
13. [Problemas conhecidos e melhorias sugeridas](#13-problemas-conhecidos-e-melhorias-sugeridas)

---

## 1. Visão geral

| Item | Valor |
|---|---|
| Tipo | Site estático de página única (SPA simples) |
| Idioma | `pt-BR` |
| Arquivo principal | `index.html` (HTML, CSS e JS embutidos) |
| Build / bundler | Nenhum |
| Frameworks / bibliotecas | Nenhum |
| Backend / banco de dados | Nenhum |
| Hospedagem recomendada | GitHub Pages |

Todo o conteúdo fica em um único `index.html`. Cada "página" é uma `<section>` que é mostrada ou escondida conforme o hash da URL.

## 2. Arquitetura

```
┌──────────────────────────── index.html ────────────────────────────┐
│ <head>  meta, fontes (Google Fonts), <style> com todo o CSS        │
│ <body>                                                             │
│   ├─ link "Pular para o conteúdo"                                  │
│   ├─ <header> → <nav> (menu fixo + botões A+ / A−)                 │
│   ├─ <main id="main">                                              │
│   │     ├─ #v-inicio          (capa)                               │
│   │     ├─ #v-reportagem      (texto)                              │
│   │     ├─ #v-editorial       (galeria)                            │
│   │     ├─ #v-video           (iframe do Google Drive)             │
│   │     ├─ #v-sobre-projeto   (metodologia e créditos)             │
│   │     └─ #v-sobre-autora    (perfil)                             │
│   ├─ rodapé (.ft)                                                  │
│   └─ <script> roteador por hash + controle de tamanho da fonte     │
└────────────────────────────────────────────────────────────────────┘
```

Fluxo de uso:

1. O usuário clica em um link `href="#secao"`.
2. O navegador altera `location.hash` e dispara o evento `hashchange`.
3. O JavaScript esconde todas as `.view`, mostra a `#v-secao` correspondente, marca o item do menu e rola a página ao topo.

## 3. Estrutura de arquivos

```
.
├── index.html            # site completo
├── README.md             # apresentação do projeto
├── DOCUMENTACAO.md       # este documento
└── img/                  # todas as imagens usadas pelo site
```

Os caminhos de imagem são **relativos** (`./img/...`). Por isso a pasta `img/` deve ficar na mesma pasta do `index.html`.

## 4. Navegação (roteamento por hash)

| Hash | Seção exibida | `id` da seção | Item do menu (`data-v`) |
|---|---|---|---|
| `#inicio` (padrão) | Início | `v-inicio` | `inicio` |
| `#reportagem` | Reportagem | `v-reportagem` | `reportagem` |
| `#editorial` | Editorial fotográfico | `v-editorial` | `editorial` |
| `#video` | Vídeo | `v-video` | `video` |
| `#sobre-projeto` | Sobre o projeto | `v-sobre-projeto` | `sobre-projeto` |
| `#sobre-autora` | Sobre a autora | `v-sobre-autora` | `sobre-autora` |

Regras:

- Sem hash, ou com hash desconhecido, o site abre `#inicio`.
- O `id` da seção é sempre `v-` + nome do hash.
- Os links internos do texto (por exemplo, `<a href="#editorial">`) usam o mesmo mecanismo.
- É possível compartilhar o link direto de uma seção: `https://usuario.github.io/repo/#reportagem`.

## 5. Seções (views)

| Seção | Container | Observações |
|---|---|---|
| Início | `.capa` | Imagem em tela cheia com dois botões de ação (`.capa-btns`). Usa `<picture>` para trocar a imagem entre celular e computador. |
| Reportagem | `article.wrap` | Título, linha fina, assinatura (`.byline`), blocos com `h3.block-title`, citações em `blockquote > cite` e fotos verticais em `figure.foto-v`. |
| Editorial | `.wide > .grid` | Galeria responsiva de `figure` com imagem e legenda. |
| Vídeo | `.wrap > .video-frame` | `iframe` do Google Drive em proporção 9:16, com link alternativo e lista de cenas (`.scenes`). |
| Sobre o projeto | `.wrap` | Metodologia, referências teóricas e créditos. |
| Sobre a autora | `.wrap` | Foto, instituição, curso, ano e contato. |

## 6. CSS: design tokens e componentes

### 6.1 Variáveis (`:root`)

| Variável | Claro | Uso |
|---|---|---|
| `--bg` | `#F6F3EE` | Fundo da página |
| `--surface` | `#E5E1DB` | Superfícies (fundo do vídeo) |
| `--ink` | `#4A0D14` | Texto principal, botões |
| `--muted` | `#6E5558` | Texto secundário, legendas |
| `--line` | `#D6D0C8` | Linhas e bordas |
| `--c1` | `#E0453A` | Detalhe do bloco 1 |
| `--c2` | `#7A1420` | Detalhe do bloco 2 e das citações |
| `--c3` | `#9A9690` | Detalhe do bloco 3 |
| `--c4` | `#B3140F` | Destaque, foco e hover |
| `--serif` | Newsreader, Georgia | Texto corrido |
| `--sans` | Bricolage Grotesque, Helvetica Neue, Arial | Títulos, menu e legendas |

### 6.2 Tema escuro

Ativado por `@media (prefers-color-scheme: dark)` com o seletor `:root:not([data-theme="light"])`, que redefine as variáveis e aplica `color-scheme: dark`. Não existe botão de alternância. O tema segue a preferência do sistema.

Para forçar o tema claro, basta adicionar `data-theme="light"` na tag `<html>`.

### 6.3 Componentes principais

| Classe | Função |
|---|---|
| `.skip` | Link de acessibilidade, visível só ao receber foco |
| `header` | Cabeçalho fixo (`position: sticky`) |
| `nav`, `.brand`, `a.l` | Menu com rolagem horizontal no celular; item ativo marcado por `aria-current="page"` |
| `.tbar` | Botões A+ / A− |
| `.view` / `.view.on` | Seção escondida (`display: none`) / visível (`display: block`) |
| `.btn`, `.btn.ghost` | Botão cheio e botão com contorno |
| `.wrap` | Coluna de leitura, largura máxima de 720 px |
| `.wide` | Container largo, máximo de 1080 px |
| `.block-title` (+ `.b2`, `.b3`, `.b4`) | Subtítulos com barra lateral colorida |
| `blockquote` + `cite` | Citação de entrevistado |
| `.foto-v` | Foto vertical centralizada, máximo de 340 px |
| `.grid` | Galeria com `repeat(auto-fill, minmax(260px, 1fr))`, imagens em 4/5 |
| `.video-frame` | Caixa 9:16 com largura máxima de 350 px |
| `.scenes` | Lista de cenas do vídeo |
| `.capa`, `.capa-btns` | Capa em tela cheia e botões sobrepostos |
| `.ft` | Rodapé |

### 6.4 Responsividade e comportamentos

- **Capa por proporção de tela:** `<source media="(max-aspect-ratio:4/3)">` usa `capa_celular.jpeg` em telas mais altas que largas. Nas demais, usa `capa_computador.jpeg`.
- **Altura da capa:** `calc(100svh - 58px - env(safe-area-inset-top))`, para ocupar a tela abaixo do menu. O `58px` é a altura aproximada do cabeçalho. Se o menu mudar de altura, ajuste esse valor.
- **Áreas seguras (notch):** `viewport-fit=cover` e `env(safe-area-inset-*)` evitam que o conteúdo fique sob a barra do sistema.
- **Âncoras:** `scroll-padding-top` compensa a altura do cabeçalho fixo.
- **Movimento reduzido:** `prefers-reduced-motion` desativa a rolagem suave.

## 7. JavaScript

Todo o script é uma função anônima autoexecutável, em ES5, sem dependências.

### 7.1 Roteador

```js
var ids = ['inicio','reportagem','editorial','video','sobre-projeto','sobre-autora'];

function show(){
  var h = (location.hash || '#inicio').slice(1);
  if (ids.indexOf(h) < 0) h = 'inicio';
  ids.forEach(function(i){
    document.getElementById('v-' + i).classList.toggle('on', i === h);
  });
  // marca o item ativo do menu (aria-current)
  // rola para o topo
}
window.addEventListener('hashchange', show);
show();
```

### 7.2 Tamanho do texto

- Estado inicial: `size = 100` (%).
- Cada clique altera ±10, limitado ao intervalo **85 a 150**.
- Aplica `document.body.style.fontSize = (1.125 * size / 100) + 'rem'`. O `1.125rem` é o tamanho base do corpo.
- Botões: `#aMais` e `#aMenos`.
- A preferência **não é salva**. Ao recarregar a página, volta a 100%.

## 8. Acessibilidade

Já implementado:

- Link "Pular para o conteúdo" (`.skip`) apontando para `#main`.
- `lang="pt-BR"` e `aria-label` no menu e nas seções.
- `aria-current="page"` no item ativo do menu.
- `aria-label` nos botões A+ e A−.
- Foco visível (`:focus-visible`, contorno de 3 px).
- Suporte a modo escuro e a `prefers-reduced-motion`.
- Texto alternativo na capa e na foto da autora.
- `title` no `iframe` do vídeo.

Pontos a melhorar estão na seção 13.

## 9. Imagens e mídia

### 9.1 Imagens usadas

| Grupo | Arquivos | Onde aparece |
|---|---|---|
| Capa | `capa_computador.jpeg`, `capa_celular.jpeg` | Início |
| Autora | `foto_autora01.jpeg` | Sobre a autora |
| Croquis | `colagem_01.png` | Reportagem e editorial |
| Alumê Filmes | `alumefilmes_01.jpg` a `alumefilmes_14.jpg` | Editorial (`_06` também na reportagem) |
| Vitor Correia | `DSC_1087.jpg`, `DSC_1104.jpg`, `DSC_1113.jpg`, `DSC_1142.jpg`, `DSC_1238 (3).jpg`, `DSC_1400 (1).jpg`, `DSC_1498 (2) (1).jpg` | Editorial (`DSC_1498` também na reportagem) |
| Beatriz Paz | `IMG_3678.jpeg`, `IMG_3768.jpeg`, `IMG_3781.jpeg`, `IMG_3806.jpeg`, `IMG_3808.jpeg`, `IMG_4188.PNG`, `IMG_4193.PNG` | Editorial |
| Anderson George | `IMG_5438.JPG`, `IMG_5675.JPG`, `suenybarros-tunicavaranda-02.JPG`, `suenybarros-tunicavaranda-03.JPG` | Editorial (`tunicavaranda-03` também na reportagem) |
| Outras | `suenybarros-kimonomuxarabi-02.jpg`, `suenybarros-kimonomuxarabi-15 - Copia (2).jpg` | Editorial |

### 9.2 Boas práticas adotadas

- `loading="lazy"` nas imagens abaixo da dobra.
- `object-fit: cover` na galeria, com proporção fixa 4/5.

### 9.3 Vídeo

- Hospedado no **Google Drive**, incorporado por `iframe` com a URL terminada em `/preview`.
- Link alternativo (`/view`) abre em nova aba com `rel="noopener"`.
- O arquivo precisa estar com compartilhamento **"Qualquer pessoa com o link"**. Caso contrário, o vídeo não carrega para os visitantes.

## 10. Dependências externas

| Serviço | Uso | Se falhar |
|---|---|---|
| Google Fonts (`fonts.googleapis.com`) | Fontes Bricolage Grotesque e Newsreader | O site usa as fontes de reserva (Georgia, Helvetica Neue, Arial) |
| Google Drive (`drive.google.com`) | Vídeo "Da criação ao consumo" | O visitante usa o link alternativo, se o Drive estiver acessível |

Não há bibliotecas JavaScript nem CSS de terceiros.

## 11. Publicação

### GitHub Pages

1. Envie `index.html`, `README.md`, `DOCUMENTACAO.md` e a pasta `img/` para a raiz do repositório.
2. Acesse **Settings → Pages**.
3. Em **Source**, escolha **Deploy from a branch**.
4. Selecione a branch `main`, a pasta `/ (root)` e clique em **Save**.
5. O site fica disponível em `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`.

Atualizações: cada `git push` na branch `main` republica o site automaticamente em poucos minutos.

### Outras opções

Netlify, Vercel e Cloudflare Pages funcionam sem configuração: basta apontar para o repositório, sem comando de build, com a raiz como diretório de publicação.

### Domínio próprio (opcional)

Em **Settings → Pages → Custom domain**, informe o domínio e crie o registro DNS indicado pelo GitHub.

## 12. Guia de manutenção

### Adicionar uma foto ao editorial

1. Coloque o arquivo em `img/`.
2. Em `#v-editorial`, dentro de `.grid`, acrescente:

```html
<figure>
  <img src="./img/nome-da-foto.jpg" alt="Descrição da foto" loading="lazy">
  <figcaption>Ateliê X – Coleção Y – Foto: Autor</figcaption>
</figure>
```

### Adicionar um bloco à reportagem

```html
<h3 class="block-title b2">TÍTULO DO BLOCO</h3>
<p>Texto...</p>
<blockquote>“Citação.”<cite>Nome</cite></blockquote>
<figure class="foto-v">
  <img src="./img/foto.jpg" alt="Descrição" loading="lazy">
  <figcaption>Legenda – Foto: Autor</figcaption>
</figure>
```

Use `b2`, `b3` ou `b4` (ou nenhuma) para trocar a cor da barra lateral.

### Criar uma nova seção

1. Crie a seção no `<main>`:
   ```html
   <section class="view" id="v-novidade" aria-label="Novidade">
     <div class="wrap"><h2>Novidade</h2>...</div>
   </section>
   ```
2. Adicione o item no menu:
   ```html
   <a class="l" href="#novidade" data-v="novidade">NOVIDADE</a>
   ```
3. Registre o nome no array `ids` do script: `'novidade'`.

Os três passos são obrigatórios. Sem o `id` no array, o hash cai em `#inicio`.

### Trocar o vídeo

Substitua o ID do arquivo do Drive (`1slEWX9S...`) em **duas** URLs: no `src` do `iframe` (`/preview`) e no link alternativo (`/view`).

### Alterar as cores

Edite as variáveis em `:root` e, para o modo escuro, as do bloco `@media (prefers-color-scheme: dark)`.

### Alterar os limites do tamanho de texto

Na função `set(d)`, ajuste os valores `85` e `150` em `Math.max(85, Math.min(150, size + d))`.

## 13. Problemas conhecidos e melhorias sugeridas

### Correções recomendadas

| # | Problema | Correção |
|---|---|---|
| 1 | O link do Google Fonts tem sintaxe inválida (`ital,wght@0,1,400`). A Newsreader provavelmente não carrega. | Usar `ital,wght@0,400;1,400` |
| 2 | Muitas imagens do editorial têm `alt="Carregando..."`. | Trocar por uma descrição real de cada foto |
| 3 | A foto da reportagem (`colagem_01.png` e outras) está sem `alt`. | Acrescentar `alt` descritivo |
| 4 | Não há `<h1>`. Cada seção começa em `<h2>`. | Usar `<h1>` no título principal de cada seção, ou um `<h1>` oculto visualmente |
| 5 | Nomes com espaços e parênteses (`DSC_1498 (2) (1).jpg`, `... - Copia (2).jpg`). | Renomear para nomes simples e atualizar o HTML |
| 6 | Extensões mistas (`.JPG`, `.PNG`, `.jpeg`). O GitHub Pages diferencia maiúsculas de minúsculas. | Padronizar tudo em minúsculas |
| 7 | O contato da autora está como `[@beatrliz]`, sem link. | Trocar por link real, por exemplo `https://instagram.com/beatrliz` |
| 8 | A regra `.capa::before` dentro de `@media (max-aspect-ratio:4/3)` não tem efeito, pois `.capa::before` não é definido em nenhum lugar. | Remover |

### Melhorias opcionais

- **SEO e compartilhamento:** incluir `<meta name="description">`, tags Open Graph (`og:title`, `og:description`, `og:image`) e `<link rel="icon">`.
- **Desempenho:** comprimir imagens (WebP, até cerca de 200 KB cada), definir `width` e `height` nas `<img>` para evitar saltos de layout e usar `srcset` na galeria.
- **Título dinâmico:** atualizar `document.title` conforme a seção ativa.
- **Foco ao trocar de seção:** mover o foco para o título da nova seção, o que ajuda leitores de tela.
- **Persistência do tamanho de texto:** salvar a escolha em `localStorage` dentro de `try/catch`.
- **Alternância manual de tema:** usar o atributo `data-theme` que o CSS já prevê.
- **Vídeo:** considerar hospedar no YouTube ou Vimeo, que oferecem player mais estável do que o `preview` do Drive.

## Compatibilidade

Funciona nos navegadores atuais (Chrome, Edge, Firefox, Safari, incluindo iOS e Android). Requer suporte a `svh`, `aspect-ratio` e `env(safe-area-inset-*)`, disponíveis nas versões lançadas a partir de 2022.

## Licença e créditos

Textos, fotografias e vídeo pertencem aos seus autores. Créditos completos na seção **Sobre o projeto** do site e no `README.md`.
