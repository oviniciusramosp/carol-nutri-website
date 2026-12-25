# Site — Carol Nutri

Site público da nutricionista. App **Astro** estático, hospedado no **GitHub Pages**.
Este repositório é a **única fonte** do site. O dashboard e o app do paciente
ficam no repositório `carol-nutri-knowledge` e não têm cópia do site.

## Estrutura

```text
.
├── public/                 # arquivos servidos como estão
│   ├── images/             # logo, fotos, og-image
│   ├── favicon.png
│   ├── apple-touch-icon.png
│   └── .nojekyll           # GitHub Pages não deve passar o build pelo Jekyll
├── src/
│   ├── components/         # Header, Footer, blocos reutilizáveis
│   ├── layouts/            # BaseLayout.astro — html/head/body de todas as páginas
│   ├── lib/                # site.ts — nome, descrição (não é um utils.ts)
│   ├── pages/              # rotas: index.astro → /, 404.astro → 404.html
│   └── styles/             # global.css — tokens da marca + Tailwind v4
├── astro.config.mjs
└── package.json            # @carol/www
```

Regras iguais ao resto do repo: identificadores em inglês, copy da UI em português.
Rotas futuras de SEO em PT (`/sobre`, `/servicos`, `/contato`) — criar o arquivo
em `src/pages/sobre.astro`, etc. Componente usado por uma página fica ao lado;
na segunda chamada, sobe para `src/components/`.

## Desenvolvimento

```bash
nvm use
npm install
npm run dev          # http://localhost:4321
npm run build        # saída em dist/
npm run preview      # serve o dist localmente
```

## GitHub Pages + domínio

Produção: https://nutricarolagostini.com (só o Astro, sem dados de saúde).
Cada push no `main` publica pelo workflow [`deploy.yml`](.github/workflows/deploy.yml).

### DNS (Cloudflare)

O domínio é registrado na Namecheap, e o DNS fica na Cloudflare desde 2026-12-25
(conta oviniciusramos, plano Free; nameservers `gannon` / `melinda.ns.cloudflare.com`).
Edite os registros na Cloudflare: os que continuam na Namecheap não valem mais e só
servem para voltar atrás.
Canonical: apex. `www` redireciona via GitHub Pages.

Os registros do site ficam em **DNS only** (nuvem cinza): com o proxy ligado, o GitHub
pode não conseguir renovar o certificado. O subdomínio `fotos` é do app e do dashboard
(`docs/cloudflare.md` no `carol-nutri-knowledge`).

Não há encaminhamento de e-mail no domínio. Os MX `eforward*.registrar-servers.com` e o
SPF vieram da Namecheap sem nenhum endereço cadastrado; troque-os se um dia houver e-mail.

| Type | Host | Value | TTL |
| --- | --- | --- | --- |
| A | `@` | `185.199.108.153` | Automatic |
| A | `@` | `185.199.109.153` | Automatic |
| A | `@` | `185.199.110.153` | Automatic |
| A | `@` | `185.199.111.153` | Automatic |
| AAAA | `@` | `2606:50c0:8000::153` | Automatic |
| AAAA | `@` | `2606:50c0:8001::153` | Automatic |
| AAAA | `@` | `2606:50c0:8002::153` | Automatic |
| AAAA | `@` | `2606:50c0:8003::153` | Automatic |
| CNAME | `www` | `oviniciusramosp.github.io.` | Automatic |

No GitHub: **Settings → Pages → Custom domain** = `nutricarolagostini.com`,
depois **Enforce HTTPS** quando o certificado aparecer (até 24 h após o DNS).
O arquivo [`public/CNAME`](public/CNAME) documenta o mesmo host; com deploy
via Actions o GitHub lê o domínio nas settings, não esse arquivo.

## Tokens

As cores em `src/styles/global.css` espelham o `@theme` de `src/app/globals.css`
no dashboard (`carol-nutri-knowledge`).
Não inventar hex no componente — token primeiro, depois a classe Tailwind
(`bg-almond`, `text-coffee`, `border-taupe`).
