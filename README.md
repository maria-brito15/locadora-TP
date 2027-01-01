# Sistema de aluguel de automóveis

**Português** · [English](README.en.md)

Sistema web em que clientes pedem o aluguel de automóveis e agentes (empresas ou bancos) fazem a análise financeira e acompanham o pedido. Trabalho da disciplina de Desenvolvimento e Integração de Aplicações Web (DIAW), da PUC Minas. Foi desenvolvido em três sprints, da modelagem UML ao código. A versão final, sem RESTHeart, está em [locadora-tp2-diaw](https://github.com/maria-brito15/locadora-tp2-diaw).

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![React 18](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![Express](https://img.shields.io/badge/Express-000000?logo=express&logoColor=white)
![MongoDB 7](https://img.shields.io/badge/MongoDB-7-47A248?logo=mongodb&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![tests Playwright](https://img.shields.io/badge/tests-Playwright-2EAD33?logo=playwright&logoColor=white)

## Sumário

- [Funcionalidades](#funcionalidades)
- [Tecnologias](#tecnologias)
- [Como executar](#como-executar)
- [Estrutura do projeto](#estrutura-do-projeto)
- [Arquitetura](#arquitetura)
- [Regras de negócio](#regras-de-negócio)
- [Telas](#telas)
- [Testes](#testes)
- [Limitações](#limitações)

## Funcionalidades

- Login com dois perfis: cliente e agente (empresa ou banco)
- Cadastro de clientes, com até três vínculos de emprego
- Cadastro de automóveis e de agentes
- Pedidos de aluguel criados, editados e cancelados pelo cliente
- Avaliação financeira com justificativa
- Contrato de crédito opcional, concedido só por bancos

## Tecnologias

| Camada | Escolha |
|---|---|
| Interface | React 18, React Router 6 e Vite 5 |
| Back-end | Express 5 e TypeScript 5.6, em Node.js 20+ |
| Banco de dados | MongoDB 7, acessado pela API REST do RESTHeart |
| Autenticação | express-session e bcryptjs |
| Testes | Playwright |
| Infraestrutura | Docker Compose |

## Como executar

```bash
git clone https://github.com/maria-brito15/locadora-TP.git
cd locadora-TP
```

É preciso ter Node.js 20+ e Docker:

```bash
npm run install:all
docker compose up -d        # MongoDB e RESTHeart
npm run seed                # dados de demonstração
npm start                   # terminal 1: API em http://localhost:3000
npm run web                 # terminal 2: interface em http://localhost:5173
```

Para servir tudo na porta 3000, rode `npm run build` antes de `npm start`.

### Contas de demonstração

| Perfil | E-mail | Senha |
|---|---|---|
| Cliente | `cliente@demo.com` | `123456` |
| Agente (banco) | `banco@demo.com` | `123456` |
| Agente (empresa) | `empresa@demo.com` | `123456` |

Clientes podem se cadastrar sozinhos. Novos agentes são criados por um agente, na tela **Agentes**.

### Variáveis de ambiente

Todas são opcionais em desenvolvimento. A aplicação não lê o arquivo `.env` sozinha: exporte as variáveis no terminal.

| Variável | Descrição | Padrão |
|---|---|---|
| `PORT` | Porta da API | `3000` |
| `SESSION_SECRET` | Chave da sessão, obrigatória em produção | `dev-secret` |
| `RESTHEART_URL` | Endereço do RESTHeart | `http://localhost:8080` |
| `RESTHEART_DB` | Nome do banco | `locadora` |
| `RH_USER`, `RH_PASS` | Credenciais do RESTHeart, só para desenvolvimento | `admin`, `secret` |

## Estrutura do projeto

```
src/
├── server.ts        # inicialização do Express
├── controllers/     # rotas da API e regras de negócio
├── middleware.ts    # login e permissões por perfil
├── models.ts        # entidades e coleções
├── restheart.ts     # acesso ao RESTHeart
└── seed.ts          # dados de demonstração
frontend/src/        # interface em React
e2e/                 # testes com Playwright
docs/                # modelagem UML e imagens das telas
```

## Arquitetura

A aplicação segue o padrão MVC, com a interface em React separada da API em Express:

```
React → /api (Express, sessão e permissões) → controller → model → RESTHeart → MongoDB
```

```mermaid
classDiagram
  Usuario --> Cliente
  Usuario --> Agente
  Cliente "1" *-- "0..3" Emprego
  Cliente "1" -- "*" Pedido
  Pedido "*" -- "1" Automovel
  Pedido "*" -- "0..1" Agente : responsável
  Pedido "1" -- "0..*" Avaliacao
  Avaliacao "*" -- "1" Agente
  Pedido "1" -- "0..1" Contrato
  Contrato "*" -- "1" Agente : banco
  Automovel "*" -- "1" Cliente : proprietário (se cliente)
  Automovel "*" -- "1" Agente : proprietário (se empresa ou banco)
```

Os diagramas completos estão em [`docs/`](docs/README.md): [casos de uso](docs/casos-de-uso.md), [histórias de usuário](docs/historias-de-usuario.md), [classes](docs/diagrama-de-classes.md), [pacotes](docs/diagrama-de-pacotes.md) e [componentes](docs/diagrama-de-componentes.md).

## Regras de negócio

- O cliente só vê, edita e cancela os próprios pedidos.
- Só agentes avaliam pedidos, e a avaliação registra quem a fez.
- Um pedido cancelado não pode ser aprovado nem executado.
- Só agentes do tipo banco concedem contrato de crédito.
- Um proprietário não pode ser excluído enquanto tiver automóveis, nem um automóvel que tenha pedidos.

| Status | Significado |
|---|---|
| Em análise | Criado pelo cliente, aguarda avaliação |
| Aprovado | Aprovado pelo agente |
| Reprovado | Recusado na análise financeira |
| Cancelado | Cancelado pelo cliente, quando em análise ou aprovado |
| Contrato em execução | Aprovado e confirmado |

## Telas

**Login**

![Login](docs/img/login.png)

**Cadastro de cliente**

![Cadastro de cliente](docs/img/cadastro-cliente.png)

**Pedidos do cliente**

![Pedidos do cliente](docs/img/pedidos-cliente.png)

**Avaliação financeira**

![Avaliação financeira](docs/img/avaliacao-financeira.png)

## Testes

Os testes ponta a ponta usam o Playwright e cobrem 44 cenários, entre interface, API e permissões. Com o banco em execução (`docker compose up -d`):

```bash
npx playwright install chromium   # só na primeira vez
npm run test:e2e
npm run check                     # tipos
npm run lint                      # ESLint
```

## Limitações

- O contrato de crédito é criado na aprovação do pedido e não tem tela para edição.
- Não há verificação de conflito de datas entre pedidos do mesmo automóvel.
- O CPF é validado só pela quantidade de dígitos e por ser único. CNPJ, RG e placa não são validados.
- As listas não têm paginação, e as sessões ficam em memória.
- Não há token CSRF nem limite de tentativas de login.
- Não há testes unitários.

---

Desenvolvido por [Duda P. Brito](https://dudabrito.netlify.app/)
