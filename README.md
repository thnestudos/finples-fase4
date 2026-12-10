# Finple$ – Fase 4

Tela inicial (cadastro e login) do **Finple$**, uma fintech de controle financeiro pessoal, recriada a partir do protótipo do Figma com HTML, CSS e Tailwind CSS.

Projeto da Fase 4 do curso de Análise e Desenvolvimento de Sistemas da FIAP.

## Como visualizar

Abra o arquivo `index.html` no navegador. Não é preciso instalar nada nem estar conectado à internet: o CSS já está gerado em `css/style.css`.

## Funcionalidades

- Abas "Criar conta" e "Entrar" sem JavaScript (`input radio` + `peer-checked` do Tailwind)
- Validação nativa dos formulários (`required`, `type="email"`)
- Aviso de "Página em construção" ao enviar os formulários, com a pseudoclasse `:target`
- Layout responsivo: uma coluna no celular e no tablet, duas colunas a partir de 1024px
- Identidade visual (cores e fonte) centralizada no `@theme` do Tailwind

## Evolução em relação ao protótipo da Fase 2

Durante a construção desta fase, a tela passou por ajustes de melhoria em relação ao protótipo original:

- Inclusão do dourado na identidade visual (botões, ícones e destaques), em harmonia com a moeda do novo logo
- Cadastro e login reunidos em um único card, com abas "Criar conta | Entrar"
- Interface simplificada, com a retirada de botões que não eram essenciais nesta tela

## Tecnologias

- HTML5
- CSS3
- Tailwind CSS v4 (CLI)
- Git e GitHub, com GitHub Flow (branch → pull request → merge)

## Estrutura

```
finples-fase4/
├── css/
│   ├── input.css    ← entrada do Tailwind (cores e fonte no @theme)
│   └── style.css    ← CSS final gerado pelo Tailwind, usado pelo HTML
├── images/
│   ├── logo.svg
│   └── nome.svg
├── index.html
├── package.json
└── README.md
```

## Como editar os estilos

```
npm install
npm run dev
```

O `npm run dev` deixa o Tailwind gerando o `css/style.css` automaticamente a cada alteração. Para gerar a versão final uma única vez, use `npm run build`.

## Créditos

Ícones da biblioteca [Lucide](https://lucide.dev) (licença ISC).