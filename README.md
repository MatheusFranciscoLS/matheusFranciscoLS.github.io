# Matheus Francisco: Portfólio

**Desenvolvedor Full-Stack Júnior** (Java Backend e Full-Stack) em Limeira, SP. React, TypeScript, Node.js, Java, Spring Boot e PostgreSQL.

**[Abrir o portfólio](https://matheusfranciscols.github.io)** · [English](https://matheusfranciscols.github.io/en/) · [Currículo (PDF)](https://matheusfranciscols.github.io/assets/curriculo-pt.pdf) · [LinkedIn](https://www.linkedin.com/in/matheusfranciscols)

Este repositório é o código do site, que apresenta seis projetos.

## Projetos

| Projeto | O que é | Onde ver |
| :--- | :--- | :--- |
| **Vardão Central** | Sistema de gestão de uma revenda de máquinas, em uso diário: balcão, comercial, financeiro e estoque. Idealizado e conduzido por mim, por iniciativa própria e em paralelo ao cargo de Vendedor, com implementação por agentes de IA sob a minha especificação e aprovação. Código privado. | [Estudo de caso](https://matheusfranciscols.github.io/estudo-de-caso-vardao-central/) |
| **Pelo & Ponto** | Agenda e fila de atendimento para estúdios de banho e tosa, em Java 21, Spring Boot e React. | [Demonstração](https://peloeponto.vercel.app) · [Código](https://github.com/MatheusFranciscoLS/peloeponto) |
| **BusinessFlow** | SaaS multiempresa para escritórios de contabilidade. | [Demonstração](https://flowbusiness.vercel.app) · [Código](https://github.com/MatheusFranciscoLS/BusinessFlow) |
| **Plataforma IoT Industrial** | Telemetria em tempo real com sensores simulados. | [Demonstração](https://plataforma-iot-industrial.vercel.app) · [Código](https://github.com/MatheusFranciscoLS/plataforma-iot-industrial) · [Estudo de caso](https://matheusfranciscols.github.io/estudo-de-caso-plataforma-iot/) |
| **Site da Vardão Máquinas** | Site institucional da empresa onde trabalho, em Next.js. | [Site](https://vardaomaquinas.com.br) · [Estudo de caso](https://matheusfranciscols.github.io/estudo-de-caso-vardao-maquinas/) |
| **Economia Solidária** | TCC do SENAI, feito em equipe (minha parte: o front-end em React). | [Demonstração](https://economia-solidaria-frontend.vercel.app) · [Código](https://github.com/MatheusFranciscoLS/ProjetoFinal) |

O site tem conteúdo completo em português e inglês, tema claro e escuro, currículo em PDF e navegação acessível.

## Como é feito

React 19 e Vite, com CSS próprio e fontes locais (`@fontsource`). O build pré-renderiza as páginas em HTML (`scripts/prerender.mjs`), então o conteúdo já vem dentro do HTML em português (`/`) e em inglês (`/en/`). Os estudos de caso são páginas estáticas em `meu-portfolio/public/`. Não há analytics nem scripts de terceiros.

Os textos e os projetos ficam em `meu-portfolio/src/content.js`. Os currículos em PDF são gerados de `meu-portfolio/curriculos/*.html` e a imagem de compartilhamento de `meu-portfolio/og/`.

## Desenvolvimento local

```bash
cd meu-portfolio
npm install
npm run dev
```

Validação:

```bash
npm run lint
npm run build
```

Publicação no GitHub Pages:

```bash
npm run deploy
```
