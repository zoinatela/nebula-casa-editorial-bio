# Nébula Casa Editorial — Link-in-bio (Instagram)

Página única mobile-first para o link do Instagram da **Nébula Casa Editorial**.

**Live (GitHub Pages):** https://zoinatela.github.io/nebula-casa-editorial-bio/

Cole essa URL no campo **Link** do perfil Instagram: [@nebulaeditorial](https://www.instagram.com/nebulaeditorial/)

## O que entra nesta bio

Só produtos **BR / PT-BR** (não inclui lojas EN/ES internacionais):

| Seção | Produtos |
|-------|----------|
| **Vida em Ordem** | Kit, Dinheiro, Renda Extra, Corpo e Mente, Conversa, Pack Planilha |
| **Rumo ENEM 2026** | Guia PDF · Guia + App |
| **IA que Converte** | Criativos, Prompts, WhatsApp, Cobrar |

## Como atualizar links

Edite **apenas** `js/links.js`:

```js
window.NEBULA_BIO_LINKS = {
  kit: "https://hotmart.com/...",
  dinheiro: "https://...",
  // ...
};
```

As chaves batem com `data-link="..."` no `index.html`. Depois do deploy, o `bio.js` aplica os hrefs em todos os botões.

| Chave | Produto | Destino atual |
|-------|---------|---------------|
| `kit` | Kit Vida em Ordem | Hotmart checkout |
| `dinheiro` | Dinheiro no Controle | Hotmart Host |
| `renda` | Renda Extra Digital | Hotmart marketplace |
| `corpo` | Corpo e Mente em Casa | Hotmart marketplace |
| `conversa` | Conversa que Conecta | Hotmart marketplace |
| `planilha` | Pack Planilha + Guia | Hotmart marketplace |
| `enemGuia` | Rumo ENEM — só guia | Hotmart marketplace |
| `enemApp` | Rumo ENEM — guia + app | Hotmart marketplace |
| `iaCriativos` … `iaCobrar` | IA que Converte | Páginas da loja BR (checkout ainda placeholder) |
| `instagram` | Perfil | instagram.com/nebulaeditorial |

Quando a Hotmart/Kiwify da coleção IA tiver checkout real, troque `iaCriativos` (etc.) pelos links `pay.hotmart` / `pay.kiwify`.

## Capas

Imagens em `img/` copiadas das lojas BR:

- Vida: `kit-vida-em-ordem/loja/img/`
- ENEM: `nebula-rumo-enem-loja/img/`
- IA: `nebula-ia-que-converte-loja/img/`
- Selo: `img/selo-nebula.svg`

## Deploy

Repositório: [zoinatela/nebula-casa-editorial-bio](https://github.com/zoinatela/nebula-casa-editorial-bio)

GitHub Pages em `main` / root.

```bash
cd C:\Users\PC\Projects\nebula-casa-editorial-bio
git add -A
git commit -m "chore: update bio links or covers"
git push
```

Aguarde 1–2 minutos e abra a URL do Pages no celular (navegador do Instagram).

## Marca

- Teal `#0F766E` · cream `#F3EFE8` · ink `#121A22`
- Fontes: Fraunces + Source Sans 3
