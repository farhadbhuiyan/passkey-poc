# Passkey POC 🔐

A Proof of Concept demonstrating passwordless authentication using **Passkeys (FIDO2/WebAuthn)** with Node.js, Express.js, Passport.js, and PostgreSQL.

The goal is to explore modern passwordless authentication using public-key cryptography and device-based authentication mechanisms.

## 🚀 Features

- Passwordless authentication using Passkeys.
- FIDO2/WebAuthn integration.
- Public-key credential registration.
- Challenge-response authentication.
- Passport.js authentication integration.
- PostgreSQL database integration.
- Sequelize ORM.
- Server-side rendering with EJS.
- Session management with PostgreSQL.
- Docker-based development environment.

## 🛠️ Tech Stack

| Technology | Purpose |
| --- | --- |
| Node.js | JavaScript runtime |
| Express.js 5 | Backend framework |
| Passport.js | Authentication middleware |
| passport-fido2-webauthn | FIDO2/WebAuthn integration |
| PostgreSQL | Relational database |
| Sequelize | ORM |
| EJS | Template engine |
| Express Session | Session management |
| Docker | Containerization |
| Docker Compose | Container orchestration |
| Nodemon | Development server |

## 📁 Project Structure

text

```
passkey-poc/
│
├── app/                    # Application modules
├── config/                 # Application configuration
├── db/                     # Database-related files
├── public/                 # Static assets (CSS, JS, images)
│
├── docker-compose.yml      # Docker Compose configuration
├── Dockerfile              # Application Docker image
├── index.js                # Application entry point
├── package.json            # Project dependencies and scripts
├── package-lock.json       # Dependency lock file
├── README.md               # Project documentation
│
└── node_modules/           # Installed dependencies
```

## 🔐 Authentication Overview

This project uses the WebAuthn standard to implement passwordless authentication.

### Passkey Registration

1. User initiates passkey registration.
2. Server generates a registration challenge.
3. Browser invokes the WebAuthn API.
4. Authenticator generates a public-private key pair.
5. Browser sends the registration response to the server.
6. Server validates the registration response.
7. Public-key credential information is stored in the database.

### Passkey Authentication

1. User initiates authentication.
2. Server generates an authentication challenge.
3. Browser invokes the WebAuthn API.
4. User verifies their identity using their device.
5. Authenticator signs the challenge using the private key.
6. Browser sends the authentication response to the server.
7. Server verifies the signature and authenticates the user.

## 🐳 Docker Setup

This project uses Docker Compose to run the Node.js application and PostgreSQL database.

### Prerequisites

- Docker
- Docker Compose

### Environment Variables

Create a `.env` file in the project root:

env

```
# Application
PORT=3000

# PostgreSQL
PGUSER=postgres
PGPASSWORD=your_password
PGDATABASE=passkey_db
PGHOST=db
```

**Note:** The PostgreSQL hostname is `db`, corresponding to the database service defined in `docker-compose.yml`.

### Start the Application

Build the Docker image and start the containers:

bash

```
docker compose up --build
```

Alternatively, run in detached mode:

bash

```
docker compose up --build -d
```

### Access the Application

Once the containers are running:

**Application:**

http://localhost:3000

**PostgreSQL:**

| Configuration | Value |
| --- | --- |
| Host | localhost |
| Port | 5442 |
| Database | passkey\_db |
| Username | postgres |
| Password | Configured in `.env` |

### Docker Commands

| Command | Description |
| --- | --- |
| `docker compose up --build` | Build and start containers |
| `docker compose up -d` | Start containers in background |
| `docker compose down` | Stop and remove containers |
| `docker compose ps` | Check container status |
| `docker compose logs -f` | View container logs |
| `docker compose logs -f web` | View application logs |
| `docker compose logs -f db` | View database logs |
| `docker compose restart web` | Restart application |
| `docker compose down -v` | Remove containers and volumes |

## 📦 Dependencies

### Main Dependencies

- **express:** Web application framework.
- **passport:** Authentication middleware.
- **passport-fido2-webauthn:** FIDO2/WebAuthn integration.
- **sequelize:** Database ORM.
- **pg:** PostgreSQL driver.
- **express-session:** Session management.
- **connect-session-sequelize:** PostgreSQL-backed session storage.
- **ejs:** Server-side templating.
- **express-ejs-layouts:** EJS layout management.
- **cookie-parser:** Cookie parsing.
- **base64url:** Base64URL encoding and decoding.
- **uuid:** UUID generation.
- **multer:** Multipart form-data handling.

### Development Dependencies

- **nodemon:** Automatically restarts the application during development.
- **sequelize-cli:** Sequelize command-line interface.

## 🔒 Security Considerations

- Never store private keys on the application server.
- Validate WebAuthn challenges.
- Verify the relying party ID and origin.
- Validate authenticator signatures.
- Use HTTPS in production.
- Implement challenge expiration and replay protection.
- Secure session cookies.
- Store credential public keys securely.

## 📚 References

- [Web Authentication API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Authentication_API)
- [W3C WebAuthn Specification](https://www.w3.org/TR/webauthn-3/)
- [FIDO Alliance](https://fidoalliance.org/)
- [Passkeys Developer Resources](https://passkeys.dev/)
- [Passport.js](https://www.passportjs.org/)
- [Sequelize](https://sequelize.org/)

## 🎯 Project Purpose

This repository is intended for learning, experimentation, and evaluating passwordless authentication using Passkeys and the FIDO2/WebAuthn standard.

It is a Proof of Concept and is not intended for production use without additional security testing and review.

## 📄 License

ISC License.