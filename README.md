<div align="center">

# Tests Cypress App

**Suíte de testes end-to-end com Cypress, de interface e de API, contra o site de prática Automation Exercise.**

![Linguagem](https://img.shields.io/github/languages/top/Sena32/tests-cypress-app)
![CI](https://github.com/Sena32/tests-cypress-app/actions/workflows/ci.yml/badge.svg)
![Status](https://img.shields.io/badge/status-estudo-yellow)

[Reportar problema](https://github.com/Sena32/tests-cypress-app/issues)

</div>

## Sobre

Projeto de estudo e desafio de automação de testes, feito em dezembro de 2024. Os testes rodam contra o site público [automationexercise.com](https://automationexercise.com) e a API dele, usando Page Object e um comando customizado para criar contas.

## Funcionalidades

- Cadastro de usuário pela interface (`signup.spec.cy.js`)
- Busca de produto existente e inexistente (`product.spec.cy.js`)
- Busca e adição de produto ao carrinho (`addToCart.spec.cy.js`)
- Exclusão de usuário e busca vazia pela API (`backend.spec.cy.js`)
- Execução automática no GitHub Actions a cada push

## Stack

Cypress 13 · JavaScript · GitHub Actions

## Como rodar

Pré-requisito: Node.js e npm.

```bash
npm install
npx cypress open
```

O `npx cypress open` abre a interface do Cypress para escolher e acompanhar os testes.

## Testes

```bash
npm test
```

Roda todos os testes em modo headless (`cypress run`). Os testes dependem do site automationexercise.com estar no ar.

## Estrutura

```
cypress/
├── e2e/        # Especificações de teste (UI e API)
├── pages/      # Page Objects
├── fixtures/   # Dados de teste
└── support/    # Comandos customizados (createAccount)
```

## O que estudei aqui

- Testes end-to-end de interface e de API com Cypress
- Padrão Page Object e comandos customizados
- Fixtures para dados de teste
- Execução dos testes em CI com GitHub Actions

## Roadmap

- [x] Testes de cadastro, busca, carrinho e API
- [x] CI no GitHub Actions
- [ ] Atualizar o runner do CI para `ubuntu-latest` e as actions para as versões atuais (o `ubuntu-20.04` foi descontinuado)
- [ ] Validar o `responseCode` no corpo das respostas da API, não só o status 200
- [ ] Criar e apagar o próprio usuário no teste de exclusão
- [ ] Configurar `baseUrl`, remover `cy.wait` fixo e trocar seletores `:nth-child` por `data-qa`

---
<div align="center">

Feito por <a href="https://github.com/Sena32">Ailton Sena</a>

[![GitHub Badge](https://img.shields.io/badge/Ailton_Sena-000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Sena32/)
[![Linkedin Badge](https://img.shields.io/badge/Ailton_Sena-000?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ailtonsenap/)

</div>
