# Controle Quebrado — auditoria em 29/11/2026

**Base:** ZIP v2 (25/11) e revisão anterior (28/11). **Não publicado.**

## Correção aplicada nesta rodada
- Corrigido o corpo do artigo Linux Mint 27: o arquivo ZIP anterior ainda dizia que o beta não havia sido anunciado, apesar do anúncio oficial de 27/11. O texto agora identifica o beta, alerta para uso de teste e resume os requisitos/recursos publicados. Data de atualização ajustada para 28/11.

## Testes automatizados locais
- 30 arquivos HTML encontrados.
- `feed.xml` e `sitemap.xml`: XML válido.
- Links internos de arquivos: 0 destinos ausentes no teste de caminho local.
- Fragmentos/anchors internos: 0 ausentes no teste realizado.
- Metadados: páginas HTML verificadas com título e descrição, exceto arquivo de verificação Google e página 404 (casos especiais; a 404 pode ser aprimorada com descrição).
- ZIP de saída testado após empacotamento.

## Verificação factual por amostragem / foco
- **Linux Mint 27 Beta:** anúncio oficial de 27/11 confirmado. O artigo foi corrigido no pacote. O beta é para teste, não recomendável como sistema principal.
- **DXVK 3.2:** release oficial datada de 26/11; Present Timing depende do compositor/driver e da configuração, V-Sync e suporte Wayland/Gamescope conforme notas. A notícia mantém a ressalva de benefício não universal.
- **GTA VI / Leonida:** remoção DMCA do projeto e repos associados foi reportada; a notícia deve ser entendida como relato da situação naquela data, não como confirmação de um port funcional ou de lançamento PC oficial.
- **Pesquisa Steam:** página oficial de hardware survey é a fonte primária. Recomenda-se que o artigo cite claramente mês/recorte e evite comparação de percentuais sem conferir a revisão mensal dos números.
- **Kernel 7.3, PCSX2 2.8, Proton 11.0-3, SCUM e Steam 64-bit:** links e textos foram identificados, mas a auditoria de cada afirmação linha a linha, com confirmação de todas as fontes primárias, permanece parcial.
- **GTA VI Easter eggs:** matéria inclui referências de comunidade e precisa de cautela editorial: classificar cada item como confirmado, reportagem ou rumor, evitando dar afirmações de terceiros como fatos.

## Integração dos canais / mídia
- Links dos dois canais e vídeos foram encontrados na homepage.
- Vídeo NFSU2 Revived: link e miniatura original incluídos.
- Vídeo Android (JCgi9Y0s7cw): link presente. Título/canal/miniatura não foram confirmados de forma independente nesta auditoria; confirmar manualmente no YouTube antes de publicar.

## Limitações
- Não foi possível realizar inspeção visual em navegador real, testes de navegação/menus interativos em desktop e mobile, nem aferir acessibilidade usando leitor de tela.
- Checagem de links locais não garante que URLs externas continuem funcionando.
- A revisão factual é parcial; este pacote não deve ser considerado auditado de forma exaustiva.
- Não houve publicação no GitHub Pages.

## Prioridade antes de publicar
1. Confirmar manualmente o vídeo JCgi9Y0s7cw.
2. Testar o site no navegador desktop e celular, menus, imagens, links, RSS e páginas de notícia.
3. Fazer verificação fonte-por-fonte das notícias antigas, especialmente kernel, Steam survey, PCSX2, Proton e GTA VI easter eggs.
4. Confirmar destinos dos links de afiliados e revisar a divulgação de afiliados/transparência.
