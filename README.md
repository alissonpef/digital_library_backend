<a id="readme-top"></a>

<!-- PROJECT SHIELDS -->
<div align="center">

[![Contributors][contributors-shield]][contributors-url]
[![Forks][forks-shield]][forks-url]
[![Stargazers][stars-shield]][stars-url]
[![Issues][issues-shield]][issues-url]
[![License: MIT][license-shield]][license-url]
[![LinkedIn][linkedin-shield]][linkedin-url]

</div>

<!-- PROJECT HEADER -->
<br />
<div align="center">
  <h1>Digital Library Backend</h1>

  <p>
    <strong>REST API for managing users, book inventory, and loan lifecycles with Express, Prisma, and PostgreSQL.</strong>
  </p>

  <p>
    <a href="#about-the-project">About</a>
    &middot;
    <a href="#built-with">Tech Stack</a>
    &middot;
    <a href="#getting-started">Getting Started</a>
    &middot;
    <a href="#usage">Usage</a>
    &middot;
    <a href="#project-structure">Project Structure</a>
  </p>
</div>

<!-- TABLE OF CONTENTS -->
<details>
  <summary><strong>Table of Contents</strong></summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#built-with">Built With</a></li>
      </ul>
    </li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#installation">Installation</a></li>
        <li><a href="#environment-variables">Environment Variables</a></li>
      </ul>
    </li>
    <li><a href="#usage">Usage</a></li>
    <li><a href="#project-structure">Project Structure</a></li>
    <li><a href="#contributing">Contributing</a></li>
    <li><a href="#license">License</a></li>
    <li><a href="#contact">Contact</a></li>
  </ol>
</details>

---

## About The Project

Digital Library Backend provides user registration, JWT authentication, book catalog CRUD operations, and loan tracking backed by PostgreSQL via Prisma ORM. Passwords are hashed with bcrypt, and protected routes validate Bearer tokens through Express middleware.

Loan creation and return operations update `quantityAvailable` on the corresponding `Book` record and enforce availability checks and ownership rules. The integration test suite spins up an isolated PostgreSQL container via Docker Compose, waits for readiness, applies Prisma migrations, and runs Jest + Supertest sequentially.

### Built With

- [![Node.js][nodejs-shield]][nodejs-url]
- [![Express][express-shield]][express-url]
- [![Prisma][prisma-shield]][prisma-url]
- [![PostgreSQL][postgres-shield]][postgres-url]
- [![Docker][docker-shield]][docker-url]
- [![Jest][jest-shield]][jest-url]

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Getting Started

### Prerequisites

- Node.js 20+
- Docker & Docker Compose

### Installation

```bash
git clone https://github.com/alissonpef/digital_library_backend.git
cd digital_library_backend

# Copy environment template
cp .env.example .env

# Install dependencies
npm install

# Start PostgreSQL and apply migrations
npm run services:up
npm run services:wait
npm run migrate:dev
```

### Environment Variables

| Variable | Description | Required |
| :--- | :--- | :--- |
| `POSTGRES_USER` | PostgreSQL username for Docker Compose | Yes |
| `POSTGRES_PASSWORD` | PostgreSQL password for Docker Compose | Yes |
| `POSTGRES_DB` | PostgreSQL database name | Yes |
| `POSTGRES_PORT` | Host port mapped to PostgreSQL | Yes |
| `DATABASE_URL` | Prisma PostgreSQL connection string | Yes |
| `JWT_SECRET` | Secret key used to sign JWT tokens | Yes |
| `PORT` | HTTP server port (defaults to `3000`) | No |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Usage

```bash
# Run in development mode (starts Docker PostgreSQL + nodemon)
npm run dev

# Run in production mode
npm start

# Run integration tests (isolated Docker DB + migrations + Jest)
npm test

# Lint and format
npm run lint
npm run format
```

### Endpoints

| Method | Route | Auth | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/auth/register` | Public | Register a new user |
| `POST` | `/auth/login` | Public | Authenticate and receive a JWT |
| `GET` | `/api/books` | Bearer | List all books |
| `GET` | `/api/books/:id` | Bearer | Get a book by ID |
| `POST` | `/api/books` | Bearer | Create a new book |
| `PUT` | `/api/books/:id` | Bearer | Update a book |
| `DELETE` | `/api/books/:id` | Bearer | Delete a book |
| `GET` | `/api/loans` | Bearer | List loans |
| `GET` | `/api/loans/:id` | Bearer | Get a loan by ID |
| `POST` | `/api/loans` | Bearer | Borrow a book |
| `POST` | `/api/loans/:id/return` | Bearer | Return a borrowed book |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Project Structure

```text
├── infra/
│   ├── compose.yaml            # PostgreSQL Docker Compose definition
│   └── scripts/                # Database readiness check script
├── prisma/
│   ├── migrations/             # SQL migration history
│   └── schema.prisma           # User, Book, and Loan data models
├── src/
│   ├── controllers/            # HTTP request handlers
│   ├── errors/                 # Custom HttpError class
│   ├── middlewares/            # JWT auth and error handling middlewares
│   ├── routes/                 # Public and authenticated route modules
│   ├── services/               # Business logic and Prisma queries
│   └── index.js                # Express app entrypoint
├── tests/
│   ├── helpers/                # Database cleanup helpers
│   └── integration/            # Jest + Supertest suites (auth, book, loan)
├── .env.example                # Environment variables template
├── LICENSE                     # MIT License
├── package.json                # Dependencies and npm scripts
└── README.md                   # Project documentation
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Contributing

Contributions are welcome. Follow the workflow below:

1. Fork the project
2. Create your feature branch (`git checkout -b feature/your-feature`)
3. Run tests and linter checks to ensure everything passes
4. Commit your changes (`git commit -m 'feat: add xyz support'`)
5. Push to the branch (`git push origin feature/your-feature`)
6. Open a **Pull Request**

### Contributors

<a href="https://github.com/alissonpef/digital_library_backend/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=alissonpef/digital_library_backend" alt="Project Contributors" />
</a>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## License

Distributed under the **MIT** License. See [`LICENSE`](LICENSE) for more information.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Contact

**Álisson Pereira Ferreira**

- Email: [alissonpef@gmail.com](mailto:alissonpef@gmail.com)
- LinkedIn: [linkedin.com/in/alisson-pereira-ferreira](https://www.linkedin.com/in/alisson-pereira-ferreira/)
- GitHub: [@alissonpef](https://github.com/alissonpef)

Repository: [https://github.com/alissonpef/digital_library_backend](https://github.com/alissonpef/digital_library_backend)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

Made with ❤️ by **Alisson Pereira**.

<!-- MARKDOWN SHIELDS & URL REFERENCES -->

[contributors-shield]: https://img.shields.io/github/contributors/alissonpef/digital_library_backend.svg?style=for-the-badge
[contributors-url]: https://github.com/alissonpef/digital_library_backend/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/alissonpef/digital_library_backend.svg?style=for-the-badge
[forks-url]: https://github.com/alissonpef/digital_library_backend/network/members
[stars-shield]: https://img.shields.io/github/stars/alissonpef/digital_library_backend.svg?style=for-the-badge
[stars-url]: https://github.com/alissonpef/digital_library_backend/stargazers
[issues-shield]: https://img.shields.io/github/issues/alissonpef/digital_library_backend.svg?style=for-the-badge
[issues-url]: https://github.com/alissonpef/digital_library_backend/issues
[license-shield]: https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge
[license-url]: LICENSE
[linkedin-shield]: https://img.shields.io/badge/-LinkedIn-black.svg?style=for-the-badge&logo=linkedin&colorB=555
[linkedin-url]: https://www.linkedin.com/in/alisson-pereira-ferreira/
[nodejs-shield]: https://img.shields.io/badge/Node.js-20+-339933?style=for-the-badge&logo=nodedotjs&logoColor=white
[nodejs-url]: https://nodejs.org/
[express-shield]: https://img.shields.io/badge/Express-4.x-000000?style=for-the-badge&logo=express&logoColor=white
[express-url]: https://expressjs.com/
[prisma-shield]: https://img.shields.io/badge/Prisma-5.x-2D3748?style=for-the-badge&logo=prisma&logoColor=white
[prisma-url]: https://www.prisma.io/
[postgres-shield]: https://img.shields.io/badge/PostgreSQL-16-4169E1?style=for-the-badge&logo=postgresql&logoColor=white
[postgres-url]: https://www.postgresql.org/
[docker-shield]: https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white
[docker-url]: https://www.docker.com/
[jest-shield]: https://img.shields.io/badge/Jest-29.x-C21325?style=for-the-badge&logo=jest&logoColor=white
[jest-url]: https://jestjs.io/
