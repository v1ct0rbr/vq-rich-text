# @v1ct0rbr/vq-rich-text

Editor rich text baseado em `contentEditable`, com lógica própria para:

- formatação de texto e alinhamento;
- imagens com redimensionamento pelos cantos e por diálogo;
- vídeos embarcados do YouTube e Vimeo;
- tabelas com cabeçalho, bordas personalizáveis, cores de células e alinhamentos.

## Instalação

```bash
npm install @v1ct0rbr/vq-rich-text
```

O pacote é público no [npm](https://www.npmjs.com/package/@v1ct0rbr/vq-rich-text) —
não precisa de token, `.npmrc` nem autenticação.

## Uso

```tsx
import { VqRichText } from "@v1ct0rbr/vq-rich-text"
import "@v1ct0rbr/vq-rich-text/styles.css"

<VqRichText value={html} onChange={setHtml} />
```

## Publicação

```bash
npm login            # conta dona do escopo @v1ct0rbr
npm version patch    # ou minor/major
npm publish          # publishConfig.access=public
```

O script `prepublishOnly` gera o `dist` automaticamente antes do publish.
O CI (`.github/workflows/publish.yml`) publica ao empurrar uma tag `v*`; para
isso configure o secret `NPM_TOKEN` (token de automação **Granular Access
Token** ou classic com permissão de publish) no repositório.

## Playground

Para testar o componente localmente sem importá-lo em outro projeto:

```bash
npm install
npm run dev
```

O playground abre em `http://localhost:5173` e consome o código-fonte em
`src/`, permitindo testar a toolbar, as ações de ref e visualizar o HTML gerado.

## Props

| Prop | Tipo | Descrição |
| --- | --- | --- |
| `value` | `string` | HTML atual do editor. |
| `onChange` | `(html: string) => void` | Disparado a cada alteração. |
| `disabled` | `boolean` | Desabilita o editor. |
| `className` | `string` | Classes adicionais do container. |
| `placeholder` | `string` | Texto exibido quando vazio. |

## Ref

O componente expõe `VqRichTextHandle` com os métodos:

- `inserirHtmlNoCursor(html: string)`
- `definirConteudo(html: string)`
- `inserirNoInicio(html: string)`
- `inserirNoFim(html: string)`
