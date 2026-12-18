# Panel Admin

Panel Admin é uma aplicação web de gerenciamento administrativo que permite visualizar e administrar informações relacionadas a usuários, produtos e configurações da aplicação.

O projeto foi desenvolvido com React, TypeScript e Redux Toolkit, com foco em organização, reutilização de componentes, gerenciamento de estado, responsividade e qualidade de código.

[![Dashboard do Panel Admin](docs/images/previews/dashboard.png)](docs/images/full/dashboard.png)
<sub>Clique na imagem para visualizar a captura de tela completa.</sub>

## Índice

- [Demonstração](#demonstração)
- [Funcionalidades](#funcionalidades)
- [Tecnologias utilizadas](#tecnologias-utilizadas)
- [Pré-requisitos](#pré-requisitos)
- [Instalação e execução](#instalação-e-execução)
- [Scripts disponíveis](#scripts-disponíveis)
- [Estrutura de pastas](#estrutura-de-pastas)
- [Arquitetura e organização](#arquitetura-e-organização)
- [Testes](#testes)
- [Deploy](#deploy)
- [Observações importantes](#observações-importantes)
- [Licença](#licença)

---

## Demonstração

Acesse a aplicação:

[Panel Admin — Aplicação em produção](https://panel-admin-app.vercel.app)

> A aplicação utiliza MSW para simular as requisições à API.
> Os dados e operações possuem finalidade demonstrativa e
> não são persistidos em um backend ou banco de dados real.

### Dashboard

[![Dashboard do Panel Admin](docs/images/previews/dashboard.png)](docs/images/full/dashboard.png)
<sub>Clique na imagem para visualizar a captura de tela completa.</sub>

<details>
<summary><strong>Visualizar demonstração dos indicadores e gráficos</strong></summary>

**Indicadores e gráficos:** visualização dos indicadores do dashboard e interação com os gráficos.

![Indicadores e gráficos](docs/gifs/dashboard/indicators-charts.gif)

</details>

### Gerenciamento de usuários

[![Gerenciamento de usuários do Panel Admin](docs/images/previews/users.png)](docs/images/full/users.png)
<sub>Clique na imagem para visualizar a captura de tela completa.</sub>

<details>
<summary><strong>Visualizar demonstrações do gerenciamento de usuários</strong></summary>

**Listagem de usuários:** visualização dos usuários cadastrados e navegação entre as páginas.

![Listagem de usuários](docs/gifs/users/user-list.gif)

**Busca de usuários:** localização de usuários por meio da funcionalidade de busca.

![Busca de usuários](docs/gifs/users/user-search.gif)

**Criação de usuário:** preenchimento e envio do formulário para cadastrar um novo usuário.

![Criação de usuário](docs/gifs/users/user-create.gif)

**Edição de usuário:** alteração das informações de um usuário existente.

![Edição de usuário](docs/gifs/users/user-edit.gif)

**Exclusão de usuário:** remoção de um usuário da listagem.

![Exclusão de usuário](docs/gifs/users/user-delete.gif)

</details>

### Gerenciamento de produtos

[![Gerenciamento de produtos do Panel Admin](docs/images/previews/products.png)](docs/images/full/products.png)
<sub>Clique na imagem para visualizar a captura de tela completa.</sub>

<details>
<summary><strong>Visualizar demonstrações do gerenciamento de produtos</strong></summary>

**Listagem de produtos:** visualização dos produtos cadastrados.

![Listagem de produtos](docs/gifs/products/product-list.gif)

**Busca de produtos:** localização de produtos por meio da funcionalidade de busca.

![Busca de produtos](docs/gifs/products/product-search.gif)

**Criação de produto:** preenchimento do formulário para cadastrar um novo produto.

![Criação de produto](docs/gifs/products/product-create.gif)

**Edição de produto:** alteração das informações de um produto existente.

![Edição de produto](docs/gifs/products/product-edit.gif)

**Exclusão de produto:** remoção de um produto da listagem.

![Exclusão de produto](docs/gifs/products/product-delete.gif)

</details>

### Perfil do usuário

[![Perfil do usuário no Panel Admin](docs/images/previews/profile.png)](docs/images/full/profile.png)
<sub>Clique na imagem para visualizar a captura de tela completa.</sub>

<details>
<summary><strong>Visualizar demonstração do perfil do usuário</strong></summary>

**Visualização do perfil:** apresentação das informações detalhadas de um usuário selecionado.

![Perfil do usuário](docs/gifs/users/user-profile.gif)

</details>

### Configurações

[![Configurações do Panel Admin](docs/images/previews/settings.png)](docs/images/full/settings.png)
<sub>Clique na imagem para visualizar a captura de tela completa.</sub>

<details>
<summary><strong>Visualizar demonstrações das configurações</strong></summary>

**Perfil e preferências:** edição das informações pessoais e configuração das preferências da aplicação.

![Perfil e preferências](docs/gifs/settings/profile-preferences.gif)

**Segurança:** gerenciamento das configurações relacionadas à senha e à segurança da conta.

![Segurança](docs/gifs/settings/security.gif)

**Notificações e e-mail:** gerenciamento das preferências de notificações e configurações de e-mail.

![Notificações e e-mail](docs/gifs/settings/notifications-email.gif)

**Contas e dispositivos:** visualização e gerenciamento das contas conectadas e dos dispositivos utilizados.

![Contas e dispositivos](docs/gifs/settings/accounts-devices.gif)

</details>

### Responsividade

[![Dashboard do Panel Admin em tablet e mobile](docs/images/previews/dashboard-responsive.png)](docs/images/full/dashboard-responsive.png)
<sub>Clique na imagem para visualizar a captura de tela completa.</sub>

### Autenticação

#### Sign In

[![Tela de login do Panel Admin](docs/images/previews/sign-in.png)](docs/images/full/sign-in.png)
<sub>Clique na imagem para visualizar a captura de tela completa.</sub>

#### Sign Up

[![Tela de cadastro do Panel Admin](docs/images/previews/sign-up.png)](docs/images/full/sign-up.png)
<sub>Clique na imagem para visualizar a captura de tela completa.</sub>

<details>
<summary><strong>Visualizar demonstrações de autenticação</strong></summary>

**Login e logout:** autenticação na aplicação e encerramento da sessão do usuário.

![Login e logout](docs/gifs/authentication/login-logout.gif)

**Cadastro:** preenchimento do formulário de cadastro e criação de uma nova conta.

![Cadastro](docs/gifs/authentication/sign-up.gif)

</details>

## Funcionalidades

### Dashboard

- Visualização de indicadores administrativos.
- Acompanhamento de informações sobre vendas e visitantes.
- Exibição de gráficos e estatísticas.
- Visualização de sessões por país.

### Autenticação

- Cadastro de usuários.
- Login e logout.
- Controle de acesso às rotas protegidas.
- Recuperação da sessão.
- Persistência da sessão durante a navegação.

### Usuários

- Listagem de usuários.
- Pesquisa, filtragem e paginação.
- Seleção individual e múltipla de registros.
- Criação e edição de usuários.
- Exclusão individual e em massa.

### Produtos

- Listagem de produtos.
- Pesquisa, filtragem e paginação.
- Seleção individual e múltipla de registros.
- Criação e edição de produtos.
- Exclusão individual e em massa.
- Upload e pré-visualização de imagens.

### Perfil

- Visualização das informações do usuário.
- Gerenciamento das informações do perfil.

### Configurações

- Atualização do avatar.
- Gerenciamento das informações gerais.
- Personalização das preferências da aplicação.
- Gerenciamento de senha.
- Configuração de notificações.
- Configuração de preferências de e-mail.
- Gerenciamento de contas sociais.
- Gerenciamento de contas conectadas.
- Gerenciamento de dispositivos recentes.

## Tecnologias utilizadas

### Tecnologias principais

| Categoria                    | Tecnologia                |
| ---------------------------- | ------------------------- |
| Biblioteca de interface      | React                     |
| Linguagem                    | TypeScript                |
| Build tool                   | Vite                      |
| Roteamento                   | React Router              |
| Gerenciamento de estado      | Redux Toolkit             |
| Requisições HTTP             | Axios                     |
| Estilização                  | Sass / SCSS Modules       |
| Gráficos                     | Recharts                  |
| Simulação de API             | Mock Service Worker (MSW) |
| Gerenciamento de formulários | React Hook Form           |
| Validação de dados           | Zod                       |

### Ferramentas de desenvolvimento e testes

| Categoria                 | Tecnologia            |
| ------------------------- | --------------------- |
| Testes                    | Vitest                |
| Testes de componentes     | React Testing Library |
| Testes end-to-end         | Playwright            |
| Qualidade de código       | ESLint                |
| Formatação                | Prettier              |
| Controle de versão        | Git                   |
| Hospedagem do repositório | GitHub                |
| Gerenciador de pacotes    | npm                   |

## Pré-requisitos

Antes de começar, certifique-se de possuir as seguintes ferramentas instaladas:

- [Node.js](https://nodejs.org/) (versão 24 ou superior).
- [npm](https://www.npmjs.com/).
- [Git](https://git-scm.com/).

## Instalação e execução

### Clonar o repositório

```bash
git clone https://github.com/GabrielVeroneze/panel-admin.git
```

### Acessar a pasta do projeto

```bash
cd panel-admin
```

### Instalar as dependências

```bash
npm ci
```

### Variáveis de ambiente

O projeto utiliza variáveis de ambiente para configurar a URL base das requisições HTTP e controlar a inicialização do Mock Service Worker (MSW).

| Variável            | Descrição                               | Valor utilizado                                                        |
| ------------------- | --------------------------------------- | ---------------------------------------------------------------------- |
| `VITE_API_BASE_URL` | Define a URL base das requisições HTTP. | `/api`                                                                 |
| `VITE_ENABLE_MSW`   | Controla a inicialização do MSW.        | Habilitado por padrão em desenvolvimento e explicitamente em produção. |

**Configuração de produção**

O arquivo `.env.production` habilita o MSW na versão de produção:

```env
VITE_ENABLE_MSW=true
```

**Configuração da API**

A URL base da API é definida por meio da variável `VITE_API_BASE_URL`:

```env
VITE_API_BASE_URL=/api
```

**Ambiente de desenvolvimento**

Durante o desenvolvimento, o MSW é habilitado por padrão. Para desativá-lo, defina a seguinte variável:

```env
VITE_ENABLE_MSW=false
```

### Executar a aplicação

```bash
npm run dev
```

A aplicação estará disponível em:

```text
http://localhost:5173
```

## Scripts disponíveis

### Desenvolvimento e build

| Comando           | Descrição                                                                 |
| ----------------- | ------------------------------------------------------------------------- |
| `npm run dev`     | Inicia o servidor de desenvolvimento.                                     |
| `npm run build`   | Executa a verificação de tipos com TypeScript e gera o build de produção. |
| `npm run preview` | Executa uma prévia local do build de produção.                            |

### Qualidade e formatação

| Comando                | Descrição                             |
| ---------------------- | ------------------------------------- |
| `npm run lint`         | Executa a análise estática do código. |
| `npm run format`       | Formata os arquivos do projeto.       |
| `npm run format:check` | Verifica a formatação dos arquivos.   |

### Testes automatizados

| Comando                 | Descrição                                                |
| ----------------------- | -------------------------------------------------------- |
| `npm run test`          | Executa os testes com Vitest em modo de desenvolvimento. |
| `npm run test:run`      | Executa os testes sem modo de observação contínua.       |
| `npm run test:ui`       | Abre a interface do Vitest.                              |
| `npm run test:coverage` | Executa os testes e gera o relatório de cobertura.       |

### Testes end-to-end

| Comando                   | Descrição                                    |
| ------------------------- | -------------------------------------------- |
| `npm run test:e2e`        | Executa os testes end-to-end com Playwright. |
| `npm run test:e2e:ui`     | Abre a interface do Playwright.              |
| `npm run test:e2e:headed` | Executa os testes com o navegador visível.   |
| `npm run test:e2e:report` | Abre o relatório dos testes end-to-end.      |

## Estrutura de pastas

A aplicação utiliza uma organização baseada em funcionalidades, mantendo os arquivos relacionados a cada domínio agrupados em seus respectivos diretórios.

```text
panel-admin/
├── docs/
│   └── images/
├── e2e/
├── public/
├── src/
│   ├── app/
│   ├── assets/
│   ├── features/
│   │   ├── auth/
│   │   ├── dashboard/
│   │   ├── products/
│   │   ├── profile/
│   │   ├── settings/
│   │   └── users/
│   ├── mocks/
│   ├── routes/
│   ├── services/
│   ├── shared/
│   ├── store/
│   ├── styles/
│   └── tests/
├── index.html
├── package.json
├── package-lock.json
├── vite.config.ts
├── vitest.config.ts
├── playwright.config.ts
├── vercel.json
├── LICENSE
└── README.md
```

### Descrição dos diretórios

- `public/`: arquivos estáticos públicos, incluindo o favicon e o Service Worker do MSW.
- `e2e/`: testes end-to-end executados com Playwright.
- `docs/`: recursos utilizados na documentação do projeto.
- `src/app/`: inicialização e configuração da aplicação.
- `src/features/`: funcionalidades organizadas por domínio.
- `src/shared/`: componentes, hooks, tipos e utilitários compartilhados entre funcionalidades.
- `src/store/`: configuração e gerenciamento do estado global com Redux Toolkit.
- `src/styles/`: tokens, variáveis e estilos globais.
- `src/tests/`: configurações e recursos compartilhados de testes.
- `src/mocks/`: configuração e handlers utilizados na simulação da API.

## Arquitetura e organização

O projeto utiliza uma organização baseada em funcionalidades (_Feature-Based Architecture_), mantendo os arquivos relacionados a cada domínio agrupados em seus respectivos módulos.

Essa abordagem facilita a separação de responsabilidades,
a reutilização de recursos compartilhados e a manutenção do código.

A aplicação separa as responsabilidades entre:

- **App:** inicialização e configuração da aplicação.
- **Features:** funcionalidades e seus respectivos recursos.
- **Shared:** componentes, hooks, serviços e utilitários compartilhados.
- **Store:** configuração e gerenciamento do estado global.
- **Styles:** estilos globais e recursos do sistema de design.

Para conhecer mais detalhes sobre a arquitetura e as decisões
tomadas durante o desenvolvimento, consulte
[Documentação da arquitetura](docs/architecture.md).

## Testes

O projeto possui testes automatizados para verificar o comportamento dos componentes, a integração entre funcionalidades e os principais fluxos da aplicação.

### Testes de componentes e integração

Executados com Vitest e React Testing Library, verificam o comportamento dos componentes e a integração entre diferentes partes da aplicação.

### Testes end-to-end

Executados com Playwright, validam os principais fluxos da aplicação em um navegador real.

### Cobertura de testes

O projeto conta com mais de 2.000 testes automatizados de componentes e integração e mais de 60 testes end-to-end, contribuindo para a confiabilidade e manutenção da aplicação.

## Deploy

A aplicação está hospedada na Vercel e utiliza integração com o GitHub para automatizar os deployments.

A versão publicada pode ser acessada em:

[https://panel-admin-app.vercel.app](https://panel-admin-app.vercel.app)

### Configuração de produção

- **Plataforma:** Vercel.
- **Build:** Vite.
- **Comando de build:** `npm run build`.
- **Diretório de saída:** `dist/`.
- **Roteamento:** fallback para `index.html`, configurado no arquivo `vercel.json`.
- **API simulada:** MSW habilitado em produção.

## Observações importantes

- A aplicação utiliza Mock Service Worker (MSW) para simular as respostas da API.
- Não existe integração com um backend ou banco de dados real.
- Os dados utilizados na demonstração são simulados.
- As operações de cadastro, edição e exclusão representam fluxos demonstrativos da interface.
- A autenticação é simulada e não deve ser utilizada para proteger informações reais.
- As alterações realizadas na aplicação não representam persistência em um banco de dados real.

## Licença

Este projeto está licenciado sob a licença MIT.

Consulte o arquivo [LICENSE](LICENSE) para obter mais informações.
