# Felipe Borgaco

**Desenvolvedor full-stack pleno** · TypeScript, React, Node.js · Imperatriz, MA

[Portfólio](https://felipeborgaco.pages.dev/) · [Currículo](https://felipeborgaco.pages.dev/curriculo-felipe-borgaco.pdf) · [LinkedIn](https://linkedin.com/in/felipeborgaco) · felipeborgaco@proton.me

Recebo um problema de negócio e entrego o sistema rodando: converso com quem usa, fecho o escopo, decido a arquitetura, escrevo com testes e coloco em produção. Trabalho assim desde 2024.

## No trabalho

Na **Voz Educa**, desde setembro de 2024. O código é privado, então fica o resumo:

- **CRM de cobrança.** Lidero a reescrita de Vue 2 para React 19: 64 rotas, mais de 1.400 testes escritos com TDD (Vitest e MSW), login por Keycloak (OIDC com PKCE) e micro front-ends com deploy independente na Cloudflare Workers.
- **Portal de negociação.** Autoatendimento em Next.js para o devedor consultar e negociar dívidas, com PIX, boleto e cartão pela Iugu. Conduzi do levantamento de requisitos ao deploy, e está em produção.
- **CRM comercial.** Fork do Chatwoot (Rails, Vue 3, Sidekiq) que iniciei e reestruturei em monorepo. Entreguei funil de conversão por coorte, quadros kanban e captura de leads por webhook.

## Projetos próprios

Aqui a decisão é toda minha, do escopo ao release.

### [Dia](https://github.com/felipebrgs1/Dia)

Central de produtividade nativa para Linux: notas em markdown compatíveis com o Obsidian, tarefas em kanban, calendário semanal e agenda do Google, Outlook e iCloud via iCal. Os dados ficam nos arquivos `.md` do próprio usuário, sem formato proprietário. Distribuo com instalador de uma linha e releases automatizados em AppImage, `.deb` e `.rpm`.

### [nodebuilder](https://github.com/felipebrgs1/nodebuilderjs)

Framework de UI nativa para Linux que criei para construir o Dia, publicado no npm como [`@nodebuilderjs/core`](https://www.npmjs.com/package/@nodebuilderjs/core). Os apps são escritos em TypeScript e TSX, sem DOM, Electron ou GTK/Qt: a reatividade estilo SolidJS e o layout flexbox foram escritos do zero sobre um núcleo em C (N-API, Wayland/X11, OpenGL ES, FreeType e HarfBuzz). No [benchmark do repositório](https://github.com/felipebrgs1/nodebuilderjs#readme) contra Electron, Tauri, Flutter e egui, tem o menor uso de memória em repouso: 81 MB, contra 310 MB do Electron. Cerca de 740 testes.

### [bot-discord](https://github.com/felipebrgs1/bot-discord)

Agente de IA para Discord, com sessão por canal, memória de longo prazo e ferramentas próprias: busca na web, leitura de páginas e download de mídia. Arquitetura hexagonal com TDD, e um painel em React na Cloudflare Workers para chat, logs, métricas e configuração.

### Outros

| Projeto | O que é | Feito com |
| --- | --- | --- |
| [sentry-like](https://github.com/felipebrgs1/sentry-like) | Error tracking compatível com os SDKs do Sentry, em um único container que roda numa VPS de 512 MB | Bun, Elysia, SQLite, React 19 |
| [meu-gpt](https://github.com/felipebrgs1/meu-gpt) | Chat pessoal com RAG, hospedado na conta Cloudflare de quem usa | Hono, Workers, D1, Vectorize, R2 |
| [openPc](https://github.com/felipebrgs1/openPc) | Agregador de preços de hardware com montador de PC e engine de compatibilidade entre peças | Angular, Hono, Postgres, Python |
| [calisto](https://github.com/felipebrgs1/ruby-rust) | Runtime estilo Bun para Ruby: binário único que inicia cada comando por fork de uma VM já aquecida | Rust, CRuby |
| [pdf-translate](https://github.com/felipebrgs1/pdf-translate) | Leitor de PDF para Linux com tradução na seleção, anotações e estatísticas de leitura | Flutter, Cloudflare R2 |
| [mystack](https://github.com/felipebrgs1/mystack) | Template full-stack em que web, mobile e desktop usam o mesmo client de API | Hono, oRPC, React, Expo, Tauri |

Os demais repositórios são [estudos de fundamentos](https://github.com/search?q=user%3Afelipebrgs1+topic%3Astudy&type=repositories): protocolos de rede, compiladores, mensageria.

## Stack

- **Todo dia:** TypeScript, React, Next.js, Vue, Node.js e Bun, PostgreSQL, Cloudflare Workers, Docker, GitHub Actions
- **Também já entreguei com:** Ruby on Rails, Laravel, Sidekiq, Redis, Keycloak, pagamentos pela Iugu
- **Testes:** Vitest, Testing Library, MSW, Playwright, RSpec
- **Quando o problema pede:** C com N-API, Rust, Go
