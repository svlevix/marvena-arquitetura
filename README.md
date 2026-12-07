# Marvena Arquitetura

Site institucional da **Marvena Arquitetura** — estúdio especializado em projetos residenciais, reformas estruturais e espaços comerciais, do estudo do terreno ao caderno executivo de obra em 4 etapas.

## Estrutura do projeto

```text
.
├── index.html          # Página principal (layout editorial monocromático)
├── privacy.html        # Política de privacidade
├── terms.html          # Termos de uso
├── credits.html        # Créditos das fotografias licenciadas
├── favicon.svg         # Ícone do navegador
├── share.jpg           # Imagem de prévia Open Graph / compartilhamento
├── vercel.json         # Configuração estática para deploy na Vercel
└── assets/
    └── img/            # Fotografias otimizadas utilizadas no site
```

## Como visualizar localmente

Como o projeto é 100% estático (HTML, CSS e JavaScript puros, sem etapa de build), basta servir a raiz do repositório com qualquer servidor HTTP local:

```bash
npx serve .
```

## Deploy

Configurado para publicação direta na **Vercel** como site estático.
