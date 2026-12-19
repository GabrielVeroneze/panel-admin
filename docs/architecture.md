# Arquitetura do projeto

## 1. Visão geral

O Panel Admin utiliza uma organização baseada em funcionalidades (_Feature-Based Architecture_), na qual os arquivos relacionados a cada domínio da aplicação são agrupados em módulos próprios.

Essa abordagem permite manter as funcionalidades organizadas, separar responsabilidades e facilitar a manutenção e a evolução do código.

A arquitetura também utiliza uma camada de recursos compartilhados, responsável por disponibilizar componentes, hooks, serviços e utilitários reutilizáveis entre diferentes partes da aplicação.

As principais tecnologias utilizadas são:

- **React:** construção da interface por meio de componentes.
- **TypeScript:** tipagem estática e maior segurança durante o desenvolvimento.
- **Redux Toolkit:** gerenciamento do estado global.
- **React Router:** gerenciamento de rotas e navegação.
- **Axios:** comunicação com a API.
- **MSW (Mock Service Worker):** simulação das respostas da API.
- **Sass (SCSS):** organização e estilização dos componentes e páginas.

## 2. Organização de pastas

A estrutura principal do projeto está organizada em diretórios com responsabilidades específicas:

| Diretório   | Responsabilidade                                                                       |
| ----------- | -------------------------------------------------------------------------------------- |
| `app/`      | Inicialização e configuração da aplicação.                                             |
| `assets/`   | Recursos estáticos utilizados pela aplicação.                                          |
| `features/` | Organização das funcionalidades e seus respectivos recursos.                           |
| `mocks/`    | Configuração e handlers utilizados na simulação da API.                                |
| `routes/`   | Configuração das rotas e da navegação da aplicação.                                    |
| `services/` | Serviços utilizados pela aplicação, incluindo a configuração de comunicação com a API. |
| `shared/`   | Recursos reutilizáveis e compartilhados entre funcionalidades.                         |
| `store/`    | Configuração e gerenciamento do estado global.                                         |
| `styles/`   | Estilos globais e recursos do sistema de design.                                       |
| `tests/`    | Configurações e recursos utilizados nos testes.                                        |

### 2.1. App

Responsável pela inicialização e configuração geral da aplicação.

Concentra elementos que conectam as diferentes partes do sistema, como a configuração dos provedores, a inicialização de recursos necessários e a estrutura de navegação.

Essa separação mantém as configurações globais independentes das funcionalidades específicas.

### 2.2. Features

Contém os módulos que representam os principais domínios funcionais da aplicação.

Cada funcionalidade mantém seus próprios recursos e responsabilidades, evitando que toda a implementação fique concentrada em diretórios genéricos.

Entre os principais módulos estão:

- **Auth:** autenticação, gerenciamento de sessão e operações relacionadas ao acesso à aplicação.
- **Users:** gerenciamento de usuários.
- **Products:** gerenciamento de produtos.
- **Profile:** visualização e atualização do perfil do usuário.
- **Settings:** gerenciamento das configurações da aplicação.

Essa organização permite que cada funcionalidade mantenha seus próprios componentes, serviços, tipos, schemas e lógica de negócio, conforme suas necessidades.

### 2.3. Shared

Reúne recursos reutilizáveis que podem ser utilizados por diferentes funcionalidades.

Entre suas responsabilidades estão:

- Componentes compartilhados da interface.
- Hooks reutilizáveis.
- Tipos e definições compartilhadas.
- Utilitários e funções auxiliares.

Um recurso deve permanecer nessa camada quando não estiver diretamente associado a uma funcionalidade específica e puder ser reutilizado em diferentes partes da aplicação.

Essa separação evita duplicação de código e reduz o acoplamento entre os módulos.

### 2.4. Store

Responsável pela configuração do Redux Toolkit e pelo gerenciamento do estado global da aplicação.

Concentra a configuração da store e a integração dos reducers responsáveis por controlar os dados e estados das funcionalidades.

O Redux Toolkit também é utilizado para organizar operações assíncronas, como requisições à API, e controlar estados relacionados ao carregamento, sucesso e erro dessas operações.

### 2.5. Services

Contém serviços utilizados pela aplicação para centralizar responsabilidades relacionadas à comunicação com recursos externos.

A configuração do Axios fica nessa camada, permitindo padronizar as requisições HTTP e disponibilizar uma instância compartilhada para os módulos que precisam acessar a API.

Essa separação evita que a configuração de comunicação fique repetida em diferentes funcionalidades.

### 2.6. Styles

Reúne os recursos globais de estilização da aplicação.

Utiliza Sass (SCSS) para organizar estilos, variáveis, tokens e demais recursos compartilhados pelo sistema de design.

Os estilos específicos dos componentes e páginas permanecem organizados junto às suas respectivas implementações, enquanto os recursos globais ficam centralizados nessa camada.

### 2.7. Tests

Reúne configurações e recursos utilizados na execução dos testes.

O projeto utiliza ferramentas diferentes de acordo com o nível de teste:

- **Vitest:** execução de testes unitários e de integração.
- **React Testing Library:** testes de componentes e comportamentos da interface.
- **Playwright:** testes end-to-end (E2E), simulando a interação do usuário com a aplicação.

Essa separação permite validar tanto unidades isoladas quanto fluxos completos da aplicação.

## 3. Organização por funcionalidades

A organização baseada em funcionalidades procura manter os recursos relacionados a um mesmo domínio próximos uns dos outros.

Por exemplo, as operações relacionadas à autenticação ficam concentradas no módulo `auth`, enquanto as operações relacionadas aos usuários ficam no módulo `users`.

Isso permite que cada funcionalidade tenha maior independência em relação às demais.

Além disso, recursos que não pertencem exclusivamente a um módulo podem ser disponibilizados por meio da camada `shared`.

A divisão entre essas camadas segue uma regra simples:

- **Features:** recursos específicos de uma funcionalidade.
- **Shared:** recursos genéricos que podem ser reutilizados por diferentes funcionalidades.

Dessa forma, a aplicação evita tanto a duplicação de implementações quanto a concentração de responsabilidades em módulos que não deveriam conhecê-las.

## 4. Gerenciamento de estado

O gerenciamento de estado utiliza Redux Toolkit para centralizar e organizar os dados compartilhados pela aplicação.

A store reúne os reducers das funcionalidades que precisam disponibilizar informações globalmente.

As operações assíncronas são organizadas por meio de thunks, permitindo executar requisições, processar respostas e atualizar os estados correspondentes.

Os estados também contemplam situações de carregamento e erro, permitindo que a interface apresente feedback adequado durante as operações.

Essa abordagem mantém o gerenciamento de dados separado da apresentação da interface e facilita o acompanhamento dos diferentes estados de cada operação.

## 5. Comunicação com a API

A comunicação HTTP é realizada utilizando Axios, com uma instância centralizada para compartilhar configurações entre os módulos da aplicação.

As funcionalidades mantêm suas próprias operações de acesso aos dados, enquanto a configuração geral da comunicação permanece centralizada.

O endereço-base da API é definido pela variável de ambiente `VITE_API_BASE_URL`.

### 5.1. Simulação da API com MSW

O projeto utiliza Mock Service Worker (MSW) para simular as respostas de uma API.

Os handlers definem os comportamentos das requisições, permitindo simular operações como autenticação, consulta, criação, atualização e exclusão de dados.

Essa abordagem permite desenvolver e testar os fluxos da aplicação sem depender de um backend ou banco de dados real.

O MSW também é utilizado na versão de demonstração publicada, possibilitando que a aplicação seja utilizada sem uma infraestrutura de backend.

Portanto, as operações realizadas na demonstração possuem finalidade ilustrativa e não representam uma integração com serviços reais de armazenamento.

## 6. Rotas e navegação

O gerenciamento de rotas é realizado utilizando React Router.

A aplicação organiza suas páginas de acordo com os diferentes contextos de navegação, separando áreas autenticadas, páginas de autenticação e páginas de sistema.

Entre as principais rotas estão:

| Rota             | Descrição                             |
| ---------------- | ------------------------------------- |
| `/`              | Dashboard.                            |
| `/profile`       | Perfil do usuário autenticado.        |
| `/users`         | Gerenciamento de usuários.            |
| `/users/:userId` | Visualização do perfil de um usuário. |
| `/products`      | Gerenciamento de produtos.            |
| `/settings`      | Configurações da aplicação.           |
| `/auth/sign-in`  | Autenticação.                         |
| `/auth/sign-up`  | Cadastro.                             |

A proteção das rotas privadas é realizada pelo componente `ProtectedRoute`, que verifica se o usuário está autenticado e redireciona usuários não autenticados para a página de login.

A estrutura de navegação também utiliza layouts para compartilhar elementos visuais entre páginas que pertencem ao mesmo contexto.

O React Router disponibiliza ainda o tratamento de erros por meio da propriedade `errorElement`, permitindo apresentar uma página específica quando ocorrem erros tratados pela configuração das rotas.

## 7. Validação de formulários

A validação dos dados dos formulários é realizada com Zod, permitindo definir esquemas e regras que determinam quais informações são consideradas válidas.

A integração com React Hook Form permite aplicar essas validações durante o preenchimento e o envio dos formulários, além de disponibilizar os erros para apresentação na interface.

Essa abordagem contribui para a consistência dos dados e proporciona feedback ao usuário quando as informações fornecidas não atendem aos critérios estabelecidos.

## 8. Estilização e sistema de design

A estilização utiliza Sass (SCSS) e CSS Modules para organizar os estilos da aplicação.

Os CSS Modules permitem manter os estilos isolados por componente, reduzindo conflitos entre classes e facilitando a manutenção.

Os recursos compartilhados do sistema de design ficam centralizados, permitindo reutilizar tokens, variáveis e padrões visuais.

A interface também utiliza componentes reutilizáveis para manter a consistência visual e evitar implementações duplicadas.

Essa abordagem permite que os componentes mantenham seus próprios estilos sem perder a integração com os padrões globais da aplicação.

## 9. Estratégia de testes

A qualidade da aplicação é validada por diferentes níveis de testes, utilizando ferramentas específicas para cada finalidade.

### 9.1. Testes unitários e de integração

Os testes são executados com Vitest e React Testing Library.

O objetivo é verificar o comportamento dos componentes, funcionalidades e integrações entre diferentes partes da aplicação.

Os testes também utilizam MSW para simular respostas da API, permitindo validar os diferentes cenários de sucesso, carregamento e erro.

### 9.2. Testes end-to-end

Os testes E2E são realizados com Playwright.

Eles simulam a utilização da aplicação em um navegador real, validando fluxos completos e a interação entre interface, navegação e estado da aplicação.

As requisições HTTP são interceptadas durante esses testes para controlar as respostas da API e permitir a validação dos cenários de forma independente de um backend real.

Essa combinação de estratégias permite verificar tanto comportamentos isolados quanto a experiência de utilização da aplicação.

## 10. Decisões arquiteturais

Durante o desenvolvimento, algumas decisões foram tomadas para manter a organização do código e evitar complexidade desnecessária.

### 10.1. Organização baseada em funcionalidades

A organização por funcionalidades foi adotada para manter os arquivos relacionados a cada domínio agrupados.

Essa abordagem facilita a localização dos recursos, reduz a dependência entre módulos e permite que cada funcionalidade evolua de maneira mais independente.

### 10.2. Separação entre recursos específicos e compartilhados

A divisão entre `features` e `shared` permite distinguir recursos específicos de uma funcionalidade daqueles que podem ser reutilizados em diferentes partes da aplicação.

Essa separação evita duplicação de código sem exigir que todos os componentes sejam transformados em recursos genéricos.

### 10.3. Redux Toolkit para gerenciamento de estado

O Redux Toolkit foi escolhido para centralizar o estado global e organizar as operações assíncronas.

Sua utilização permite manter os dados compartilhados e seus respectivos estados em uma estrutura previsível.

### 10.4. MSW para simulação da API

O MSW foi adotado para simular a comunicação com o backend sem a necessidade de desenvolver ou integrar uma API real.

Essa decisão permitiu implementar e validar os fluxos da aplicação, mantendo o projeto independente de uma infraestrutura externa.

### 10.5. SCSS e CSS Modules para estilização

A combinação de Sass e CSS Modules foi escolhida para permitir a organização dos estilos, reutilização de recursos globais e isolamento dos estilos específicos dos componentes.

### 10.6. Separação entre testes de interface e testes E2E

Vitest e React Testing Library são utilizados para validar componentes e integrações, enquanto Playwright verifica fluxos completos no navegador.

Essa divisão permite utilizar a ferramenta mais adequada para cada nível de validação, evitando depender exclusivamente de testes end-to-end.

## 11. Limitações e observações

O Panel Admin é um projeto demonstrativo desenvolvido com foco na aplicação de conceitos e tecnologias utilizados no desenvolvimento de interfaces administrativas.

A aplicação utiliza Mock Service Worker (MSW) para simular a comunicação com uma API, não possuindo um backend ou banco de dados real.

Dessa forma:

- **Dados demonstrativos:** as informações de usuários, produtos, configurações e indicadores apresentados na aplicação são fictícias.
- **Persistência:** as operações de cadastro, edição e exclusão são simuladas e não garantem a persistência dos dados.
- **Autenticação:** os fluxos de login, gerenciamento de sessão e controle de acesso são demonstrativos, não representando um mecanismo real de segurança.
- **Integrações externas:** funcionalidades que dependem de serviços externos não possuem integração real.

O projeto não tem como objetivo oferecer um sistema administrativo pronto para produção, mas demonstrar a implementação de uma aplicação frontend com diferentes funcionalidades, organização arquitetural e testes automatizados.

## 12. Considerações finais

A arquitetura do Panel Admin foi estruturada para manter as responsabilidades bem definidas, favorecer a reutilização de recursos e facilitar a manutenção do código.

A combinação da organização por funcionalidades, gerenciamento centralizado de estado, serviços compartilhados e estratégias de testes proporciona uma estrutura consistente para uma aplicação administrativa desenvolvida com React e TypeScript.

As decisões arquiteturais priorizam clareza, organização e simplicidade, evitando abstrações e complexidade que não agreguem valor à aplicação.
