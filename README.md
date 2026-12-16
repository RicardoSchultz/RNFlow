# RNFlow — Tecnologia que simplifica negócios

Site institucional estático da RNFlow, com foco em automação de processos, Power Platform, SharePoint, desenvolvimento web e sustentação.

## Estrutura

- `index.html` — conteúdo e estrutura da página.
- `style.css` — identidade visual e layout responsivo.
- `app.js` — menu mobile, detalhes dos projetos e formulário de diagnóstico pelo WhatsApp.
- `assets/rnflow.png` — logotipo oficial da RNFlow.
- `.nojekyll` — evita processamento Jekyll no GitHub Pages.

Não há dependências externas, instalação npm ou processo de build.

## Testar localmente

Abra `index.html` no navegador, ou use um servidor local:

```bash
python -m http.server 8000
```

Acesse http://localhost:8000/.

## Atualizar o GitHub

Faça uma cópia de segurança ou crie uma branch antes de substituir os arquivos atuais. Extraia os arquivos deste ZIP diretamente no diretório que o seu repositório já publica (normalmente a raiz ou a pasta `docs`). Preserve os arquivos de configuração de hospedagem existentes, como o CNAME, quando aplicável.

Exemplo utilizando Git:

```bash
git checkout -b melhoria-site-rnflow
git add index.html style.css app.js assets/rnflow.png .nojekyll README.md
git commit -m "Atualiza site institucional da RNFlow"
git push -u origin melhoria-site-rnflow
```

Revise as mudanças e abra um pull request para a branch de publicação do seu repositório. Se estiver usando GitHub Pages, confira em Settings > Pages se a branch e a pasta de origem estão corretas.

## Antes de publicar

- Confirme o e-mail `contato@rnflow.com.br` e o número do WhatsApp no HTML e no JavaScript.
- Os dashboards do hero e do portfólio são demonstrações com dados fictícios. Substitua por imagens autorizadas dos seus projetos reais quando desejar.
- O formulário abre uma conversa no WhatsApp com texto preenchido. Não envia mensagens automaticamente, não salva leads e não necessita de servidor.
- A URL canônica e as tags Open Graph foram preparadas para `https://rnflow.com.br/`. Caso a URL ou a localização do logo seja diferente, ajuste-as.
- O site não inclui rastreamento Google Analytics ou Search Console; configure separadamente se desejar.
