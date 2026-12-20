<div align="center">  <img src="https://raw.githubusercontent.com/FIAP-Time-3/.github/main/QuimiPortLogo.jpeg" alt="Logo QuimiPort" width="380" />

<h1>QuimiPort Team 🚀</h1> <p><strong>Grupo de Estudos e Desenvolvimento | PósTech – Full Stack Development (FIAP)</strong></p>

<p> <img src="https://img.shields.io/badge/PósTech-Full%20Stack%20Development-0A2540?style=for-the-badge" alt="PósTech" /> <img src="https://img.shields.io/badge/Projeto-QuimiPort-00C896?style=for-the-badge" alt="QuimiPort" /> <img src="https://img.shields.io/badge/Status-Em%20Evolução-00B4D8?style=for-the-badge" alt="Status" /> </p> </div>

---

## 👋 Sobre o Nosso Grupo

Esta organização no GitHub reúne os projetos, documentações e entregas desenvolvidos pelo nosso grupo durante os **Tech Challenges** (avaliações práticas integradoras) da **Pós-Graduação em Full Stack Development (PósTech)**.

Nosso objetivo é aplicar na prática os conhecimentos de cada fase do curso: modelagem de domínio e arquitetura de software, implementação de APIs REST, interfaces web, testes automatizados e práticas de DevOps.

---

## 🚢 Nosso Projeto Principal: QuimiPort

O **QuimiPort** é um sistema de **gestão de cargas químicas em ambiente portuário**, inspirado nas operações logísticas do **Porto de Santos**.

Ele controla produtos químicos e sua classificação de risco, o registro das cargas, a documentação obrigatória (FISPQ e nota fiscal), o responsável técnico de cada carga e o histórico de movimentações. O ciclo de vida da carga é uma **máquina de estados**: uma carga só avança para um status permitido pelas regras de negócio, e estados finais (`FINALIZADA` e `CANCELADA`) não aceitam novas alterações.

### 📈 Evolução do Projeto por Fases

| Fase | Foco Principal | Entregas | Repositório |
| :--- | :--- | :--- | :--- |
| **Fase 1** | **Domínio e Arquitetura** | Modelagem com **Domain-Driven Design (DDD)**, linguagem ubíqua, regras de negócio, casos de uso, diagramas, arquitetura proposta, planejamento de qualidade e uso de **JavaScript avançado e TypeScript**. |  |
| **Fase 2** | **Back-end, Persistência e DevOps** | API REST em **NestJS 12** com **TypeScript 6**, banco **PostgreSQL 18** com **Prisma 7**, autenticação com **JWT**, perfis de usuário, documentação com **Swagger**, testes com **Vitest** e **Supertest**, containerização com **Docker Compose** e CI com **GitHub Actions**. | [Tech-Challenge-QuimiPort](https://github.com/FIAP-Time-3/Tech-Challenge-QuimiPort) |
| **Fase 3** | **Front-end e Integração** | Interface web em **Next.js 16** (App Router) com **React 19** e **TypeScript**, estilizada com **Tailwind CSS 4** e **shadcn/ui**, consumindo a API, com login, primeiro acesso e rotas protegidas. | [Tech-Challenge-QuimiPort-Front](https://github.com/FIAP-Time-3/Tech-Challenge-QuimiPort-Front) |

---

## 🛠️ Tecnologias que Utilizamos

| Área | Tecnologias |
| :--- | :--- |
| **Linguagens** | TypeScript 6, JavaScript (ES6+), Node.js 24 |
| **Back-end** | NestJS 12 (sobre Express 5), API REST, `class-validator`, `class-transformer`, `@nestjs/jwt`, `bcrypt`, `@nestjs/config` |
| **Front-end** | Next.js 16 (App Router), React 19, Tailwind CSS 4, shadcn/ui, Radix UI, axios, lucide-react |
| **Banco de Dados** | PostgreSQL 18, Prisma 7 (com `@prisma/adapter-pg`) e migrations versionadas |
| **Documentação da API** | Swagger / OpenAPI (`@nestjs/swagger`) |
| **Qualidade e Testes** | Vitest 4 (com coverage V8), Supertest, ESLint 10, Prettier, Husky |
| **Infraestrutura e Automação** | Docker, Docker Compose, GitHub Actions |
| **Modelagem e Documentação** | Markdown, Mermaid, Draw.io |

---

## 🗂️ Repositórios

| Repositório | Descrição | Stack principal |
| :--- | :--- | :--- |
| [QuimiPort](https://github.com/TechChallengeFiap/QuimiPort) | Documentação da Fase 1: domínio, DDD, casos de uso, diagramas e arquitetura | Markdown, Mermaid, Draw.io |
| [Tech-Challenge-QuimiPort](https://github.com/FIAP-Time-3/Tech-Challenge-QuimiPort) | Back-end da Fase 2: API REST, banco de dados, testes, Docker e CI | NestJS, TypeScript, Prisma, PostgreSQL |
| [Tech-Challenge-QuimiPort-Front](https://github.com/FIAP-Time-3/Tech-Challenge-QuimiPort-Front) | Front-end da Fase 3: aplicação web integrada à API | Next.js, React, TypeScript, Tailwind CSS |

---

## 👥 Integrantes do Grupo

| Nome | GitHub |
| :--- | :--- |
| Adriel Ribeiro | [@AdrielSsRb](https://github.com/AdrielSsRb) |
| Bruno de Almeida Dias | [@brunodias200](https://github.com/brunodias200) |
| Nasser Ferreira Tarraf | [@nassergude](https://github.com/nassergude) |
| Ygor Takashi Nishi | [@TakashiNishii](https://github.com/TakashiNishii) |

---

<div align="center"> <sub>Desenvolvido com ☕ e código pelo time <strong>QuimiPort</strong> durante a PósTech Full Stack Development.</sub> </div>
