<a id="readme-top"></a>

<!-- ESCUDOS DO PROJETO -->

[![Contributors][contributors-shield]][contributors-url]
[![Forks][forks-shield]][forks-url]
[![Stars][stars-shield]][stars-url]
[![Issues][issues-shield]][issues-url]
[![MIT License][license-shield]][license-url]
[![LinkedIn][linkedin-shield]][linkedin-url]

<!-- CABEÇALHO DO PROJETO -->
<br />
<div align="center">
  <a href="https://github.com/alissonpef/digital_library_backend">
    <img src="assets/logo.png" alt="Logo" width="150" height="150">
  </a>

  <h3 align="center">BookHub API 📚</h3>

  <p align="center">
    Uma API RESTful robusta e segura para gerenciamento de biblioteca digital e controle de empréstimos.
    <br />
    <a href="https://github.com/alissonpef/digital_library_backend"><strong>Explore a documentação »</strong></a>
    <br />
    <br />
    <a href="https://github.com/alissonpef/digital_library_backend/issues">Reportar Bug</a>
    &middot;
    <a href="https://github.com/alissonpef/digital_library_backend/issues">Solicitar Recurso</a>
  </p>
</div>

<!-- ÍNDICE -->
<details>
  <summary>Índice</summary>
  <ol>
    <li>
      <a href="#sobre-o-projeto">Sobre O Projeto</a>
      <ul>
        <li><a href="#construído-com">Construído Com</a></li>
      </ul>
    </li>
    <li>
      <a href="#começando">Começando</a>
      <ul>
        <li><a href="#pré-requisitos">Pré-requisitos</a></li>
        <li><a href="#instalação">Instalação</a></li>
      </ul>
    </li>
    <li><a href="#uso">Uso</a></li>
    <li><a href="#contribuindo">Contribuindo</a></li>
    <li><a href="#licença">Licença</a></li>
    <li><a href="#contato">Contato</a></li>
  </ol>
</details>

<!-- SOBRE O PROJETO -->

## Sobre O Projeto

Uma API RESTful completa e segura construída com **Node.js** e **Express**, projetada para servir como um backend de alta qualidade para aplicações de gerenciamento de biblioteca digital. O projeto é totalmente containerizado com **Docker**, utiliza o **Prisma ORM** para se comunicar com um banco de dados **PostgreSQL** e é validado por uma suíte robusta de **testes de integração automatizados**.

### Construído Com

- [![JavaScript][JavaScript.js]][JavaScript-url]
- [![Node.js][Node.js]][Node-url]
- [![Express][Express.js]][Express-url]
- [![Prisma][Prisma.io]][Prisma-url]
- [![PostgreSQL][PostgreSQL.org]][PostgreSQL-url]
- [![Docker][Docker.com]][Docker-url]
- [![Jest][Jest.io]][Jest-url]

<p align="right">(<a href="#readme-top">voltar ao topo</a>)</p>

<!-- COMEÇANDO -->

## Começando

Siga os passos abaixo para configurar e executar o projeto localmente.

### Pré-requisitos

Certifique-se de ter os seguintes componentes instalados:

- Node.js (v20 ou superior)
- npm
- Docker e Docker Compose

### Instalação

1. Clone o repositório:
   ```sh
   git clone https://github.com/alissonpef/digital_library_backend.git
   ```
2. Instale as dependências do projeto:
   ```sh
   npm install
   ```
3. Crie os arquivos de ambiente `.env` e `.env.test` na raiz do projeto com base no template `.env.example`:

   **Para desenvolvimento (`.env`):**

   ```env
   POSTGRES_USER=app_user
   POSTGRES_PASSWORD=app_password
   POSTGRES_DB=book_api_dev_db
   POSTGRES_PORT=5432
   DATABASE_URL="postgresql://app_user:app_password@localhost:5432/book_api_dev_db"
   JWT_SECRET=sua_chave_secreta_super_forte_para_desenvolvimento
   PORT=3000
   ```

   **Para testes (`.env.test`):**

   ```env
   POSTGRES_USER=app_user
   POSTGRES_PASSWORD=app_password
   POSTGRES_DB=book_api_test_db
   POSTGRES_PORT=5433
   DATABASE_URL="postgresql://app_user:app_password@localhost:5433/book_api_test_db"
   JWT_SECRET=qualquer_segredo_para_testes
   PORT=3000
   ```

<p align="right">(<a href="#readme-top">voltar ao topo</a>)</p>

<!-- EXEMPLOS DE USO -->

## Uso

### Scripts Disponíveis

| Comando                 | Descrição                                                                                                                        |
| :---------------------- | :------------------------------------------------------------------------------------------------------------------------------- |
| `npm run dev`           | Inicia o ambiente de desenvolvimento local (Docker Compose com Postgres + Servidor em nodemon).                                  |
| `npm test`              | Executa a suíte de testes de integração (sobe o banco de testes, roda migrações, executa testes com Jest e derruba o container). |
| `npm run lint`          | Executa a checagem estática de código com o ESLint.                                                                              |
| `npm run format`        | Corrige e formata todos os arquivos do projeto usando o Prettier.                                                                |
| `npm run services:down` | Derruba os serviços Docker do banco de dados de desenvolvimento.                                                                 |

### Endpoints da API

| Endpoint                | Método   | Descrição                                   | Requer Autenticação? |
| :---------------------- | :------- | :------------------------------------------ | :------------------- |
| `/auth/register`        | `POST`   | Cria uma nova conta de usuário.             | Não                  |
| `/auth/login`           | `POST`   | Autentica um usuário e retorna o token JWT. | Não                  |
| `/api/books`            | `GET`    | Lista todos os livros.                      | Sim (JWT)            |
| `/api/books/:id`        | `GET`    | Detalhes de um livro específico.            | Sim (JWT)            |
| `/api/books`            | `POST`   | Cadastro de novo livro.                     | Sim (JWT)            |
| `/api/books/:id`        | `PUT`    | Atualização de dados de um livro.           | Sim (JWT)            |
| `/api/books/:id`        | `DELETE` | Exclusão de um livro.                       | Sim (JWT)            |
| `/api/loans`            | `GET`    | Lista todos os empréstimos cadastrados.     | Sim (JWT)            |
| `/api/loans/:id`        | `GET`    | Detalhes de um empréstimo específico.       | Sim (JWT)            |
| `/api/loans`            | `POST`   | Criação de um novo empréstimo de livro.     | Sim (JWT)            |
| `/api/loans/:id/return` | `POST`   | Registro de devolução de livro empréstado.  | Sim (JWT)            |

<!-- CONTRIBUINDO -->

## Contribuindo

As contribuições são o que tornam a comunidade open source um lugar tão incrível para aprender, inspirar e criar. Qualquer contribuição que você fizer será **muito apreciada**.

Se você tiver alguma sugestão para melhorar o projeto, por favor, faça um fork do repositório e crie um pull request. Você também pode abrir uma issue com a tag "enhancement".

1. Faça o Fork do Projeto
2. Crie a sua Branch de Funcionalidade (`git checkout -b feature/FuncionalidadeIncrivel`)
3. Commit suas Mudanças (`git commit -m 'Adicione alguma FuncionalidadeIncrivel'`)
4. Faça o Push para a Branch (`git push origin feature/FuncionalidadeIncrivel`)
5. Abra um Pull Request

<p align="right">(<a href="#readme-top">voltar ao topo</a>)</p>

<!-- LICENÇA -->

## Licença

Distribuído sob a Licença MIT. Veja `LICENSE` para mais informações.

<p align="right">(<a href="#readme-top">voltar ao topo</a>)</p>

<!-- CONTATO -->

## Contato

Álisson Pereira Ferreira - alissonpef@gmail.com - [LinkedIn](https://www.linkedin.com/in/alisson-pereira-ferreira/)

Link do Projeto: [https://github.com/alissonpef/digital_library_backend](https://github.com/alissonpef/digital_library_backend)

<p align="right">(<a href="#readme-top">voltar ao topo</a>)</p>

---

Made with ❤️ by **Alisson Pereira**.

<!-- MARKDOWN LINKS & IMAGES -->

[contributors-shield]: https://img.shields.io/github/contributors/alissonpef/digital_library_backend.svg?style=for-the-badge
[contributors-url]: https://github.com/alissonpef/digital_library_backend/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/alissonpef/digital_library_backend.svg?style=for-the-badge
[forks-url]: https://github.com/alissonpef/digital_library_backend/network/members
[stars-shield]: https://img.shields.io/github/stars/alissonpef/digital_library_backend.svg?style=for-the-badge
[stars-url]: https://github.com/alissonpef/digital_library_backend/stargazers
[issues-shield]: https://img.shields.io/github/issues/alissonpef/digital_library_backend.svg?style=for-the-badge
[issues-url]: https://github.com/alissonpef/digital_library_backend/issues
[license-shield]: https://img.shields.io/github/license/alissonpef/digital_library_backend.svg?style=for-the-badge
[license-url]: https://github.com/alissonpef/digital_library_backend/blob/main/LICENSE
[linkedin-shield]: https://img.shields.io/badge/-LinkedIn-black.svg?style=for-the-badge&logo=linkedin&colorB=555
[linkedin-url]: https://www.linkedin.com/in/alisson-pereira-ferreira/
[JavaScript.js]: https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black
[JavaScript-url]: https://developer.mozilla.org/en-US/docs/Web/JavaScript
[Node.js]: https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white
[Node-url]: https://nodejs.org/
[Express.js]: https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white
[Express-url]: https://expressjs.com/
[Prisma.io]: https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white
[Prisma-url]: https://www.prisma.io/
[PostgreSQL.org]: https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white
[PostgreSQL-url]: https://www.postgresql.org/
[Docker.com]: https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white
[Docker-url]: https://www.docker.com/
[Jest.io]: https://img.shields.io/badge/Jest-C21325?style=for-the-badge&logo=jest&logoColor=white
[Jest-url]: https://jestjs.io/
