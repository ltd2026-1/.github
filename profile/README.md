<div align="center">

<img src="https://avatars.githubusercontent.com/u/270771271?v=4&s=208" alt="LTD 2026/1" width="104" />

# LTD 2026/1

**A turma 2026/1 do Laboratório de Transformação Digital da Estácio Florianópolis.** Planos de negócio com IA, um hub para acompanhar os alunos no desktop, no celular e no VS Code, agentes de IA trabalhando sozinhos nas tarefas do GitHub e ferramentas de SEO e segurança com o Claude.

[![Produto](https://img.shields.io/badge/Produto-bizanalyticsai.com.br-0F766E?style=for-the-badge)](https://bizanalyticsai.com.br)
[![LTD](https://img.shields.io/badge/LTD-ltdestacio.com.br-0B3D91?style=for-the-badge)](https://www.ltdestacio.com.br)
[![Turma](https://img.shields.io/badge/Turma-2026%2F1-F2A900?style=for-the-badge&labelColor=0B3D91)](#a-turma)
[![IA](https://img.shields.io/badge/IA-Claude_%C2%B7_agentes-D97757?style=for-the-badge)](#agentes-de-ia)

[A turma](#a-turma) · [Em números](#em-números) · [Produtos](#produtos) · [Arquitetura](#arquitetura) · [Stack](#stack) · [Repositórios](#repositórios) · [Como trabalhamos](#como-trabalhamos)

</div>

---

### A turma

A turma 2026/1 continua o trabalho do [LTD Estácio](https://github.com/ltd-estacio) com uma meta mais ambiciosa:
entregar produtos inteiros, com site, app, documentação e catálogo, e não só protótipos. O produto principal é o
**BizAnalyticsAI**, que gera e valida planos de negócio com inteligência artificial e está no ar em
[bizanalyticsai.com.br](https://bizanalyticsai.com.br).

### Em números

| | |
|---|---|
| **18** repositórios da turma | **1** produto principal no ar: BizAnalyticsAI |
| **35+** agentes de IA na plataforma de agentes | **3** formas de usar o LTD Hub: desktop, celular e VS Code |
| **2** ferramentas com o Claude: SEO e cibersegurança | **1** biblioteca Python com CLI para análise de negócio |

### Produtos

| Produto | O que faz | Onde roda |
|---|---|---|
| **BizAnalyticsAI** | gera planos de negócio orientados a dados, valida ideias e projeta cenários com IA | web em [bizanalyticsai.com.br](https://bizanalyticsai.com.br), desktop (BusinessPlans) e biblioteca Python |
| **LTD Hub** | acompanha alunos, projetos e repositórios do laboratório com painéis | Electron (Windows, macOS, Linux e Arch), Expo (Android e iOS) e extensão do VS Code |
| **LTD Soft Hub** | loja de aplicativos do laboratório para distribuir os APKs e instaladores | web |
| **Agentes de IA** | agentes autônomos que pegam tarefas do GitHub Projects e trabalham nelas | web, com painel |
| **NexaBrain Desktop** | ciclo do NexaBrain no desktop: autenticação, datasets e treinamento local | desktop |
| **SEO Analyzer AI** | lê a página, aponta problemas de SEO e performance e sugere correções com o Claude | web |
| **CyberGuard AI** | analisa código-fonte e aplicações em busca de vulnerabilidades com o Claude | web |
| **Envio de e-mail** | composição, listas e disparo em lote para as comunicações do laboratório | web |

### Arquitetura

```mermaid
flowchart LR
  subgraph SG4["Usuários"]
    W["Web<br/>bizanalyticsai.com.br"]
    D["LTD Hub Desktop<br/>Electron"]
    M["LTD Hub Mobile<br/>Expo"]
    X["Extensão do VS Code"]
  end
  subgraph Plataforma
    N["Next.js na Vercel"] --> S[("Supabase<br/>Postgres e login")]
    N --> AI["IA: Claude e outros modelos"]
    L["bizanalyticsai<br/>biblioteca Python + CLI"]
  end
  subgraph Agentes
    GP["GitHub Projects"] --> AG["35+ agentes autônomos"] --> GH["Pull requests"]
  end
  W --> N
  D --> N
  M --> N
  X --> GH
```

### Stack

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![Electron](https://img.shields.io/badge/Electron-47848F?style=flat-square&logo=electron&logoColor=white)
![Expo](https://img.shields.io/badge/Expo-000020?style=flat-square&logo=expo&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![VS Code API](https://img.shields.io/badge/VS_Code_API-007ACC?style=flat-square&logo=vscodium&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=anthropic&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

### Repositórios

#### BizAnalyticsAI

| Repositório | O que tem | Acesso |
|---|---|---|
| [ltd-Analise-de-Business-Plans](https://github.com/ltd2026-1/ltd-Analise-de-Business-Plans) | Fork do BizAnalyticsAI: SaaS que usa inteligência artificial para gerar planos de negócios orientados a dados, validar ideias, calcular viabilidade financeira e estimar a chance de sucesso. | privado · fork de [micro-saas-de-sucesso/ltd-Analise-de-Business-Plans](https://github.com/micro-saas-de-sucesso/ltd-Analise-de-Business-Plans) · [site](https://bizanalyticsai.com.br) |
| [BusinessPlans](https://github.com/ltd2026-1/BusinessPlans) | BusinessPlans AI: app desktop para elaborar planos de negócios com inteligência artificial, com diagnóstico de viabilidade, análises preditivas, geração de conteúdo estratégico, chat de consulta e exportação dos dados. | privado |
| [lib-python](https://github.com/ltd2026-1/lib-python) | Bizanalyticsai: biblioteca Python de análise de dados de negócio para uso local e em automações por CLI, com relatórios financeiros e de clientes em HTML, exemplos e testes. | privado |

#### LTD Hub e distribuição

| Repositório | O que tem | Acesso |
|---|---|---|
| [app-desktop](https://github.com/ltd2026-1/app-desktop) | LTD Hub Desktop: app Electron em React e TypeScript que centraliza o acompanhamento de alunos, dashboards executivos e rotinas administrativas do LTD, com builds para macOS, Windows e Linux (incluindo Arch). | privado |
| [app-mobile](https://github.com/ltd2026-1/app-mobile) | LTD Hub Mobile: app do ecossistema LTD em Expo 52 e React Native 0.76, com builds para Android (APK e AAB) e iOS (IPA) pelo EAS Build. | privado |
| [extension-vscode-for-developers](https://github.com/ltd2026-1/extension-vscode-for-developers) | LTD Hub: extensão oficial do VS Code para alunos do LTD, que gerencia projetos acadêmicos, acompanha os repositórios da organização ltd-estacio no GitHub e mostra gráficos de evolução sem sair do editor. | privado |
| [LTDSoftHub](https://github.com/ltd2026-1/LTDSoftHub) | Fork da LTD App Store: plataforma web full-stack para distribuir aplicativos Android e Desktop, com navegação, detalhes e download direto das releases do GitHub, backend e banco no Supabase. | privado · fork de [estevam5s/LTDSoftHub](https://github.com/estevam5s/LTDSoftHub) |
| [ltd-platform](https://github.com/ltd2026-1/ltd-platform) | Fork da plataforma do LTD (Laboratório de Transformação Digital) da Estácio Florianópolis, feita em parceria com as Prefeituras de São José e Florianópolis para modernizar a administração pública. | privado · fork de [estevam5s/ltd-platform](https://github.com/estevam5s/ltd-platform) · [site](https://www.ltdestacio.com.br) |

#### Agentes de IA

| Repositório | O que tem | Acesso |
|---|---|---|
| [agents](https://github.com/ltd2026-1/agents) | Fork da LTD AI Agents Platform: mais de 35 agentes de IA trabalhando de forma autônoma em tarefas sincronizadas pelo GitHub Projects, com dashboard em tempo real e escritório virtual em pixel art. | privado · fork de [estevam5s/agents](https://github.com/estevam5s/agents) |
| [office](https://github.com/ltd2026-1/office) | Fork da LTD AI Agents Platform (Office): agentes de IA trabalhando de forma autônoma em tarefas do GitHub Projects, com dashboard em tempo real, escritório virtual em pixel art e Docker. | privado · fork de [estevam5s/office](https://github.com/estevam5s/office) |
| [nexabrain-desktop](https://github.com/ltd2026-1/nexabrain-desktop) | NexaBrain Desktop: plataforma desktop para todo o ciclo do NexaBrain (autenticação, datasets, treinamento local, configuração de inferência e uso por chat), em Electron com Vite, TypeScript e Python. | privado |

#### Ferramentas com IA

| Repositório | O que tem | Acesso |
|---|---|---|
| [SEO](https://github.com/ltd2026-1/SEO) | SEO Analyzer AI: analisador full-stack de SEO e performance com IA (Claude), que lê a página com Cheerio, aponta problemas de metadados, conteúdo e velocidade e gera relatório com recomendações. Next.js e Tailwind CSS. | privado |
| [security](https://github.com/ltd2026-1/security) | CyberGuard AI: scanner de cibersegurança com IA (Claude) e integração com o Shannon, que analisa código-fonte, aponta vulnerabilidades e gera relatórios, em Next.js e Tailwind CSS. | privado |
| [ltd-envio-email](https://github.com/ltd2026-1/ltd-envio-email) | Sistema de envio de e-mails do LTD: composição de mensagens, listas de destinatários e disparo em lote com interface em Next.js, Tailwind CSS e shadcn/ui, publicado na Vercel. | privado |

#### Organização da turma

| Repositório | O que tem | Acesso |
|---|---|---|
| [doc](https://github.com/ltd2026-1/doc) | Documentação geral da turma LTD 2026/1: guias, padrões de trabalho, organização dos repositórios e instruções para os projetos do semestre. | público |
| [produtos](https://github.com/ltd2026-1/produtos) | Catálogo dos produtos do LTD 2026/1: apresentação, logotipo e documentação em PDF de cada solução desenvolvida pela turma. | público |
| [automacoes](https://github.com/ltd2026-1/automacoes) | Repositório reservado para as automações do LTD 2026/1: scripts e fluxos para tarefas repetitivas do laboratório, como integrações, relatórios e rotinas com GitHub. | privado |

### Como trabalhamos

- **Comece pelo [doc](https://github.com/ltd2026-1/doc)**: padrões de trabalho, organização dos repositórios e como
  pedir revisão.
- **Cada produto tem catálogo** em [produtos](https://github.com/ltd2026-1/produtos): apresentação, logotipo e PDF.
- **Branch e pull request** sempre, com descrição do que mudou e print da tela quando houver interface.
- **Segredos fora do Git**: chaves de API (Claude, Supabase) só em `.env` local e nas variáveis do host.
- **pt-BR** na interface, na documentação e nos commits.

### Contato

[bizanalyticsai.com.br](https://bizanalyticsai.com.br) · [LTD Estácio](https://github.com/ltd-estacio) · [estevamsouza.com.br](https://estevamsouza.com.br) · [GitHub @estevam5s](https://github.com/estevam5s) · [contato@estevamsouza.com.br](mailto:contato@estevamsouza.com.br)

<sub>© Estevam Souza · LTD 2026/1</sub>
