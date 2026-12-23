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

- Botões: Instagram (@macelista), Protocolo Resolve com IA (página oficial, resolve_com_ia_d3) e grupo de Marketing com IA no WhatsApp.
- Para trocar um destino, mude só o `href` do botão no `index.html`. O link dos PDFs não muda.

## imersao-3c-va · Imersão 3C (Claude Code | Codex), 23 e 24 de janeiro de 2027

Página nova de venda de ingresso, no visual do vídeo do hero (creme, terracota, cartões e os agentes em SVG). Da D3 vem só a parte técnica: CSS inline, fonte local pré-carregada, imagens webp com carregamento sob demanda, vídeos que só carregam no toque e Clarity depois do primeiro gesto.

- `index.html`: página única. Tudo o que muda fica no bloco CONFIGURAÇÃO do script final: `CHECKOUT_URL`, `LOTE` (nome e preço), `LOTE_VENDIDO` (% real; 0 esconde a barra) e `VIDEO_VTURB` (código do Vturb ou do Panda; vazio usa o vídeo da própria pasta).
- `assets/videos/imersao-3c-hero-720.mp4`: versão leve do vídeo (4,7 MB), carregada só quando a pessoa toca na capa.
- `assets/agentes/`: os 8 agentes do vídeo.
- Depoimentos: prints e vídeos (Panda) do Protocolo Resolve com IA, identificados como imersão anterior.
- Clarity: preencher `CLARITY_ID` no topo do `index.html`.
- Pendências marcadas em amarelo na própria página (classe `pend`): gravação, grupo e materiais, garantia, custo da ferramenta, requisitos do computador, programação dos dias, próximo lote e o que sai montado.

## imersao-3c-vb · versão B da Imersão 3C (revisão de design aplicada)

Mesma oferta da `imersao-3c-va/`, com os 13 ajustes da revisão de 15/12: botão e preço na primeira tela do celular, sem sobrancelhas, a demonstração sexta/segunda como momento principal (fundo noite e mesa, fila que enche ao aparecer), time e controle juntos com carrossel no celular, ferramenta e famílias dentro do fim de semana, oferta em formato de ingresso, "Por que tão barato" junto de quem conduz, textos de botão unificados, vídeo com aviso de falha e contraste corrigido. Página cerca de 30% mais curta no celular.

Dados confirmados pelo Marcelo: sem gravação; garantia até 23/01; Claude Pro ou ChatGPT Plus; família de Marketing (Salomão e 7 agentes) montada ao vivo e modelos de Atendimento e Vendas; Lote 1 R$ 27; grupo de WhatsApp, materiais e prompts. Configuração no fim do `index.html` (`CHECKOUT_URL`, `LOTE`, `LOTE_VENDIDO`, `VIDEO_VTURB`) e `CLARITY_ID` no topo. O título "menos que um lanche" troca sozinho quando `LOTE.valor` passa de R$ 30.

## links · link da bio do @macelista

https://paginas.macelista.com.br/links/ · hub com 4 cards, nesta ordem: Imersão 3C (primário, fundo escuro com borda e botão terracota, vai para `imersao-3c-vb`), Protocolo Resolve com iA (lista de espera), Comunidade Resolve com iA (checkout direto da Hotmart, ícone `icone-comunidade.webp`) e Falar com Salomão (WhatsApp 5561998851281 com a mensagem "Vim do Instagram e quero falar sobre os cursos do Macelista.", sem UTM).

- Para trocar um destino, mude só o `href` do card no `index.html`, mantendo os `utm_` (source instagram, medium bio, campaign link_da_bio, content com o nome do botão).
- Foto: recorte da foto da D3 (`marcelo-foto.webp`). Logos: Imersão 3C e Protocolo, copiados para a pasta.
- Pixel igual ao das outras páginas; Clarity no projeto `yqguf11028` com a tag `versao=links`. Cada clique dispara `CliqueLinkBio` no Pixel (parâmetro `botao`) e `clicou_<botao>` no Clarity.
- Sem preço em nenhum card: o valor do lote aparece só na página de destino.

## vps-hostinger · guia público da VPS e da chave SSH

https://paginas.macelista.com.br/vps-hostinger/ · passo a passo para iniciantes: contratar o KVM 1 mensal, instalar o Ubuntu, criar a chave SSH, testar e informar o acesso à IA. Página única com CSS inline, visual minimalista (preto, cinza e verde-azulado), sem Pixel nem Clarity.

- Prints em `assets/`, sem CPF, e-mail, IP ou QR Code reais.
- Preços vistos em 22/12/2026: ao mudar, atualize a tabela da parte 1 e a data.
