# Oticas Vitoria - Landing Page

Projeto estatico da pagina da Oticas Vitoria, com HTML, CSS e JavaScript separados para facilitar manutencao e deploy.

## Estrutura

- `index.html`: entrada principal para deploy.
- `oticas-vitoria.html`: versao alternativa da pagina (mesmo conteudo base).
- `styles.css`: estilos da pagina.
- `script.js`: interacoes e animacoes.
- `foto-perfil-instagram.jpg`: asset local.

## Rodar localmente

Basta abrir `index.html` no navegador.

## Publicar no GitHub

```bash
git init
git add .
git commit -m "chore: estrutura pronta para deploy"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/SEU_REPOSITORIO.git
git push -u origin main
```

## Deploy no Vercel

### Opcao 1: via dashboard

1. Acesse https://vercel.com/new.
2. Importe o repositorio do GitHub.
3. Mantenha as configuracoes padrao (Static Site).
4. Clique em Deploy.

### Opcao 2: via CLI

```bash
npm i -g vercel
vercel
```

Quando solicitado pela CLI:

- Project Name: escolha um nome.
- Framework: `Other`.
- Output Directory: deixe em branco.

## Observacoes

- O arquivo `vercel.json` inclui configuracao minima para URLs limpas.
- O deploy usa `index.html` como entrada padrao.
