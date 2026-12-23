# Doc Perito

Site institucional da Doc Perito, empresa de perícias médicas judiciais e extrajudiciais em São Paulo.

**No ar em:** https://www.docperito.com.br

## Tecnologias

- [Next.js 16](https://nextjs.org) (App Router, exportação estática) e React 19
- TypeScript
- Tailwind CSS v4
- GitHub Pages, com deploy pelo GitHub Actions

O site é 100% estático: não há servidor, banco de dados nem chaves de API. O formulário de contato abre o WhatsApp com a mensagem preenchida.

## Como rodar

Requer Node.js 22 (versão definida em `.nvmrc`).

```bash
npm ci
npm run dev
```

Abra http://localhost:3000.

## Comandos

| Comando | O que faz |
|---|---|
| `npm run dev` | Inicia o ambiente de desenvolvimento |
| `npm run build` | Gera o site estático em `out/` |
| `npm run lint` | Verifica o código com ESLint |
| `npm run images` | Recria as imagens otimizadas a partir de `assets/images` |

Para ver o resultado do build, use `npx serve out`. O `npm start` não funciona com exportação estática.

## Estrutura

```
.github/workflows/deploy.yml   Deploy no GitHub Pages
assets/images/                 Imagens originais
public/images/                 Imagens otimizadas (geradas, não editar)
screenshots/                   Capturas de tela de referência
scripts/optimize-images.mjs    Geração das imagens
src/app/                       Layout, página, estilos e SEO
src/components/                Componentes e seções da página
src/content/site.ts            Textos, contatos e links
```

## Como editar

- **Textos, telefone, endereço e links:** `src/content/site.ts`. Os textos foram validados pelos clientes; não altere sem confirmação.
- **Título e descrição para buscadores:** `src/app/layout.tsx`.
- **Fotos e logo:** troque o original em `assets/images`, mantendo o nome do arquivo, rode `npm run images` e versione o resultado.

## Deploy

Todo push na `main` publica o site pelo workflow **Deploy GitHub Pages**. Também é possível executá-lo manualmente na aba **Actions**.

O domínio é configurado em **Settings → Pages**. O workflow define a variável `BASE_PATH` automaticamente: vazia com domínio próprio, ou `/docperito` no endereço `github.io`.

## Segurança

O repositório é público e tudo o que entra no site fica visível no navegador. Nunca coloque chaves, senhas ou tokens no código nem em variáveis `NEXT_PUBLIC_`. Arquivos `.env*` são ignorados pelo Git.
