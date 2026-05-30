# Passarinho Assets

Imagens publicas (logo e icones) do **Instituto Passarinho**, servidas via CDN
para uso em assinaturas de e-mail e outras superficies externas.

## Por que este repo

O codigo do site fica num repositorio privado. Estas imagens, por outro lado,
precisam ser servidas em **URLs publicas, HTTPS, com `Content-Type: image/png`**
para funcionarem dentro de clientes de e-mail. Por isso vivem aqui, num repo
publico minimo, e sao entregues pelo CDN [jsDelivr](https://www.jsdelivr.com/)
sem custo, com cache global.

## URLs (jsDelivr)

```
https://cdn.jsdelivr.net/gh/renangguerra87/passarinho-assets@main/email/logo-passarinho.png
https://cdn.jsdelivr.net/gh/renangguerra87/passarinho-assets@main/email/passarinho.png
https://cdn.jsdelivr.net/gh/renangguerra87/passarinho-assets@main/email/ic-whatsapp.png
https://cdn.jsdelivr.net/gh/renangguerra87/passarinho-assets@main/email/ic-instagram.png
https://cdn.jsdelivr.net/gh/renangguerra87/passarinho-assets@main/email/ic-site.png
```

## Conteudo

`email/` — kit usado nas assinaturas de e-mail do instituto:

| Arquivo | Dimensoes | Uso |
|---|---|---|
| `logo-passarinho.png` | 400 x 400 | Logo completo (passarinho + nome) |
| `passarinho.png` | 200 x 200 | So o passarinho |
| `ic-whatsapp.png` | 36 x 36 | Icone WhatsApp |
| `ic-instagram.png` | 36 x 36 | Icone Instagram |
| `ic-site.png` | 36 x 36 | Icone site/globo |
