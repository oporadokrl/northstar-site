# Site de apresentação do Northstar CRM

Site estático (HTML e CSS, sem JavaScript) que apresenta as funções do CRM. Fica separado do sistema: nada aqui roda no
servidor do CRM.

```
site/            o que é publicado
  index.html     a página
  styles.css     o estilo (mesmas cores do tema escuro do CRM)
  img/           os prints das telas, em WebP
  favicon.svg
  _headers       cabeçalhos de segurança e cache (o Cloudflare Pages lê; o GitHub Pages ignora)
.github/workflows/pages.yml   publica a pasta site/ no GitHub Pages a cada push no main
```

## Antes de publicar: o contato

Troque os dois marcadores em `site/index.html` (procure por `CONTATO`):

- **WhatsApp:** `5500000000000` aparece 3 vezes. Use DDI + DDD + número, só dígitos (ex.: `5511912345678`).
- **E-mail:** `contato@seudominio.com.br`.

## Ver no computador

```sh
cd site && python3 -m http.server 5057
# abra http://127.0.0.1:5057
```

## Publicação

O site está no **GitHub Pages**: https://oporadokrl.github.io/northstar-site/ — cada `git push` no `main` publica
de novo em ~1 minuto (veja a aba *Actions* do repositório).

Os prints mostram uma empresa fictícia: nomes, clientes e valores são inventados.

### Alternativa: Cloudflare Pages

**Opção A, pelo GitHub (atualiza sozinho a cada `git push`):**

1. Use este mesmo repositório (`oporadokrl/northstar-site`).
2. No Cloudflare: *Workers & Pages › Create › Pages › Connect to Git* e escolha o repositório.
3. Configuração do build:
   - **Framework preset:** None
   - **Build command:** deixe vazio
   - **Build output directory:** `site`
4. *Save and Deploy*. Em ~1 minuto o site está em `https://<nome>.pages.dev`.

**Opção B, sem GitHub:** *Workers & Pages › Create › Pages › Upload assets* e arraste a pasta `site/`.
Ou pelo terminal: `npx wrangler pages deploy site --project-name northstar-crm`.

**Domínio próprio:** no projeto, *Custom domains › Set up a domain* (ex.: `www.seudominio.com.br`). O Cloudflare cria o
certificado HTTPS sozinho.
