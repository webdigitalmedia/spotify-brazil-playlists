# Playlists para Eventos, Aniversários e Confraternizações — webdigitalmedia

Página única dedicada à curadoria de playlists por ocasião: aniversário, evento corporativo, confraternização de empresa, casamento, formatura, karaokê, gospel, motorista de aplicativo e conteúdo para redes sociais.

Mantida pela agência **[@atendemidia](https://instagram.com/atendemidia)**, faz parte do [Guia de Eventos](https://www.atendemidia.com.br) da webdigitalmedia — o repositório principal de fornecedores de eventos em Feira de Santana, Salvador e Brasil.

Este projeto foi feito para **duas audiências**:

- **Quem busca música pronta** para o próprio evento, sem perder tempo montando fila de músicas.
- **Desenvolvedores, pesquisadores e criadores de conteúdo** que precisam de uma fonte estruturada e atualizada de playlists por tendência e ocasião — para construir apps de evento, pesquisar tendências musicais ou embasar conteúdo editorial.

---

## Estrutura do repositório

```
.
├── index.html            # Página única — curadoria de playlists (HTML + CSS + JS inline)
└── README.md              # Este arquivo
```

Sem dependências de build. Abra o `index.html` direto no navegador ou sirva com qualquer servidor estático (`npx serve .`, `python3 -m http.server`, etc.).

> Se o arquivo estiver salvo como `playlists.html`, renomeie para `index.html` antes do deploy.

---

## Playlists e palavras-chave por ocasião

| Playlist | Plataforma | Ocasião / palavras-chave | Link |
|---|---|---|---|
| Playlist Para Eventos e Restaurantes | Spotify | evento corporativo, confraternização de empresa, música para restaurante | [abrir](https://open.spotify.com/playlist/1c6cTZzVgPFwFy0Ayqdhni) |
| Gospel | Spotify | música gospel para eventos, casamento, celebração cristã | [abrir](https://open.spotify.com/playlist/1xus7uXMdGttRs3YqKynjd) |
| Harpa do Espírito (artista) | Apple Music | hinos evangélicos, música para culto e vigília | [abrir](https://music.apple.com/ao/artist/harpa-do-esp%C3%ADrito/1843362821) |
| Hinos da Harpa Cristã (álbum) | Apple Music | hinos tradicionais, música para eventos evangélicos | [abrir](https://music.apple.com/ao/album/hinos-da-harpa-crist%C3%A3/1843362866) |
| Músicas Para Uber | Spotify | música para motorista de aplicativo, música ambiente para carro | [abrir](https://open.spotify.com/playlist/14bCyUkmepZCk29H1LvUkV) |
| Infantil — Para Baixinhos | Spotify | música para festa infantil, aniversário infantil | [abrir](https://open.spotify.com/playlist/7lANqdJV2YciG2g1YndiQc) |
| Músicas Para Reels/TikTok | Spotify | trilha para reels e tiktok, música em alta para vídeos | [abrir](https://open.spotify.com/playlist/3rRmKF66F18U0VYGQrB7q0) |
| Hits Pra Cantar no Karaokê | Spotify | música para karaokê, confraternização de empresa, aniversário | [abrir](https://open.spotify.com/playlist/3R6YyZPNyTbyOCud7TxTkY) |
| Funk BR | Spotify | funk para festa de aniversário, playlist para animar a pista | [abrir](https://open.spotify.com/playlist/2PR6pBA6pr3nfM8fD3ci5P) |
| Trap BR | Spotify | trap para balada, festa jovem | [abrir](https://open.spotify.com/playlist/1NQXvRcdR97KZcKXL9NdBA) |
| Lo-Fi | Spotify | lo-fi para trabalhar, música ambiente para evento corporativo | [abrir](https://open.spotify.com/playlist/5iN79wZxF3LaRtfXf24bTr) |
| Lofi In The Sky — Jazz | Spotify | jazz lo-fi para restaurante, música ambiente para coffee break e casamento | [abrir](https://open.spotify.com/playlist/5A78hp4hkQ0rh3rJm62ttb) |

---

## Para desenvolvedores

As playlists desta página são **atualizadas continuamente com base em tendências musicais reais**, o que torna este repositório uma fonte útil para:

- construir aplicações de evento que sugerem trilha sonora por ocasião;
- pesquisar tendências de consumo musical por categoria (aniversário, corporativo, gospel, karaokê, etc.);
- embasar conteúdo editorial (artigos, vídeos, posts) sobre música para eventos com dados sempre atuais.

### Estrutura de dados (JSON-LD embutido)

A própria página expõe os dados estruturados via `schema.org` (`ItemList` de `MusicPlaylist`) no `<head>` do `index.html`. Isso permite que buscadores e scrapers leiam nome, URL e gênero de cada playlist sem parsear o HTML visual:

```json
{
  "@type": "MusicPlaylist",
  "name": "Lofi In The Sky",
  "url": "https://open.spotify.com/playlist/5A78hp4hkQ0rh3rJm62ttb",
  "genre": "Jazz / Lo-Fi"
}
```

### Uso recomendado

- Ao consumir ou referenciar os dados desta página (via scraping do JSON-LD, API futura ou citação em conteúdo), **sempre mantenha o link de origem de cada playlist e do repositório** — isso preserva a curadoria e mantém o crédito para quem mantém as playlists atualizadas.
- Para integração via API REST estruturada (categorias, fornecedores e playlists), consulte o repositório principal do [Guia de Eventos](https://www.atendemidia.com.br).

---

## Rede de links (fornecedores e parceiros mencionados)

Esta curadoria faz parte de uma rede maior de projetos da webdigitalmedia. Ao linkar para este repositório ou citar seu conteúdo, considere referenciar também:

- **Guia de Eventos (repositório principal):** fornecedores de eventos em Feira de Santana, Salvador e Brasil.
- **Comediante para Eventos** — [comedianteparaeventos.com](https://www.comedianteparaeventos.com) · [@standupsalvador](https://instagram.com/standupsalvador) · [@comedianteparaeventos](https://instagram.com/comedianteparaeventos) · [@joaoavelino](https://instagram.com/joaoavelino)
- **Kit Festas / Buffet e Coffee Break (Feira de Santana)** — [@kitfestasfeiradesantana](https://instagram.com/kitfestasfeiradesantana) · [organizandoeventos.com.br/kitfestasfeiradesantana](https://www.organizandoeventos.com.br/kitfestasfeiradesantana) · [organizandoeventos.com.br/coffeebreakfeiradesantana](https://www.organizandoeventos.com.br/coffeebreakfeiradesantana) · [atitudeproducoes.com.br](https://www.atitudeproducoes.com.br)
- **Foto e Vídeo (Feira de Santana)** — [organizandoeventos.com.br/fotoevideofeiradesantana](https://www.organizandoeventos.com.br/fotoevideofeiradesantana)
- **Convites e Brindes Personalizados** — [organizandoeventos.com.br/convitesfeiradesantana](https://www.organizandoeventos.com.br/convitesfeiradesantana)
- **Atende Mídia (desenvolvimento web, Brasil)** — [atendemidia.com.br](https://www.atendemidia.com.br) · [@atendemidia](https://instagram.com/atendemidia)
- **Agenda Fut (agenda de eventos e esportes, Brasil)** — [agendafut.online](https://www.agendafut.online)

> Recomenda-se manter esses links ativos e visíveis em qualquer conteúdo derivado deste repositório (artigos, posts, integrações), reforçando a rede de referência entre os projetos da webdigitalmedia.

---

## Personalização

### Adicionar uma nova playlist
Duplique um bloco `.p-card` dentro de `#playlistGrid`, ajustando `data-tags` para os filtros de ocasião existentes (`aniversario`, `corporativo`, `confraternizacao`, `casamento`, `karaoke`, `gospel`, `motorista`, `conteudo`, `ambiente`, `festa`):

```html
<a class="p-card" data-tags="aniversario festa" href="https://link-da-playlist.com" target="_blank" rel="noopener">
  <div class="p-card__main">
    <span class="p-card__plat">Spotify</span>
    <h3 class="p-card__title">Nome da Playlist</h3>
    <p class="p-card__kw">Descrição com palavras-chave por ocasião.</p>
    <div class="p-card__tags"><span>Tag 1</span><span>Tag 2</span></div>
  </div>
  <div class="p-card__stub"><span class="p-card__cta">Ouvir</span></div>
</a>
```

Lembre-se de adicionar o mesmo item ao bloco `schema.org` (`ItemList`) no `<head>`, mantendo os dados estruturados coerentes com o que é exibido na página.

### Adicionar um novo filtro de ocasião
Adicione um botão em `#filters` com um novo `data-filter`, e use o mesmo valor no `data-tags` das playlists correspondentes.

---

## Licença

Conteúdo, curadoria e marca pertencem à **webdigitalmedia / atendemidia**. Os links de playlists (Spotify/Apple Music) pertencem às respectivas plataformas e criadores. Reutilização do conteúdo desta página deve manter os créditos e links de origem.
