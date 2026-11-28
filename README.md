# Mapa de estudos — Desenvolvimento Web

Guia visual de HTML, CSS, Git, GitHub, JavaScript, TypeScript, Node.js e React. Cada item abre uma explicação e um exemplo curto.

[Abrir mapa](https://asapx380.github.io/mapa-estudos-web-9f4c2a/)

## Funcionalidades

- Busca por conceito, tecnologia e descrição, com normalização de acentos.
- Filtros por tecnologia e assunto.
- Painel de detalhes com exemplos de código.
- Impressão pelo navegador, incluindo exportação para PDF.

## Executar localmente

Abra `index.html` no navegador ou, com Python instalado, execute:

```bash
python -m http.server 8080
```

Abra `http://localhost:8080/`. O projeto usa HTML, CSS e JavaScript e não precisa de instalação de dependências, backend ou build.

## Validação

Com Node.js 22 ou superior:

```bash
node scripts/check-static.mjs index.html
```

O comando confere referências locais do HTML e a sintaxe do JavaScript. A mesma rotina roda no GitHub Actions. Para validar a interface, confira busca, filtros, estado sem resultados, abertura do painel, fechamento com Escape e impressão.

## Estrutura

```text
index.html    Estrutura da página e painel de detalhes
styles.css    Layout, filtros e impressão
script.js     Conteúdo, busca e interações
```

O conteúdo é um material de consulta; os exemplos são curtos e devem ser adaptados ao contexto de cada aplicação.
