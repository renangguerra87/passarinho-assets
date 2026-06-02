# Passarinho Assets

Imagens publicas (logo e icones) do **Instituto Passarinho**, servidas via CDN
para uso em assinaturas de e-mail, paginas placeholder e outras superficies externas.

## Por que este repo

O codigo do site fica num repositorio privado. Estas imagens, por outro lado,
precisam ser servidas em **URLs publicas e HTTPS** para funcionarem em clientes
de e-mail e em paginas standalone. Por isso vivem aqui, num repo publico
minimo, e sao entregues pelo CDN [jsDelivr](https://www.jsdelivr.com/) sem
custo, com cache global.

## Conteudo

### `email/` — kit das assinaturas de e-mail (PNG, raster, fixo)

PNGs nas dimensoes exatas pra inserir em assinatura HTML:

| Arquivo | Dimensoes | Uso |
|---|---|---|
| `logo-passarinho.png` | 400 x 400 | Logo completo (passarinho + nome) |
| `passarinho.png` | 200 x 200 | So o passarinho |
| `ic-whatsapp.png` | 36 x 36 | Icone WhatsApp |
| `ic-instagram.png` | 36 x 36 | Icone Instagram |
| `ic-site.png` | 36 x 36 | Icone site/globo |

### `logo/` — versoes vetoriais da marca (SVG, escalavel)

Pra superficies que renderizam SVG (paginas web, placeholder etc.):

| Arquivo | Uso |
|---|---|
| `passarinho.svg` | Desenho do passarinho (mascote), viewBox 0 0 500 500 |
| `tipografia.svg` | Lettering "Passarinho" oficial, viewBox 25 205 450 120 |

## URLs (jsDelivr)

```
https://cdn.jsdelivr.net/gh/renangguerra87/passarinho-assets@main/email/logo-passarinho.png
https://cdn.jsdelivr.net/gh/renangguerra87/passarinho-assets@main/email/passarinho.png
https://cdn.jsdelivr.net/gh/renangguerra87/passarinho-assets@main/email/ic-whatsapp.png
https://cdn.jsdelivr.net/gh/renangguerra87/passarinho-assets@main/email/ic-instagram.png
https://cdn.jsdelivr.net/gh/renangguerra87/passarinho-assets@main/email/ic-site.png
https://cdn.jsdelivr.net/gh/renangguerra87/passarinho-assets@main/logo/passarinho.svg
https://cdn.jsdelivr.net/gh/renangguerra87/passarinho-assets@main/logo/tipografia.svg
```
