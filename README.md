# Tecendo Histórias

Plataforma multimídia de jornalismo sobre **identidade cultural e moda autoral contemporânea em Pernambuco**. Reúne reportagem em texto, editorial fotográfico e vídeo, conectados por hiperlinks.

Projeto desenvolvido por **Beatriz Paz** como Trabalho de Conclusão de Curso (TCC) em Comunicação Social – Jornalismo, no Centro Universitário Maurício de Nassau (UNINASSAU), 2026.2.

🔗 **Site no ar:** `(https://tecendo-historia.netlify.app/)`

---

## Conteúdo do site

| Seção | Descrição |
|---|---|
| **Início** | Capa com colagem e acesso à reportagem e ao vídeo |
| **Reportagem** | Texto sobre como estilistas pernambucanos transformam referências culturais em moda autoral |
| **Editorial fotográfico** | Galeria "As referências vistas de perto", com peças e artistas citados na reportagem |
| **Vídeo** | "Da criação ao consumo", sobre a MAPE – Loja de Moda Autoral de Pernambuco |
| **Sobre o projeto** | Pesquisa, metodologia e créditos |
| **Sobre a autora** | Apresentação de Beatriz Paz |

## Recursos de acessibilidade e usabilidade

- Link "Pular para o conteúdo"
- Botões **A+ / A−** para ajustar o tamanho do texto
- Tema claro e escuro automático (segue a preferência do dispositivo)
- Layout responsivo, com capa diferente para celular e computador
- Respeita a preferência de redução de movimento

## Tecnologias

Site estático, sem dependências nem etapa de build:

- HTML, CSS e JavaScript puro em um único arquivo (`index.html`)
- Navegação entre seções por hash (`#reportagem`, `#editorial`, etc.)
- Fontes: [Bricolage Grotesque](https://fonts.google.com/specimen/Bricolage+Grotesque) e [Newsreader](https://fonts.google.com/specimen/Newsreader) (Google Fonts)
- Vídeo incorporado do Google Drive

## Estrutura do repositório

```
.
├── index.html
├── README.md
└── img/
    ├── capa_celular.jpeg
    ├── capa_computador.jpeg
    ├── foto_autora01.jpeg
    ├── colagem_01.png
    ├── alumefilmes_01.jpg ... alumefilmes_14.jpg
    ├── DSC_*.jpg
    ├── IMG_*.jpeg / .JPG / .PNG
    └── suenybarros-*.jpg / .JPG
```

> ⚠️ O `index.html` usa caminhos como `./img/arquivo.jpg`. A pasta **`img`** precisa estar na raiz do repositório, ao lado do `index.html`, com **todas** as imagens.

## Como rodar localmente

Basta abrir o `index.html` no navegador. Se preferir um servidor local:

```bash
python -m http.server 8000
# acesse http://localhost:8000
```

## Como publicar no GitHub Pages

1. Crie um repositório no GitHub (ex.: `tecendo-historias`), como **público**.
2. Envie para a raiz do repositório o `index.html`, o `README.md` e a pasta `img/`.
3. No repositório, vá em **Settings → Pages**.
4. Em **Build and deployment → Source**, escolha **Deploy from a branch**.
5. Em **Branch**, selecione `main` e a pasta `/ (root)`, e clique em **Save**.
6. Aguarde de 1 a 3 minutos. O endereço aparecerá no topo da página de Pages:
   `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`

### Pelo terminal (opcional)

```bash
git init
git add .
git commit -m "Publica Tecendo Histórias"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/NOME-DO-REPOSITORIO.git
git push -u origin main
```

## Problemas comuns

- **Imagens não aparecem:** o GitHub Pages diferencia maiúsculas de minúsculas. `IMG_3808.jpeg` é diferente de `img_3808.jpeg` e de `IMG_3808.JPEG`. O nome no `index.html` deve ser idêntico ao do arquivo.
- **Nomes com espaços ou parênteses** (ex.: `DSC_1498 (2) (1).jpg`) costumam funcionar, mas é mais seguro renomear para algo como `DSC_1498.jpg` e atualizar o `index.html`.
- **Página 404:** confira se o arquivo se chama exatamente `index.html` e está na raiz do repositório.
- **Vídeo não carrega:** o vídeo está no Google Drive e precisa estar com o compartilhamento em "Qualquer pessoa com o link".

## Créditos

- **Reportagem:** Beatriz Paz
- **Fotografia:** Beatriz Paz, alumefilmes, vitorcorreiaph, andersongeorge9
- **Plataforma (site):** Mikael Lucas
- **Vídeo:** roteiro e gravação – Beatriz Paz; edição – Beatriz Paz e João Pedro Lima
- **Modelos (fotos de Beatriz):** Ewelin Melo, Dannilo Duarte, Lara Shoffya
- **Orientação:** Henrique Tenorio

## Direitos de uso

Textos, fotografias e vídeo pertencem aos seus respectivos autores, conforme os créditos acima. Não reutilize sem autorização.
