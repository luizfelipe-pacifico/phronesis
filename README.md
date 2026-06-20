# Phronesis

Disciplina. Técnica. Posicionamento. 

O "Phronesis" (termo grego que remete à sabedoria prática e à ação prudente) é um hub de produtividade pessoal. O objetivo principal do sistema é atuar como um centralizador organizado e eficiente do ecossistema Google, unindo gestão de tarefas, anotações e inteligência artificial em um ambiente unificado.

Este é um projeto público de código aberto, construído com foco em arquitetura semântica, modularidade e design minimalista de alta performance.

## Funcionalidades Principais

* **Autenticação Integrada:** Acesso rápido e centralizado utilizando o e-mail do Google.


* **Gestão de Notas:** Ambiente limpo e direto para a criação de notas pessoais.


* **To-Do List Estratégico:** Gerenciamento de tarefas do dia a dia com a definição de prazos e *deadlines* para garantir o cumprimento das ações.


* **Agente de IA e Automação:** Assistente virtual inteligente capaz de gerenciar a rotina, como criar compromissos e reservas no calendário com emissão de avisos.


* **Ecossistema Centralizado:** O sistema interliga e opera as funções do Google mesmo sem a necessidade de o usuário ter os aplicativos inteiros instalados.



## Stack Tecnológico

* **Front-end:** Interface de programação web construída em React (TypeScript/JavaScript) com componentes reutilizáveis e estruturados.


* **Estilização e Estrutura:** Utilização de HTML5 semântico e utilitários embutidos do Tailwind CSS para garantir um design responsivo e acessível.


* **Back-end, IA e RAG (Roadmap):** Planejamento de rotas de backend utilizando tecnologias robustas para IA (como Python com FastAPI) para orquestrar o agente inteligente, o sistema RAG e a autenticação OAuth.



## Design System e Identidade Visual

A interface do usuário foi projetada para comunicar profissionalismo, clareza e estabilidade, excluindo elementos decorativos sem função para não disputar atenção com o conteúdo. O visual segue uma estética técnica, organizada e minimalista.

* **Tipografia:** Fonte "Inter Bold" aplicada em títulos e destaques para uma aparência moderna e técnica, e "Source Sans Pro Regular" no corpo do texto para leitura confortável e elegante.


* **Cor Principal (25%):** Azul Petróleo (`#0F4C5C`) aplicado em áreas de destaque, representando inteligência, confiança e maturidade.


* **Cores Secundárias e Apoio (15%):** Preto Carvão (`#111111`) para forte contraste em títulos e ícones, e Cinza Grafite (`#2D2D2D`) para bordas e textos neutros.


* **Fundo e Espaçamento (60%):** Branco Gelo (`#F5F5F5`) dominante para garantir muito espaço vazio visual e legibilidade superior em um layout alinhado em grade.



---

**Status:** Em desenvolvimento ativo.

---

This project was created with [Better-T-Stack](https://github.com/AmanVarshney01/create-better-t-stack), a modern TypeScript stack that combines React, TanStack Router, Express, and more.

## Features

- **TypeScript** - For type safety and improved developer experience
- **TanStack Router** - File-based routing with full type safety
- **TailwindCSS** - Utility-first CSS for rapid UI development
- **Shared UI package** - shadcn/ui primitives live in `packages/ui`
- **Express** - Fast, unopinionated web framework
- **Node.js** - Runtime environment
- **Drizzle** - TypeScript-first ORM
- **PostgreSQL** - Database engine
- **Authentication** - Better-Auth
- **Turborepo** - Optimized monorepo build system

## Getting Started

First, install the dependencies:

```bash
pnpm install
```

## Database Setup

This project uses PostgreSQL with Drizzle ORM.

1. Make sure you have a PostgreSQL database set up.
2. Update your `apps/server/.env` file with your PostgreSQL connection details.

3. Apply the schema to your database:

```bash
pnpm run db:push
```

Then, run the development server:

```bash
pnpm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser to see the web application.
The API is running at [http://localhost:3000](http://localhost:3000).

## UI Customization

React web apps in this stack share shadcn/ui primitives through `packages/ui`.

- Change design tokens and global styles in `packages/ui/src/styles/globals.css`
- Update shared primitives in `packages/ui/src/components/*`
- Adjust shadcn aliases or style config in `packages/ui/components.json` and `apps/web/components.json`

### Add more shared components

Run this from the project root to add more primitives to the shared UI package:

```bash
npx shadcn@latest add accordion dialog popover sheet table -c packages/ui
```

Import shared components like this:

```tsx
import { Button } from "@phronesis/ui/components/button";
```

### Add app-specific blocks

If you want to add app-specific blocks instead of shared primitives, run the shadcn CLI from `apps/web`.

## Project Structure

```
phronesis/
├── apps/
│   ├── web/         # Frontend application (React + TanStack Router)
│   └── server/      # Backend API (Express)
├── packages/
│   ├── ui/          # Shared shadcn/ui components and styles
│   ├── auth/        # Authentication configuration & logic
│   └── db/          # Database schema & queries
```

## Available Scripts

- `pnpm run dev`: Start all applications in development mode
- `pnpm run build`: Build all applications
- `pnpm run dev:web`: Start only the web application
- `pnpm run dev:server`: Start only the server
- `pnpm run check-types`: Check TypeScript types across all apps
- `pnpm run db:push`: Push schema changes to database
- `pnpm run db:generate`: Generate database client/types
- `pnpm run db:migrate`: Run database migrations
- `pnpm run db:studio`: Open database studio UI
"# phronesis" 
