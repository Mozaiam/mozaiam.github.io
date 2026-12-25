# Controle Quebrado

Portal dos canais [Controle Quebrado](https://www.youtube.com/@controlequebrado_tv) e [Caio Mendonça](https://www.youtube.com/@caiomendonca8509/videos), publicado no GitHub Pages em https://mozaiam.github.io/. Reúne notícias, rumores identificados, descobertas da comunidade, guias e tutoriais sobre games, PC, Linux e tecnologia.

Não há build nem dependências: basta editar os arquivos e enviar para o repositório.

## Estrutura

| Arquivo | Para que serve |
|---|---|
| `index.html` | Página inicial: destaques em imagem, categorias, últimos vídeos com miniaturas locais e os dois canais. Tem CSS próprio e não carrega os arquivos CSS externos |
| `noticias.html` | Arquivo com todas as notícias, busca por texto e filtro por canal |
| `noticia-*.html` | Notícias de Linux, games, GTA VI, vazamentos e descobertas |
| `underground-2-revived.html` | Matéria sobre Need for Speed Underground 2 Revived |
| `recomp-*.html` | Notícias de recompilações e ports |
| `videos.html` | Vídeos recentes dos dois canais, com miniaturas do YouTube |
| `canal-controle-quebrado.html`, `canal-caio-mendonca.html` | Páginas dos canais |
| `bios.html`, `pcsx2-linux-mint.html`, `texturas-hd-pcsx2.html`, `comandos.html`, `quiz-driver.html` | Guias e ferramentas |
| `indicados.html` | Produtos indicados (links de afiliado) |
| `sobre.html`, `contato.html`, `apoie.html`, `privacidade.html`, `404.html` | Páginas institucionais |
| `tema.css` | Estilo das notícias e artigos (tipografia, caixas de destaque, blocos de código) |
| `site.css` | Estilos base e componentes das páginas internas |
| `redesign.css` | Camada visual unificada, carregada por último: cabeçalho, rodapé, cards, botões e boxes de afiliado |
| `fontes/` | Fontes Bebas Neue e Barlow (com as licenças) |
| `referencia/` | Artes da página inicial em WebP (hero, canais, categorias, miniaturas dos vídeos e `footer.webp`) |
| `noticia-*.jpg`, `rec-*.jpg`, `nfsu2-revived.jpg`, `gamesir-*.jpg`, `preview.jpg`, `icone.png` | Imagens do site, do ícone e da prévia para redes sociais (`og:image`) |
| `sitemap.xml`, `robots.txt`, `feed.xml` | Sitemap, regras para buscadores e feed RSS |

## Cabeçalho e rodapé

Todas as páginas internas usam o mesmo cabeçalho (`.top > .wrap.bar`, com `nav.menu` e o botão `.sub`) e o mesmo rodapé (`.bot > .wrap`), com `aria-current="page"` na seção correspondente. Os estilos ficam em `redesign.css`. Ao criar uma página nova, copie o cabeçalho e o rodapé de uma página existente.

## Página inicial

A página inicial é montada com blocos de imagem em `referencia/` definidos no próprio `index.html`: `brand.webp` (topo), `hero.webp`, `channel-racing.webp` e `channel-tech.webp` (destaques), `tile-*.webp` (categorias), `thumb-1.webp` a `thumb-4.webp` (últimos vídeos) e `footer.webp` (rodapé em imagem, com texto alternativo descritivo). Para trocar uma arte, substitua o arquivo correspondente mantendo a proporção ou ajuste o HTML/CSS embutido.

As miniaturas da página inicial ficam hospedadas no próprio site. Apenas `videos.html` e as páginas de canal carregam miniaturas do YouTube (`i.ytimg.com`).

## Como publicar uma notícia nova

1. Copie uma página `noticia-*.html` parecida e troque título, texto, data, imagem e fonte.
2. Atualize o `<title>`, a descrição, o `og:title`, o `og:description`, o `og:image` e o bloco `application/ld+json` (título, data e imagem) da página nova.
3. Acrescente o item em `noticias.html` (dentro de `#lista`, com `data-canal` e `data-texto` para a busca e o filtro) e o `<item>` em `feed.xml`.
4. Inclua a página em `sitemap.xml`.

## Links de afiliado

- Ficam em `indicados.html` e em boxes dentro de `pcsx2-linux-mint.html` e `recomp-banjo-recompiled.html`.
- Todos usam `rel="sponsored noopener noreferrer"` e vêm com aviso de afiliado. Não coloque `utm_` nos links.

## Privacidade

O site não usa Google Analytics nem outras ferramentas de análise, não exibe anúncios e não tem cookies próprios. A página inicial usa imagens locais; `videos.html` e as páginas de canal carregam miniaturas do YouTube. Se algo disso mudar, atualize `privacidade.html`.

## Canais integrados

- Controle Quebrado: https://www.youtube.com/@controlequebrado_tv (PC, Linux, tecnologia e tutoriais).
- Caio Mendonça: https://www.youtube.com/@caiomendonca8509/videos (games, Need for Speed, atualizações e comunidade).

## Critério editorial para rumores e vazamentos

Identifique sempre o status da informação: confirmação oficial, reportagem atribuída, vazamento com evidências, rumor sem confirmação ou teoria da comunidade. Não publique arquivos vazados, executáveis ou links de distribuição. Atualize matérias antigas em vez de apagar URLs já indexadas.
