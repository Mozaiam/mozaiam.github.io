# Relatório de reorganização do Controle Quebrado

Data: 1º de dezembro de 2026

## Arquitetura aplicada
- Menu principal simplificado: Início, Notícias, Vídeos, Guias, Canais (submenu), Sobre.
- Submenu Canais com páginas independentes para Controle Quebrado e Caio Mendonça.
- Criadas as páginas `canal-controle-quebrado.html`, `canal-caio-mendonca.html` e `videos.html`.
- Homepage passou a apontar os cartões de canal para as páginas próprias e o destaque de vídeos para a página de vídeos.
- Página de notícias ganhou filtros por canal: Todas, Controle Quebrado e Caio Mendonça. Notícias gerais permanecem visíveis em todos os filtros.
- Sitemap recebeu as três novas páginas.
- Navegação compartilhada atualizada em páginas HTML com menu principal correspondente.

## Observações
- Os filtros são client-side e mantêm todas as notícias acessíveis sem JavaScript (o filtro apenas refina a lista).
- O menu usa `details/summary`, que funciona por teclado e toque sem dependência externa.
- Os vídeos continuam apontando diretamente para o YouTube; as páginas do site organizam e contextualizam os conteúdos.
- Não houve publicação no GitHub Pages.

## Verificações pendentes antes da publicação
- Teste visual real em navegador desktop e celular.
- Confirmar os títulos e miniaturas atuais dos vídeos no YouTube.
- Testar manualmente os filtros, menu em telas pequenas e links externos.
