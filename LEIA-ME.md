# Landing pages — Neno Autopeças

6 páginas HTML estáticas compartilhando um único `styles.css`. Sem framework,
sem CDN, sem Google Fonts, sem biblioteca. É só subir a pasta inteira para a
hospedagem (Hostinger, Netlify, Vercel, GitHub Pages — qualquer uma serve).

```
index.html          Autopeças em Pau dos Ferros  (grupo genérico)
embreagem.html      Kit de embreagem
suspensao.html      Amortecedor e suspensão
freio.html          Pastilha, tambor e disco de freio
arrefecimento.html  Radiador, eletroventilador e bomba d'água
linha-pesada.html   MB 1113, D20, C10, F1000 e trator
styles.css          CSS compartilhado pelas 6
assets/             fotos reais da loja + ícone
build.py            gerador (edite aqui e rode `python build.py` para refazer as 6)
sitemap.xml         gerado pelo build — não edite à mão
robots.txt          gerado pelo build — aponta pro sitemap
```

O `build.py` gera as 6 páginas **mais** o `sitemap.xml` e o `robots.txt`. Os dois
saem do mesmo `DOMINIO`, então trocar a variável e rodar o build mantém tudo
coerente de uma vez só.

## Onde fica esta pasta

O clone fica em `nenoautopecas/site` (antes de 24/12/2026, em
`site_neno_autopecas`). Continua um repositório próprio, `neno-autopecas`,
porque o GitHub Pages publica o `main` a partir da raiz: push no `main` é
publicação. O plano do Google Ads e o brief do site estão em `../decisoes/`, e
os logos e fotos originais em `../design/`.

## ANTES DE PUBLICAR — falta 1 coisa (o Ads)

### 1. Domínio  —  resolvido

`DOMINIO`, em `build.py`, está em `https://nenoautopecaspdf.com.br` — o domínio
próprio, já registrado e apontado (o `CNAME` do repositório tem esse valor).
Ele alimenta o `canonical`, o `og:url`, o JSON-LD e o `sitemap.xml`.

Conferido em 31/08/2026: o apex responde 200 em HTTPS, e tanto
`fernandohf.github.io/neno-autopecas` quanto `www.nenoautopecaspdf.com.br`
redirecionam pro apex. Ou seja, existe **um** endereço canônico e nenhum
conteúdo duplicado entre hosts.

> Histórico: o valor original era `https://www.nenoautopecas.com.br`, que é de
> terceiros (titular "Neno Auto Peças Ltda.", CNPJ 38.928.016/0001-31, expira em
> 17/03/2027). Se algum dia esse CNPJ bater com o da loja, dá pra migrar — mas
> só com 301 do domínio atual pro novo, nunca trocando a variável e pronto.

### 2. Colar o snippet do Google Ads
No `<head>` de cada página tem um bloco comentado. Descomente, troque
`AW-XXXXXXXXX` pelo ID da conta e, no script do rodapé, preencha os três rótulos:

```js
var NENO_CONVERSOES = {
  whatsapp: 'AW-XXXXXXXXX/YYYYYYYY',
  ligar:    'AW-XXXXXXXXX/YYYYYYYY',
  rota:     'AW-XXXXXXXXX/YYYYYYYY'
};
```

Crie **três ações de conversão separadas** no Ads (Clique no WhatsApp, Clique
para ligar, Clique em ver rota). Todo elemento com `data-cta="..."` dispara
sozinho — inclusive os botões dentro do catálogo e do rodapé. Com R$ 500/mês e
margem de R$ 53, separar as três é o que vai dizer qual grupo paga a conta.

> Os dois pontos acima são o que sobrou. Imagens, logo, cor da marca, pino do
> mapa e avaliações **já estão prontos e com dado real** — veja abaixo de onde
> cada um veio.

### 3. Verificar o domínio no Search Console

Nada do SEO rende sem isso: é o Search Console que recebe o `sitemap.xml` e
mostra o que o Google indexou. O DNS do domínio está no **Registro.br** (os
servidores são `e.sec.dns.br` e `f.sec.dns.br`, o DNS gratuito deles), então o registro de
verificação se cria lá mesmo, não na Hostinger nem em outro painel.

1. Em <https://search.google.com/search-console>, clique em **Adicionar
   propriedade** e escolha a coluna da **esquerda, "Domínio"** — não a de URL.
   Digite `nenoautopecaspdf.com.br`, sem `https://` e sem `www`.
2. O Google devolve um registro TXT parecido com
   `google-site-verification=xxxxxxxxxxxxxxxxxxxxxxxx`. Copie o valor inteiro.
3. Entre em <https://registro.br>, abra o domínio e vá em **Editar zona DNS**.
4. Adicione uma linha: campo do nome **vazio** (ou `@`, que é o próprio
   domínio), tipo **TXT**, valor = a string que o Google deu, entre aspas se o
   painel pedir. **Não apague os registros A existentes** — são os quatro IPs
   `185.199.108-111.153` que apontam pro GitHub Pages; mexer neles derruba o site.
5. Salve e volte no Search Console pra clicar em **Verificar**. O TTL da zona é
   de 15 minutos; se falhar na primeira, espere e tente de novo.

Feito isso, em **Sitemaps** envie `sitemap.xml` (só o nome do arquivo, o painel
já completa o domínio).

> Por que "Domínio" e não "Prefixo de URL": a propriedade de domínio cobre de
> uma vez o apex, o `www` e o `http`/`https`. Como o `www` e o `github.io`
> redirecionam pro apex, é a única forma de ver tudo num relatório só.

## Uma coisa que foi removida de propósito

O JSON-LD **não** traz mais `aggregateRating` nem `review`. A regra do Google é
que review "self-serving" — a nota da própria empresa, marcada no site dela —
não vale pra `LocalBusiness`: não gera estrela na busca e ainda arrisca ação
manual em dados estruturados.

A nota continua **visível na página**, em HTML normal, com as avaliações reais.
Quem alimenta a estrela na busca é o Perfil da Empresa no Google, não a marcação
do site — então na prática não se perde nada.

## O que mudou nesta revisão

### Fotos reais no lugar dos placeholders
As imagens coloridas de "SUBSTITUIR" sumiram. Em `assets/` agora estão as fotos
do próprio **Perfil da Empresa da loja no Google** (o mesmo link do Maps),
recortadas, tratadas e convertidas para WebP:

| arquivo | o que é | tamanho | onde aparece |
| --- | --- | --- | --- |
| `hero-fachada.webp` | fachada com o letreiro novo e a loja aberta | 1040 × 585 | hero |
| `fachada-noite.webp` | letreiro aceso à noite | 880 × 586 | galeria (foto grande) |
| `balcao.webp` | balcão por dentro | 880 × 586 | galeria |
| `estoque.webp` | corredor de prateleiras | 880 × 586 | galeria |
| `atendimento.webp` | atendente ao lado das caixas etiquetadas | 880 × 586 | galeria |
| `produtos.webp` | fluido de freio e produtos no expositor | 880 × 495 | galeria |
| `linha-pesada.webp` | depósito com tambores e caixas | 880 × 586 | bloco escuro |
| `fachada.webp` | foto de capa | 1200 × 630 | `og:image` (WhatsApp/Facebook) |
| `icone-180.png` | ícone da marca | 180 × 180 | `apple-touch-icon` |
| `icone.svg` | mesmo ícone em vetor | quadrado | `favicon` |

Para trocar qualquer uma, **mantenha o nome do arquivo** e, se a proporção mudar,
corrija o `width`/`height` no `build.py` (a lista `GALERIA` e o `<img>` do hero).
Esses números existem para o navegador reservar o espaço e não empurrar a página
durante o carregamento — número errado piora o CLS.

Para converter JPG → WebP: `cwebp -q 50 foto.jpg -o assets/hero-fachada.webp`.
Alvo: hero abaixo de 60 KB, as da galeria abaixo de 50 KB.

### Logo de verdade, desenhado no HTML
O `logo-horizontal.svg` de placeholder foi apagado. A assinatura é **desenhada
inline no HTML**: o ícone (carro, motor com raio, disco de freio e porca
laranja) sai da função `marca_svg()` do `build.py`, e o "NENOAUTOPEÇAS" é texto
com a fonte do sistema. Vantagem: zero requisição, e a versão clara/escura sai
da mesma fonte (o rodapé usa `marca(escuro=True)`).

O traçado do carro é o **vetor oficial**, extraído do logo horizontal da
agência: as curvas estão nas constantes `CARRO_TRACO` (corpo, rodas e motor) e
`CARRO_LARANJA` (disco de freio e porca), reescaladas do original de 5734
unidades para o `viewBox="0 0 160 81.5"` com uma casa decimal — o desvio máximo
é 0,05 unidade, invisível nos 34 px em que o ícone aparece. Só as cores mudam:
onde o logo original é cinza, aqui entra `#2c3448` no topo e branco no rodapé.

O favicon (`assets/icone.svg`) e o `apple-touch-icon` (`assets/icone-180.png`)
usam esse mesmo vetor dentro de um quadrado marinho. O SVG é gerado pelo
`build.py` (`icone_quadrado()`) junto com as páginas; o PNG de 180 px é
exportado à mão a partir dele. Virou arquivo em vez de `data:` URI porque o
desenho oficial é detalhado demais para repetir no `<head>` de cada página.

Para trocar o desenho, substitua as duas constantes — nada mais no código sabe
o formato do carro.

### Uma cor de laranja só, tirada da fachada
Os três laranjas divergentes acabaram. As cores foram **amostradas da foto da
fachada**: o letreiro é `#2c3448` (azul-marinho) e o portão/letras é `#ed7a16`.
No topo do `styles.css`:

| variável | valor | uso |
| --- | --- | --- |
| `--laranja` | `#ed7a16` | preenchimento (botão, selo, faixa) — 7,2:1 com texto preto |
| `--laranja-texto` | `#a34500` | texto e link sobre branco — 5,4:1 (AA) |
| `--marinho` | `#2c3448` | topo escuro, rodapé, chips de montadora — 11,4:1 com branco |

O laranja claro **nunca** é usado como texto sobre branco (reprova em 2,9:1).

### Pino do mapa exato
O `geo` do JSON-LD estava com a coordenada aproximada do centro da cidade. Agora
usa o pino real do Perfil da Empresa: **-6.1180038, -38.2055928** (constantes
`LAT`/`LNG` no `build.py`). Elas também alimentam as metatags `geo.position` e
`ICBM`.

### Avaliações reais do Google
A caixa "espaço reservado" virou uma seção de verdade, em **HTML estático**
(nenhum widget externo — cada script de fora custa perto de meio segundo no 4G):

- nota **4,9** com **34 avaliações**, no selo do topo, no rótulo do hero, na
  faixa de números e na seção;
- 4 comentários reais, com nome e data, copiados do Perfil da Empresa;
- `aggregateRating` + `review` no JSON-LD, para a estrelinha aparecer no
  resultado do Google.

Tudo fica em `NOTA`, `QTD_AVALIACOES` e `AVALIACOES`, no topo do `build.py`.
**Reveja de tempos em tempos**: se a nota mudar no Google e não mudar aqui, o
`aggregateRating` fica mentindo — e isso o Google pune.

### Cara mais moderna
- Hero em duas colunas com a foto da fachada, sombra alta e etiqueta flutuante
  com a nota do Google.
- Tira de 4 garantias logo abaixo do hero (leva hoje · 4,9 no Google · nota e
  garantia · formas de pagamento).
- Cartões com ícone, faixa lateral em degradê e elevação no hover.
- Galeria da loja em mosaico (foto grande + 4 menores), com legenda sobre
  degradê e zoom suave no hover.
- Catálogo, FAQ e blocos escuros repaginados; a família da variante fica com o
  cabeçalho laranja sólido, impossível de não ver.
- Seta que gira no `<details>`, selo "Aberto agora" com pulso, revelação suave
  ao rolar (`IntersectionObserver`).
- **Tudo isso degrada sozinho**: sem JS, o conteúdo aparece normal; com
  `prefers-reduced-motion: reduce`, toda animação e transição é desligada.

## O que já estava pronto e continua

- Barra fixa de ação com WhatsApp, Ligar e Rota — rodapé no celular, topo no
  desktop. Nunca sai da tela.
- Selo "Aberto agora · fecha às 17:00" / "Fechado agora · abre às 07:00",
  calculado em JS no fuso da loja (America/Fortaleza), não no do celular do
  visitante. Atualiza a cada minuto. O horário bate com o do Perfil da Empresa.
- Mensagem do WhatsApp pré-preenchida e **diferente por página** e por família do
  catálogo. A do bloco de oficina se identifica como oficina, separada das outras.
- Catálogo em 5 famílias com âncoras `#embreagem`, `#suspensao`, `#freio`,
  `#arrefecimento`, `#linha-pesada`. Na variante correspondente, a família aparece
  primeiro e já aberta. No desktop todas abrem sozinhas.
- JSON-LD `AutoPartsStore` com telefone, endereço, horário em duas faixas,
  geo, `areaServed` com as 17 cidades — mais um `FAQPage` com as 6 perguntas.
- Mapa do Google só carrega depois do clique — nenhum iframe no load.
- Zero requisição externa no carregamento. Font-stack do sistema.
- Sem popup, sem intersticial, sem carrossel, sem contagem regressiva.

## Números conferidos

| | |
| --- | --- |
| HTML por página | ~52 KB (12 KB com gzip) |
| CSS (uma vez, fica em cache) | 28 KB (7 KB com gzip) |
| Foto do hero | 59 KB |
| **Carga inicial completa** | **~78 KB com gzip** (limite pedido: 200 KB) |
| Todas as imagens somadas | 376 KB (as da galeria só carregam ao rolar) |
| Botões abaixo de 48 px de altura | 0 |
| Erros de JS no console | 0 |
| Requisições externas no load | 0 |
| Rolagem horizontal em 360/390/414 px | nenhuma |

## Como refazer as páginas

Todo o texto está em `build.py` (dicionários `VARIANTES`, `FAMILIAS`, `FAQ`,
`AVALIACOES`, `GALERIA`). Edite lá e rode:

```bash
python build.py
```

Isso reescreve os 6 HTML. Não edite os HTML na mão se pretende rodar o gerador de
novo — eles são substituídos.

## Sobre o que não foi inventado

O texto não promete nada que não estava na ficha da loja: não fala em preço, não
fala em faturamento, não promete prazo de entrega fechado, não cita marca de peça
que não foi informada. Onde a ficha era omissa (formas de pagamento além do
cartão, entrega para outras cidades), a resposta do FAQ ficou no que a ficha
confirma — "faz entrega" e "combina no WhatsApp". **Leia as 6 respostas do FAQ
antes de publicar** e ajuste o que não bater com a rotina da loja.

Os números da faixa escura (+30 mil peças, +7 mil itens, Alto Oeste) vieram da
ficha da loja e não foram conferidos aqui — se algum não se sustentar, tire.
A nota 4,9 e as 34 avaliações, essas sim, saíram do Perfil da Empresa no Google.
