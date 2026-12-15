# 12 Prompts Financeiros — página de vendas

Site estático (HTML + CSS, sem build). Arquivos:

- `index.html` — a página
- `images/` — imagens usadas na página
- `vercel.json` — configuração da Vercel (cache das imagens)

## Antes de publicar
Depois que o domínio existir, trocar em `index.html` o `og:image` para um link completo:
`https://SEU-DOMINIO/images/ebook-12-prompts.webp`

## Deploy
1. Enviar esta pasta para um repositório no GitHub.
2. Na Vercel: Add New → Project → importar o repositório.
3. Framework Preset: **Other**. Build Command: vazio. Output Directory: vazio (raiz). Clicar em Deploy.
