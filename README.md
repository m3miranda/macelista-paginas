# Páginas Macelista

Publicado pelo GitHub Pages em https://paginas.macelista.com.br (DNS no Cloudflare, CNAME para m3miranda.github.io).
Cada pasta é uma página: `resolve_com_ia_d3/` → https://paginas.macelista.com.br/resolve_com_ia_d3/
A raiz redireciona para macelista.com.br.

Página encerrada: troque o `index.html` da pasta por um redirecionamento (modelo no `index.html` da raiz) ou crie uma regra de redirecionamento no Cloudflare.

## resolve_com_ia_d3 · Protocolo Resolve com IA, evento de 12/12

Página de vendas do evento ao vivo, refeita no estilo Trust & Authority (azul-marinho, botão âmbar, títulos em EB Garamond, corpo em Inter Tight).

- `index.html`: página única, com CSS e JS inline.
- `js/siri-wave.js`: onda de IA do hero (porte em WebGL da página A2, com a paleta nova).
- `assets/`: logo, fotos, prints de depoimentos, fontes e selos de pagamento.

Checkout: só o botão do cartão de oferta (`data-cta="checkout"`) leva à Hotmart e dispara o `InitiateCheckout`. Pixel da Meta, Utmify e Clarity iguais aos da D2.

Pendências antes de publicar: prints reais da D1 na seção de prova, confirmação do "De R$ 97" (hoje aparece "Ingresso de lançamento") e do mapa dos 8 pilares (bloco comentado na seção "O que você leva").

## resolve_com_ia_d4 · teste de estrutura da D3 (mesma promessa)

Versão para teste contra a D3, que continua no ar sem mudanças. A H1 é a mesma; muda a estrutura, com base no Clarity da D3 (62% saíam no topo e quem via a oferta clicava no checkout).

- Topo já é a oferta: preço de hoje, âncora do lote final, barra do lote, botão de compra e as três dúvidas mais abertas no FAQ (garantia, gravação, certificado).
- Ordem: topo-oferta, prova (vídeos e prints), o que você monta no sábado, para quem é, oferta, quem conduz, FAQ na ordem do Clarity.
- Saíram: dores, virada, comparativo, antes e depois, "A decisão" e a onda do topo.
- Todos os botões levam direto à Hotmart e disparam o `InitiateCheckout`. Pixel e Utmify iguais aos da D3. Clarity em projeto próprio, RESOLVE COM IA D4 (`zmscwkx84g`), desde 02/12 às 9h30; antes disso as visitas da D4 caíram no projeto da D3 (RESOLVA COM IA B, `yqguf11028`) com a tag `versao=d4`. Cada clique de compra registra o evento `clicou_checkout_<origem>`.
- **Barra do lote:** troque `LOTE_VENDIDO` no script do fim do `index.html`. Preço ("R$ 42" e "3x de R$ 14,85") aparece no topo, na oferta e na barra fixa.
- Assets copiados da D3 para a pasta não depender dela.

## linksmacelista · página de links dos tutoriais

Link único que vai nos PDFs: https://paginas.macelista.com.br/linksmacelista/

- Botões: Instagram (@macelista), Protocolo Resolve com IA (por enquanto o Instagram, link da bio) e grupo de Marketing com IA no WhatsApp.
- Para trocar um destino, mude só o `href` do botão no `index.html`. O link dos PDFs não muda.
