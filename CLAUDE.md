# Protocolo Corpo Novo: site

Landing page de venda do Protocolo Corpo Novo, curso em videoaulas do fisioterapeuta Leonardo Feltrin. Site estático publicado na Hostinger pelo Git: um push na branch `main` coloca a alteração no ar.

Para criar ou editar páginas, use o agente `criador-de-sites` (`.claude/agents/criador-de-sites.md`), que traz as regras de layout, conteúdo e publicação.

## Arquivos

- `index.html`: a página inteira (HTML, CSS e JS no mesmo arquivo).
- `img/`: fotos do site, com caminho relativo.
- `videos/aulas/`: trechos de 2 s das aulas (seção `#aulas`, "Veja como são as aulas por dentro"), 960x540 sem som; capas em `img/aula-*.webp`. Os originais vieram em 4K HDR (HLG) do iPhone.
- `videos/`: depoimentos em MP4 (H.264 720x1280, ~5–10 MB cada); a capa de cada um fica em `img/capa-*.webp`.
- `.htaccess`: cache, compressão e bloqueio de arquivos internos.
- `robots.txt`: libera indexação.
- `package.json` e `build.js`: só para o deploy Node.js da Hostinger; o build copia os arquivos públicos para `dist/`. Se criar um arquivo público novo na raiz, inclua-o na lista `PUBLICOS` do `build.js`.

## Oferta e pacotes

- Bronze R$ 49,90, ancoragem "De R$ 137,99" (checkout https://pay.cakto.com.br/qizdgpz_1292828): módulo Emagrecimento, Ganho de Massa e Alta Performance (iniciante, intermediário, avançado).
- Prata R$ 73,90, ancoragem "De R$ 237,89" (checkout https://pay.cakto.com.br/39aj2ok_1292829): tudo do Bronze + Método Barriga Negativa (LPF).
- Ouro R$ 97,90 no lançamento, ancoragem "De R$ 567,78" (soma dos valores de referência; economia de R$ 469,88): tudo do Prata + módulo Alívio de Dores + bônus Comunidade exclusiva. É o pacote que a página empurra.

## Dados da empresa

- WhatsApp: +55 54 99616-0904, botão fixo (`#wa`) com mensagem pronta; balão "Tem alguma dúvida?" aparece após 8 s ou 35% de rolagem, some em 10 s e volta aos 5 min.
- CNPJ 49.693.570/0001-01 (sem razão social na página). Contato: fisioterapiaepilatesvida@gmail.com.
- Pagamento: Pix, cartão em até 12x, Apple Pay, Google Pay, PicPay, dois cartões ou cartão + Pix. Acesso imediato após a confirmação e vitalício.

## Pendências conhecidas

- Checkout do Ouro na Cakto: https://pay.cakto.com.br/4qeu6do_1283008 (12x de R$ 10,20 ou R$ 97,90 à vista).
- Antes/depois: 4 pares em `img/antes-N.webp` e `img/depois-N.webp`, sem nomes (12, 52, 78 e 30 semanas). Os vídeos de depoimento (Cladis, Marcilene, Elias) já estão no site. As fotos do Leonardo já estão em `img/leonardo-hero.webp` e `img/leonardo-perfil.webp`.
- Data de fim da oferta: `FIM_OFERTA` no script do final do `index.html`.

## Rastreamento

- Meta Pixel: o ID fica em `var META_PIXEL_ID = '';` no `<head>` do `index.html` (só os números, do Gerenciador de Eventos da Meta). Vazio = nada carrega. Pixel ID ainda não informado.
- Eventos da página: `PageView` (ao abrir), `ViewContent` (uma vez, quando `#planos` aparece; valor 97,90 BRL), `AddToCart` (clique em qualquer link `pay.cakto.com.br`, com pacote, valor e código do checkout), `Contact` (clique no WhatsApp) e `QuizResultado` (personalizado, com `pacote`). Os pushes `cta_click` e `quiz_result` no `dataLayer` continuam.
- `InitiateCheckout` e `Purchase` vêm da Cakto: não dispare na landing (duplicaria os dados). Para isso o mesmo pixel precisa estar cadastrado em cada produto na Cakto (Ouro, Prata e Bronze).
- UTMs: `utm_source`, `utm_medium`, `utm_campaign`, `utm_content`, `utm_term`, `fbclid`, `src` e `sck` da URL são repassados aos links da Cakto (e guardados em `sessionStorage`), para a venda ser atribuída ao anúncio.
- Padrão de UTM nos anúncios da Meta (parâmetros de URL), no formato que o relatório da Cakto lê (campanha → conjunto → anúncio como `nome|id`, posicionamento em `utm_term`):
  `utm_source=FB&utm_campaign={{campaign.name}}|{{campaign.id}}&utm_medium={{adset.name}}|{{adset.id}}&utm_content={{ad.name}}|{{ad.id}}&utm_term={{placement}}`
